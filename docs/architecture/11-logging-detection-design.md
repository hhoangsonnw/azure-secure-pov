# NovaPay — Logging and Detection Design

## Objective

The PoV centralizes security-relevant application, platform, and control-plane
telemetry in one Log Analytics workspace. Microsoft Sentinel applies KQL
analytics rules to that data to create actionable incidents, while a narrowly
scoped Logic App demonstrates a safe automated response.

This design supports SEC-05 through SEC-09. It records the target
configuration for later implementation; it does not collect or send telemetry
during Step 2.

## Telemetry architecture

    NovaPay FastAPI ── OAuth / Logs Ingestion API ──► DCR direct endpoint
                                                           │
    App Service resource logs ── diagnostic settings ──────┤
                                                           ▼
    Azure Activity Log ── diagnostic setting ─────► Log Analytics workspace
                                                     law-novapay-dev
                                                           │
                                                           ▼
                                                   Microsoft Sentinel
                                                           │
                                          KQL analytics rules / incidents
                                                           │
                                                     automation rule
                                                           ▼
                                                Logic App: tag + comment

## Sources, purpose, and routing

| Source | Events / data | Route | Purpose |
|---|---|---|---|
| NovaPay application | Login outcome, restricted-endpoint access, request metadata, correlation ID | Logs Ingestion API → DCR → NovaPaySecurity_CL | Detect credential attacks and reconnaissance with application context |
| Azure App Service | Selected HTTP and console/resource logs available for the chosen App Service plan | Diagnostic setting → Log Analytics | Corroborate application behaviour and diagnose delivery issues |
| Azure subscription | Control-plane create, update, delete, policy, and RBAC operations | Activity Log diagnostic setting → AzureActivity | Answer who changed what resource and when |
| Microsoft Sentinel | Alerts, incidents, analytics-rule results | Sentinel workspace experience | Investigation, alert management, and automated response |
| Logic App | Workflow run status and action outcome | Native workflow/run history; optionally selected diagnostics later | Prove and troubleshoot automated response |
| Defender for Cloud | Foundational posture recommendations | Portal/API evidence; workspace connection only if intentionally enabled later | Supplementary configuration-posture evidence |

The architecture uses a single workspace, law-novapay-dev. Multiple
workspaces would add cost and correlation complexity without advancing an MVP
requirement.

## Application event contract

The API emits structured JSON for security-relevant events rather than relying
only on unstructured stdout. The final implementation validates the following
schema before ingestion.

| Field | Type | Description / handling |
|---|---|---|
| TimeGenerated | datetime | UTC event time; required for Log Analytics queries |
| EventType | string | Controlled value such as authentication_success, authentication_failure, or restricted_endpoint_access |
| Username | string | Demonstration username only; do not collect passwords or tokens |
| SourceIP | string | Client address as observed by the app/proxy; document proxy limitations in evidence |
| RequestPath | string | Requested path, normalized to avoid query-string data |
| HttpMethod | string | HTTP method |
| StatusCode | int | HTTP result |
| UserAgent | string | Optional investigation context; truncate to a safe operational limit |
| RequestId | string | Correlation ID generated or propagated per request |
| Severity | string | Informational, Low, Medium, or High based on event type |
| Message | string | Short, sanitized operational description; no secrets or raw request bodies |

The DCR writes this schema to the custom table NovaPaySecurity_CL. Event
payloads must exclude passwords, authorization headers, cookies, full request
bodies, secret values, and real personal data. The PoV uses synthetic account
data and test usernames only.

### Required event behaviour

| Scenario | HTTP result | Required event |
|---|---|---|
| Valid demo login | 200 | authentication_success |
| Invalid demo login | 401 | authentication_failure |
| Unauthorised /admin | 403 | restricted_endpoint_access |
| Request for /config, /debug, or /.env | 403 or safe 404 | reconnaissance_attempt or restricted_endpoint_access |
| Internal application failure | Safe 5xx response | Sanitized application_error; never expose stack traces to caller |

## Logs Ingestion API and DCR

The app authenticates with its managed identity, then sends events to the
**direct DCR ingestion endpoint**. A DCR defines the input stream, optional
transform, destination, and custom-table schema. The workload identity has the
minimal DCR ingestion permission described in the identity design.

    App Service managed identity
        │ obtains Microsoft Entra access token
        ▼
    DCR logs ingestion endpoint
        │ validates stream / schema
        ▼
    DCR transformation (if configured)
        ▼
    NovaPaySecurity_CL in law-novapay-dev

A separate Data Collection Endpoint (DCE) is not part of the MVP. Azure
Monitor supports a DCR ingestion endpoint for direct ingestion; a DCE becomes
appropriate if a later design needs private-link connectivity or cannot use a
DCR with the direct endpoint. This removes a resource without reducing the
learning objective.

Implementation checks for Step 3:

- Create the custom table before sending data.
- Configure a DCR with a direct ingestion endpoint, stream declaration, and
  Log Analytics destination in the same supported region.
- Assign the app identity only the DCR ingestion permission.
- Validate a known-safe sample event arrives before enabling detections.
- Treat ingestion failure as an operational signal; do not silently discard it.

## Platform and control-plane telemetry

### Azure Activity Log

A subscription-level diagnostic setting exports the Azure Activity Log to
law-novapay-dev, where it is available in the AzureActivity table. This is
the audit source for sensitive resource operations, including role-assignment,
policy-assignment, and diagnostic-setting changes.

The PoV should query at least the Administrative category and preserve the
diagnostic-setting configuration as evidence. Activity Log is not a substitute
for application events: it records Azure control-plane operations, not user
authentication failures inside the NovaPay API.

### App Service logs

The App Service diagnostic setting routes selected supported resource-log
categories to the same workspace. Final category names and availability are
validated against the deployed plan and region; the design expectation is HTTP
and console/application log coverage sufficient to corroborate custom events.

## Detection engineering

All scheduled rules are versioned as infrastructure or configuration-as-code.
Thresholds are deliberately low enough for the PoV's controlled telemetry
volume, not production baselines. Each rule uses a test simulation, expected
result, and tuning record.

| ID | Detection | Source | Initial logic | Incident outcome |
|---|---|---|---|---|
| DET-01 | Credential attack | NovaPaySecurity_CL | At least 10 authentication failures from one source IP over five minutes | High/medium incident based on tuning; invokes bounded automation |
| DET-02 | Endpoint reconnaissance | NovaPaySecurity_CL | One source probes two or more protected/reconnaissance paths over 10 minutes | Medium incident for analyst review |
| DET-03 | Sensitive administrative change | AzureActivity | Role assignment, policy assignment, or diagnostic-setting write/delete operation | Medium/high incident; no automatic containment |

### DET-01 — credential attack KQL

    NovaPaySecurity_CL
    | where TimeGenerated > ago(5m)
    | where EventType == "authentication_failure"
    | summarize FailureCount = count(),
                TargetedUsers = make_set(Username, 25),
                RequestIds = make_set(RequestId, 50)
        by SourceIP, bin(TimeGenerated, 5m)
    | where FailureCount >= 10

Map SourceIP to an IP entity and retain the time bin and TargetedUsers as
alert context. The simulation must use only the project-owned attack client and
the PoV application.

### DET-02 — reconnaissance KQL

    let suspiciousPaths = dynamic(["/.env", "/admin", "/config", "/debug"]);
    NovaPaySecurity_CL
    | where TimeGenerated > ago(10m)
    | where RequestPath in (suspiciousPaths)
        or EventType in ("reconnaissance_attempt", "restricted_endpoint_access")
    | summarize DistinctPaths = dcount(RequestPath),
                Paths = make_set(RequestPath, 10),
                RequestCount = count(),
                RequestIds = make_set(RequestId, 50)
        by SourceIP, bin(TimeGenerated, 10m)
    | where DistinctPaths >= 2

The rule is an indication of suspicious discovery behaviour, not proof of a
successful compromise. Expected false positives include an authorised tester
or health-check misconfiguration; tuning must document exclusions rather than
silently removing data.

### DET-03 — sensitive Azure administrative change KQL

    AzureActivity
    | where TimeGenerated > ago(1h)
    | where CategoryValue == "Administrative"
    | where OperationNameValue has_any (
        "Microsoft.Authorization/roleAssignments/write",
        "Microsoft.Authorization/roleAssignments/delete",
        "Microsoft.Authorization/policyAssignments/write",
        "Microsoft.Insights/diagnosticSettings/write",
        "Microsoft.Insights/diagnosticSettings/delete")
    | project TimeGenerated, Caller, OperationNameValue, ActivityStatusValue,
              ResourceGroup, ResourceId, CorrelationId

The final operation-name filter is verified with actual Activity Log records in
the chosen subscription. An expected deployment action may be excluded only by
a documented, narrowly scoped rule exception.

## Incident response flow

    DET-01 alert
        ↓
    Sentinel incident
        ↓
    Automation rule matches credential-attack incident
        ↓
    Logic App playbook
        ├── adds AUTO-INVESTIGATED tag
        └── writes structured comment: source IP, rule, time window, recommended action
        ↓
    Security analyst reviews the incident

This is intentionally an enrichment workflow. It does **not** block an IP,
disable a user, revoke a role, delete a resource, or change application
configuration. Containment is a future capability that requires a separate
safety design, approvals, and rollback process.

## Telemetry health and evidence

| Failure condition | Detection / validation approach | Response |
|---|---|---|
| Custom events do not arrive | Send known-safe test event; query recent NovaPaySecurity_CL records | Check managed identity, DCR role, endpoint, stream, schema, and app error handling |
| Activity Log missing | Validate subscription diagnostic setting and query AzureActivity | Restore setting through IaC; investigate any gap |
| App Service logs missing | Validate resource diagnostic setting and supported categories | Correct deployment configuration; preserve evidence of repair |
| Analytic rule does not fire | Replay controlled simulator scenario and review query window/threshold | Tune in version control; document expected threshold |
| Playbook fails | Inspect Logic App run history and Sentinel automation status | Correct only the required connector/identity permission; retest with a non-destructive incident |

Evidence collection produces redacted query results, rule configuration,
diagnostic settings, DCR/table configuration, generated incident details, and
Logic App run outcome. Raw log export is minimized and never treated as a
place to store secrets.

## References

- [Requirement-to-control mapping](08-requirement-control-mapping.md)
- [Target architecture](09-target-architecture.md)
- [Logs Ingestion API overview](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview)
- [Send data to Azure Monitor Logs with the Logs Ingestion API](https://learn.microsoft.com/azure/azure-monitor/logs/tutorial-logs-ingestion-portal)
- [Azure Activity Log](https://learn.microsoft.com/azure/azure-monitor/essentials/activity-log)
- [Microsoft Sentinel automation](https://learn.microsoft.com/azure/sentinel/automation/automation)
