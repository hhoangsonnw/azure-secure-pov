# NovaPay — Requirement-to-Control Mapping

## Purpose

This document translates NovaPay's outcome-based security requirements into
specific controls, Azure capabilities, implementation work, and future
evidence. It is the primary traceability record for the solution architecture.

This is a design baseline only. No Azure resources are deployed in Step 2;
implementation and evidence collection begin in later steps.

## Traceability model

```text
Business risk
    ↓
Security requirement
    ↓
Security control
    ↓
Azure technology / implementation
    ↓
Repeatable evidence
```

For example, credential exposure (`R-02`) is reduced by `SEC-02`, which is
implemented as managed-identity authentication and a protected Key Vault
secret. Evidence will show that the application has no static Azure credential
and can obtain the permitted secret at runtime.

## Control mapping

| Requirement | Related business risk | Security control | Azure technology / tool | Planned implementation | Planned evidence |
|---|---|---|---|---|---|
| SEC-01 — Reproducible infrastructure | R-10 — configuration drift | Version-controlled Infrastructure as Code | Terraform | Separate bootstrap and workload Terraform roots; reviewed plans | Source files, `terraform validate`/plan output, clean deployment record |
| SEC-02 — Secure secrets | R-02 — credential exposure; R-09 — CI/CD identity compromise | Secretless workload authentication and a protected secret store | System-assigned managed identity; Azure Key Vault | App uses `DefaultAzureCredential`; only a fake upstream API key is stored in Key Vault | Credential scan, app configuration review, successful Key Vault runtime access |
| SEC-03 — Least privilege | R-03 — excessive privilege; R-09 | Identity-based authorization at the smallest practical scope | Microsoft Entra ID; Azure RBAC | Resource-scoped data-plane roles for the app; narrowly scoped deployment and automation permissions | Role-assignment export, allowed action, denied administrative action |
| SEC-04 — Cloud configuration guardrails | R-01 — data exposure; R-10 | Policy-as-code with deny enforcement | Azure Policy | Assign a policy that denies storage accounts allowing anonymous Blob access | Policy assignment and compliance state; intentionally insecure deployment denied |
| SEC-05 — Centralized telemetry | R-07 — loss of visibility | Central security logging | Log Analytics workspace; diagnostic settings; Logs Ingestion API | Route custom events, selected App Service resource logs, and Activity Log to one workspace | Table query results, diagnostic-setting configuration, ingestion validation |
| SEC-06 — Authentication attack detection | R-04 — credential attack | Behavioural detection over structured authentication events | Microsoft Sentinel; KQL | Scheduled rule detects repeated `authentication_failure` events by source IP in five minutes | Analytic-rule export, generated alert and incident |
| SEC-07 — Reconnaissance detection | R-05 — endpoint reconnaissance | Application-security detection and correlation | App telemetry; Microsoft Sentinel; KQL | Detect requests for `/admin`, `/config`, `/debug`, and `/.env` | Simulated requests, custom-table query, incident |
| SEC-08 — Administrative auditing | R-06 — unauthorized administrative change | Control-plane audit logging | Azure Activity Log → Log Analytics | Export subscription Activity Log to the workspace; query administrative changes | Diagnostic setting, `AzureActivity` query, sensitive-operation alert |
| SEC-09 — Automated response | R-08 — slow or inconsistent response | SOAR workflow with a bounded initial action | Sentinel automation rule; Azure Logic Apps | Trigger playbook from a credential-attack incident; tag and comment on the incident | Automation-rule history, Logic App run, updated incident |
| SEC-10 — Security validation | R-10; R-07 | API-driven control validation | Python; Azure SDK/REST; Azure CLI where appropriate | Validation commands confirm selected resource settings, role assignments, telemetry, and policy behaviour | Machine-readable validation results and pass/fail report |
| SEC-11 — Secure CI/CD | R-09 — CI/CD identity compromise | Workload identity federation | GitHub Actions; GitHub OIDC; Microsoft Entra ID | GitHub trust is limited to the repository, protected branch/environment, and expected audience; no client secret | Federated credential configuration, workflow run, absence of Azure client secret |
| SEC-12 — Security evidence | Multiple | Automated evidence collection | `povctl`; Azure APIs; Markdown/JSON | Collect only non-secret configuration and validation output into a timestamped report | Generated Markdown/JSON evidence pack and redacted screenshots where useful |

## Design rules derived from the mapping

1. A workload identity authenticates the app; Azure RBAC authorizes each action.
   Authentication and authorization are therefore deliberately separate.
2. A control is not complete because a service exists. Every MVP control needs a
   future observable test and retained evidence.
3. Preventive and detective controls are paired where practical. For example,
   Azure Policy prevents anonymous Blob access while policy compliance and
   Activity Log support investigation.
4. The proof of value uses synthetic data and fake secrets only. Evidence must
   never include tokens, connection strings, or sensitive values.

## SEC-04 guardrail scenario

The required preventive-control demonstration is deliberately small and
unambiguous:

```text
Terraform requests allow_blob_public_access = true
    ↓
Assigned Azure Policy evaluates the requested storage account
    ↓
Deny effect rejects the create or update request
    ↓
Terraform reports a policy denial
    ↓
The result is preserved as PoV evidence
```

The workload's secure configuration will set anonymous Blob access to `false`.
The policy assignment is a defence against future drift and a measurable
demonstration of `SEC-04`, not a substitute for secure Terraform defaults.

## Architecture coverage

| Architecture element | Why it exists | Requirements addressed |
|---|---|---|
| Azure App Service and Python API | A small managed application attack surface that can produce meaningful security events | SEC-05, SEC-06, SEC-07, SEC-10, SEC-12 |
| Azure Blob Storage | Holds small synthetic customer and transaction data without database-engineering scope | SEC-02, SEC-03, SEC-04 |
| Azure Key Vault | Holds the one fake external-service secret outside code and configuration | SEC-02, SEC-03 |
| System-assigned managed identity | Removes the app's need for an Azure credential | SEC-02, SEC-03 |
| Azure Policy | Stops the chosen high-risk configuration before it is applied | SEC-04 |
| Log Analytics workspace and DCR | Central destination and controlled schema for application and platform telemetry | SEC-05 |
| Microsoft Sentinel and KQL | Turns observable events into detections, incidents, and investigation context | SEC-06, SEC-07, SEC-08 |
| Logic App playbook | Demonstrates a safe, consistent response action | SEC-09 |
| GitHub OIDC federation | Authenticates the deployment workflow without a long-lived Azure secret | SEC-01, SEC-11 |
| Terraform and `povctl` | Make infrastructure and the validation record repeatable | SEC-01, SEC-10, SEC-12 |

## References

- [NovaPay security requirements](../customer/06-security-requirements.md)
- [NovaPay assets and risks](../customer/04-assets-and-risks.md)
- [Prevent anonymous read access to Blob data](https://learn.microsoft.com/azure/storage/blobs/anonymous-read-access-prevent)
- [Logs Ingestion API overview](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview)
- [Authenticate GitHub Actions to Azure with OIDC](https://learn.microsoft.com/azure/developer/github/connect-from-azure-openid-connect)
