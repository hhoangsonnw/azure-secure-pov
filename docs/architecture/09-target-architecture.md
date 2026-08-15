# NovaPay — Target Architecture

## Scope and status

This is the frozen design for the NovaPay Secure-by-Design proof of value
(PoV). It intentionally demonstrates identity, authorization, governance,
telemetry, detection, and bounded response without becoming a networking or
Kubernetes project.

The document defines the target state for Step 3 onward. It does not authorize
or perform an Azure deployment.

## Target architecture

```text
 GitHub Actions                     Microsoft Entra ID
      │ GitHub OIDC token                  │ federated trust / RBAC
      └────────────────────────────────────┤
                                           ▼
                                      Terraform deploys

┌──────────────────────────────── Azure subscription ───────────────────────────────┐
│ Azure Policy: deny unsafe configuration                                              │
│                                                                                      │
│  Internet ── HTTPS ──► App Service: NovaPay FastAPI                                │
│                                 │ system-assigned managed identity                  │
│                 ┌───────────────┼──────────────────┐                                │
│                 ▼               ▼                  ▼                                │
│            Key Vault       Blob Storage      DCR direct endpoint                    │
│            fake secret     private container        │                                │
│                                  synthetic data     ▼                                │
│                                             NovaPaySecurity_CL                       │
│ App Service diagnostic logs ────────────────────────┤                                │
│ Azure Activity Log ─────────────────────────────────┤                                │
│                                                      ▼                                │
│                                            Log Analytics workspace                   │
│                                                      ▼                                │
│                                            Microsoft Sentinel                         │
│                                          KQL → alert → incident                       │
│                                                      │                                │
│                                                automation rule                         │
│                                                      ▼                                │
│                                            Logic App playbook                         │
│                                      tag + comment (initial response)                │
│                                                                                      │
│ Defender for Cloud ─────────────► posture recommendations / evidence                │
└──────────────────────────────────────────────────────────────────────────────────────┘

Attack simulator (project-controlled Python/Docker client) ──► App Service
```

## Components and responsibilities

| Component | Responsibility | Security purpose | MVP boundary |
|---|---|---|---|
| GitHub Actions | Runs Terraform checks and deployment workflow | Federated, short-lived deployment authentication | No Azure client secret; only approved repository/ref/environment claims are trusted |
| Microsoft Entra ID | Authenticates human, workload, and federated identities | Common identity plane | Does not itself grant resource access; Azure RBAC does |
| Azure App Service | Hosts the Python/FastAPI API | Managed platform for meaningful application security scenarios | Public HTTPS endpoint; no VNet integration in MVP |
| System-assigned managed identity | Represents the App Service workload | Removes static Azure credentials | Exists only with its App Service and receives minimal roles |
| Azure Blob Storage | Stores `customers.json` and `transactions.json` synthetic data | Demonstrates data-plane RBAC and storage guardrails | Private container; anonymous Blob access disabled |
| Azure Key Vault | Stores `demo-upstream-api-key` | Protects the small number of secrets that cannot be eliminated | Fake value only; access by app identity, not an app password |
| Azure Policy | Evaluates and enforces configuration rules | Prevents insecure cloud configuration | One high-confidence deny guardrail for anonymous Blob access |
| Data Collection Rule (DCR) | Defines custom telemetry schema, transformation, and Log Analytics destination | Protects event consistency and ingestion authorization | Direct DCR ingestion endpoint; no DCE unless later private-link needs require one |
| Log Analytics workspace | Central telemetry store | Search, correlation, evidence, and Sentinel data source | One workspace only |
| Microsoft Sentinel | Runs analytics rules and manages incidents | Detection, investigation, and orchestration | Two application rules and one administrative-change rule initially |
| Azure Logic Apps | Adds a tag and structured comment to selected incidents | Safe initial SOAR demonstration | No automatic IP block, identity disablement, or destructive action |
| Defender for Cloud | Supplies posture recommendations | Supplementary CSPM evidence | Foundational posture only; paid plans are not a dependency |

## Application design

The workload is a small Python FastAPI service. It is deliberately API-only;
there is no React front end or payment-processing implementation.

| Endpoint | Normal outcome | Security telemetry purpose |
|---|---|---|
| `GET /health` | `200` | Service-health check |
| `POST /login` | `200` or `401` | Emits `authentication_success` or `authentication_failure` |
| `GET /account/{id}` | `200`, `401`, or `403` | Models customer-data access |
| `GET /transactions/{id}` | `200`, `401`, or `403` | Models transaction-data access |
| `GET /admin` | `403` for unauthorized callers | Emits `restricted_endpoint_access` |
| `GET /config` | `403` or no sensitive content | Reconnaissance signal |
| `GET /debug` | `403` or no sensitive content | Reconnaissance signal |

`/admin`, `/config`, and `/debug` exist only to create controlled attack
simulation signals. They must never return secrets, configuration, or actual
debug diagnostics.

## Data flows

| ID | Flow | Authentication and authorization | Security observations |
|---|---|---|---|
| DF-01 | Customer → HTTPS → App Service | Application-level request handling; public TLS endpoint | HTTP result and structured security event where relevant |
| DF-02 | App Service → Blob Storage | Managed identity; `Storage Blob Data Reader` at the storage-account scope | Data-plane access and Azure resource logs where enabled |
| DF-03 | App Service → Key Vault | Managed identity; `Key Vault Secrets User` at vault scope | Secret access needs never enter source or configuration |
| DF-04 | App Service → DCR → Log Analytics | Managed identity; DCR ingestion permission | Structured event reaches `NovaPaySecurity_CL` |
| DF-05 | Azure control plane → Activity Log → Log Analytics → Sentinel | Azure platform diagnostic setting | Administrative changes become searchable in `AzureActivity` |
| DF-06 | Log Analytics → KQL rule → Sentinel alert/incident | Sentinel service authorization | Detection evidence and analyst workflow |
| DF-07 | Sentinel incident → automation rule → Logic App | Explicit Sentinel/playbook and managed-identity permissions | Incident tag/comment and run history |

## Trust boundaries

| ID | Boundary | Primary threat | Required controls and evidence |
|---|---|---|---|
| TB-01 | Untrusted internet → NovaPay App Service | Credential attacks, probing, malformed requests | HTTPS, endpoint authorization, safe error handling, structured application events, Sentinel detections |
| TB-02 | GitHub → Microsoft Entra ID/Azure | Workflow or supply-chain compromise | OIDC federation restricted to repository/ref/environment, protected GitHub workflow, scoped deployment RBAC, Activity Log |
| TB-03 | App Service → Blob Storage and Key Vault | Workload identity misuse or data access beyond need | System-assigned managed identity, resource-scoped data roles, no storage keys in the app |
| TB-04 | App Service → DCR/Log Analytics | Forged, malformed, or unavailable telemetry | OAuth token acquisition, DCR schema/transform, least-privilege DCR role, ingestion-health validation |
| TB-05 | Azure control plane → SIEM | Unnoticed or uninvestigated administrative change | Subscription Activity Log export, `AzureActivity` queries and sensitive-operation analytic rule |
| TB-06 | Sentinel → Logic App/action target | Automation expands blast radius | Explicit run permission, managed identity, minimum incident-write permission, non-destructive MVP action |

## Resource organisation and naming

All workload resources are in one PoV resource group to make cleanup, cost
attribution, and evidence collection simple.

```text
Azure subscription
└── rg-novapay-dev
    ├── asp-novapay-dev                 App Service plan
    ├── app-novapay-<unique>            Python API
    ├── stnovapay<unique>               Storage account
    ├── kv-novapay-<unique>             Key Vault
    ├── law-novapay-dev                 Log Analytics workspace
    ├── dcr-novapay-security            Data Collection Rule
    ├── logic-novapay-response          Logic App playbook
    └── policy-novapay-storage-security Policy assignment (scoped appropriately)
```

The GitHub federated identity and any narrowly scoped bootstrap permissions are
created by a separate bootstrap process because a pipeline cannot create its
own initial Azure trust safely.

## Deliberate MVP exclusions

The following are valid enterprise capabilities but are excluded because they
would dilute the PoV's primary security story or materially increase cost and
operational complexity:

- AKS, Azure Container Apps, and virtual-machine hosting
- Azure SQL and other database platforms
- Front Door, WAF, Application Gateway, API Management, and Azure Firewall
- VNet integration, private endpoints, and private DNS
- Conditional Access, Purview, Intune, Defender for Endpoint, and multicloud
- Automatic IP blocking or destructive automated containment

The absence of private endpoints is an explicit trade-off, not an assertion
that the MVP is production-complete. Compensating controls are Entra
authentication, Azure RBAC, anonymous Blob access disabled, secure Terraform
defaults, and the Azure Policy deny guardrail. A future design can add App
Service VNet integration, private endpoints, and private DNS.

## References

- [Requirement-to-control mapping](08-requirement-control-mapping.md)
- [Identity and access design](10-identity-access-design.md)
- [Logging and detection design](11-logging-detection-design.md)
- [Threat model](12-threat-model.md)
- [Azure Storage Zero Trust guidance](https://learn.microsoft.com/security/zero-trust/azure-infrastructure-storage)
- [Azure Monitor Logs Ingestion API](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview)
