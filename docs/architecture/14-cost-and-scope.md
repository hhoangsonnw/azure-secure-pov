# NovaPay — Cost and Scope

## Purpose

This document sets cost guardrails and freezes the boundary of the NovaPay
Secure-by-Design proof of value. It intentionally classifies cost sensitivity
rather than publishing fragile price estimates: Azure pricing, free grants,
regions, retention choices, and subscriptions can change.

No resource is deployed in Step 2. Cost is reviewed before every later
deployment.

## MVP scope

The MVP includes:

- One internet-facing Python/FastAPI demonstration API on Azure App Service.
- Synthetic customer and transaction JSON data in a private Blob container.
- A system-assigned managed identity with minimal Storage, Key Vault, and DCR
  ingestion permissions.
- One fake external-service secret in Key Vault.
- Terraform for bootstrap and workload infrastructure.
- GitHub Actions OIDC federation to Azure.
- Azure Policy enforcement that denies storage configuration permitting
  anonymous Blob access.
- One Log Analytics workspace with App Service, application, and Activity Log
  telemetry routes.
- A DCR and custom NovaPaySecurity_CL table for structured API events.
- Sentinel rules for credential attack, reconnaissance, and sensitive
  administrative change.
- One non-destructive Logic App response that tags and comments on a selected
  incident.
- Foundational Defender for Cloud posture as optional evidence, not a paid
  feature dependency.
- Programmatic validation and a redacted Markdown/JSON evidence report.

## Explicitly out of scope

The initial PoV does not include:

- Real customer, payment, banking, or personal data.
- Production payment flows, PCI DSS certification, production SLAs, or
  multi-region disaster recovery.
- AKS, VM administration, Azure SQL, Cosmos DB, or other database engineering.
- Azure Front Door, WAF, Application Gateway, API Management, Azure Firewall,
  VNet integration, private endpoints, or private DNS.
- Entra Conditional Access, PIM, Intune, Purview, Defender for Endpoint, or
  broad Microsoft 365 security architecture.
- High-volume load testing, enterprise-scale SIEM ingestion, or multicloud.
- Automated IP blocking, resource deletion, identity disablement, or other
  destructive response.

These exclusions are design choices. They prevent unrelated implementation
work from obscuring the requirements that the PoV is intended to prove.

## Resource inventory and cost sensitivity

| Resource / capability | Planned purpose | Cost posture | Primary guardrail |
|---|---|---|---|
| Resource group, managed identity, Azure RBAC, Azure Policy | Organisation, identity, authorization, governance | Always/mostly low cost | Do not assign unnecessary broad roles or policies |
| Storage account and small private Blob container | Synthetic data | Low at tiny data/operation volume | Store only synthetic JSON; delete with workload |
| Key Vault | One fake secret and managed-identity access demonstration | Low at tiny operation volume | Keep operations and versions small; no production secret vault |
| App Service plan and App Service | Python API hosting | Cost-sensitive | Select a suitable low-cost development SKU; stop/delete when not demonstrating |
| Log Analytics workspace | Central logs and Sentinel data source | Cost-sensitive, driven by ingestion and retention | Send only required categories; control volume and retention |
| Microsoft Sentinel | SIEM analytics and incidents | Cost-sensitive, driven by workspace/Sentinel data volume | Use only required data sources and short controlled simulations |
| Data Collection Rule | Custom event schema/routing | Low direct resource cost; indirect ingestion cost | Strict event schema; exclude request bodies and noisy debug data |
| Logic App | Non-destructive automated response | Cost-sensitive, driven by executions/connectors | Trigger only selected incident type; use small controlled tests |
| Defender for Cloud | Foundational posture evidence | Foundational CSPM is intended as a low/no-additional-cost posture source; paid plans are cost-sensitive | Do not enable paid Defender plans without explicit review |
| Private networking | Future hardening only | Cost-sensitive | Not included in MVP |

The Activity Log export path is selected for audit value. Azure documentation
states that Activity Log data export to Log Analytics does not incur ingestion
charges, though retention beyond included allowances and other workspace data
can incur cost. Final billing is checked in the actual subscription.

## Cost-control rules

1. Deploy workload resources only while developing, validating, or
   demonstrating the PoV.
2. Use tiny synthetic data and the minimum telemetry volume necessary to prove
   each detection.
3. Never load-test the environment or intentionally generate enterprise-scale
   failed-login traffic.
4. Keep one Log Analytics workspace and only required diagnostic categories.
5. Configure retention deliberately and review it before deployment.
6. Avoid databases, AKS, private endpoints, and other services outside MVP
   requirements.
7. Do not enable a paid Defender plan, premium Logic App connector, or higher
   App Service SKU without recording the reason and expected cost impact.
8. Destroy the disposable workload environment after the demo when it is no
   longer needed. Preserve only redacted evidence and approved Terraform state
   required for repeatability.
9. Review Cost Management after initial deployment and after each attack
   simulation or significant configuration change.

## Deployment lifecycle

    1. Review Terraform plan, resource SKUs, diagnostic routes, and expected scope.
    2. Deploy only the required bootstrap/workload components.
    3. Validate required controls with bounded test data and controlled simulations.
    4. Collect redacted evidence and record a resource inventory.
    5. Review observed cost and remove avoidable telemetry or idle compute.
    6. Tear down workload resources when the demonstration is complete.
    7. Confirm deletion and retain non-secret evidence only.

Bootstrap identity and policy configuration may have a scope/lifecycle separate
from the disposable resource group. Their cleanup is explicitly reviewed rather
than assumed to occur with group deletion.

## Naming standard

Assumptions:

| Name element | Value |
|---|---|
| Project | novapay |
| Environment | dev |
| Primary resource group | rg-novapay-dev |

| Resource | Naming pattern | Example |
|---|---|---|
| App Service plan | asp-novapay-dev | asp-novapay-dev |
| App Service | app-novapay-unique | app-novapay-a1b2c3 |
| Key Vault | kv-novapay-unique | kv-novapay-a1b2c3 |
| Storage account | stnovapayunique | stnovapaya1b2c3 |
| Log Analytics workspace | law-novapay-dev | law-novapay-dev |
| Data Collection Rule | dcr-novapay-security | dcr-novapay-security |
| Logic App | logic-novapay-response | logic-novapay-response |
| Policy assignment | policy-novapay-storage-security | policy-novapay-storage-security |

The unique suffix is deterministic or documented in Terraform output. It is
not a substitute for resource tags, traceability, or secure configuration.

## Required tags

Where the resource type supports tags, Terraform applies a consistent minimal
set:

| Tag | Value / example | Purpose |
|---|---|---|
| project | novapay | Cost and inventory grouping |
| environment | dev | Lifecycle and policy context |
| owner | project-author | Accountability |
| workload | customer-portal | Architecture traceability |
| managed-by | terraform | Drift and deployment context |
| data-classification | synthetic | Prevents misunderstanding of PoV data |
| expiry-review | YYYY-MM-DD | Prompts cleanup review |

Tag values must not contain secret values, customer data, or sensitive
operational details.

## Scope-change gate

A proposed service or feature is added only when all of the following are
documented:

1. The requirement or threat it addresses.
2. Why the existing MVP control is insufficient.
3. Its new trust boundary, required identity/RBAC, telemetry, and evidence.
4. Cost and teardown impact.
5. Whether it changes a previously accepted ADR.
6. The validation case that proves it works.

This gate keeps the PoV focused on integration depth and explainable security
outcomes instead of Azure service count.

## References

- [Target architecture](09-target-architecture.md)
- [Architecture decisions](13-architecture-decisions.md)
- [Requirement-to-control mapping](08-requirement-control-mapping.md)
- [Azure Monitor Activity Log pricing guidance](https://learn.microsoft.com/azure/azure-monitor/essentials/activity-log#export-activity-log)
- [Microsoft Defender for Cloud pricing](https://learn.microsoft.com/azure/defender-for-cloud/concept-cloud-security-posture-management-overview)
