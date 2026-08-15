# NovaPay — Identity and Access Design

## Design objective

NovaPay uses Microsoft Entra ID as the authentication plane and Azure RBAC as
the authorization plane. Identities receive only the access needed for their
single purpose, at the smallest practical scope, for the shortest practical
duration.

```text
Authentication: Who is making this request?
    Microsoft Entra ID, managed identity, or GitHub OIDC federation

Authorization: What may that identity do?
    Azure RBAC assignment at a resource group or resource scope
```

No application, workflow, or playbook uses a long-lived Azure client secret.

## Identity inventory

| Identity | Purpose | Authentication method | Authorization model | Lifecycle |
|---|---|---|---|---|
| Human administrator | Bootstrap, break-glass administration, investigation, and demonstration | Microsoft Entra user authentication; MFA and least-privileged elevation where available | Time-bounded administrator roles; not the day-to-day app identity | Managed outside the application; reviewed before and after the PoV |
| GitHub deployment identity | Runs Terraform for the approved repository/environment | GitHub-issued OIDC token exchanged through an Entra federated identity credential | Narrow workload deployment roles; no blanket subscription Owner | Created by bootstrap; federation is removed when project access ends |
| App Service managed identity | Reads synthetic data, reads one fake secret, and submits security telemetry | System-assigned managed identity via `DefaultAzureCredential` | Resource-specific data-plane roles only | Created/deleted with App Service |
| Logic App managed identity | Adds a tag and comment to an eligible Sentinel incident | Logic App managed identity or connector service identity | Minimum incident-write/respond permission only | Created/deleted with Logic App; reviewed with automation scope |
| Sentinel service / automation connection | Invokes the incident-triggered playbook | Sentinel automation authorization, separate from a human analyst | Only permission needed to invoke the named playbook | Configured with the playbook and reviewed in testing |

## Bootstrap and CI/CD trust

The initial deployment trust is a deliberate bootstrap action, not something
the CI pipeline creates for itself.

```text
Privileged human administrator
    │ one-time, reviewed bootstrap Terraform
    ▼
Entra application/service principal or user-assigned managed identity
    ├── federated identity credential restricted to NovaPay GitHub subject
    └── scoped Azure RBAC
             │
             ▼
GitHub Actions workload
    │ requests GitHub OIDC token
    ▼
Microsoft Entra ID validates issuer, audience, and subject
    ▼
Short-lived Azure access token → Terraform workload deployment
```

The federation must bind to the NovaPay repository and an exact protected
branch or GitHub environment (for example,
`repo:<owner>/<repository>:environment:dev`). The deployment workflow declares
`id-token: write` only in the job that signs in to Azure. The client ID, tenant
ID, and subscription ID may be held as GitHub configuration values; they are
identifiers, not credentials. `AZURE_CLIENT_SECRET` must not exist.

### Deployment authorization

| Principal | Scope | Intended permissions | Explicit exclusions |
|---|---|---|---|
| Bootstrap administrator | Tenant/subscription only while setting up trust | Create federated credential, initial resource group, and constrained role assignments | Not used by the routine workflow |
| GitHub deployment identity | `rg-novapay-dev` | `Contributor` to create and manage workload resources | `Owner`; broad subscription access; Entra directory administration |
| GitHub deployment identity, only if Terraform manages RBAC assignments | `rg-novapay-dev` | `Role Based Access Control Administrator` or equivalent narrowly scoped role-assignment permission | Role assignment outside the PoV resource group |
| Governance bootstrap identity | Policy-assignment scope only | `Resource Policy Contributor` to assign the approved policy definition | General resource deployment or broader policy administration |

The exact combination is validated in Step 3 against Terraform's final
resource graph. If the workflow does not manage a type of role assignment, it
does not receive the associated assignment permission.

## App Service authorization

The application is identity-based end to end. Its code obtains a token through
`DefaultAzureCredential`; it does not read an Azure service principal password,
Storage account key, or Key Vault password.

| Resource / operation | App role | Scope | Why this is the minimum needed |
|---|---|---|---|
| Read `customers.json` and `transactions.json` | `Storage Blob Data Reader` | NovaPay storage account | Enables only Blob data read; cannot create VMs, alter RBAC, or manage the subscription |
| Read `demo-upstream-api-key` | `Key Vault Secrets User` | NovaPay Key Vault | Enables secret retrieval without vault-management rights |
| Upload events to DCR stream | `Monitoring Metrics Publisher` | `dcr-novapay-security` | Grants the data-collection permission used by the Logs Ingestion API; no workspace administration |

The Storage role is read-only because the MVP application has no requirement
to modify the synthetic dataset. If a later feature needs writes, it must add a
separate requirement, threat assessment, and narrowly scoped role change.

## Key Vault and storage access choices

| Decision | Design |
|---|---|
| Secret contents | One fake `demo-upstream-api-key`; no real payment credential or user secret |
| Secret retrieval | App Service managed identity requests it from Key Vault at runtime |
| Storage authentication | Microsoft Entra token from the managed identity |
| Storage authorization | `Storage Blob Data Reader` at the Storage-account scope |
| Storage keys | Not used by the application; shared-key access is restricted where practical |
| Public data access | Blob container remains private and account-level anonymous Blob access is disabled |

## Sentinel and Logic App authorization

Automation is a privileged boundary, so the initial playbook is intentionally
non-destructive:

```text
Sentinel incident
    ↓ permitted automation rule
Logic App playbook
    ↓ managed identity / explicit connector authorization
Add AUTO-INVESTIGATED tag and structured investigation comment
```

The Sentinel connection receives permission to run only the nominated
playbook. The Logic App identity receives the least incident-management
permission needed to update the incident (for example, the applicable
Microsoft Sentinel responder capability at the workspace/resource-group
scope). It receives no `Owner`, subscription-wide `Contributor`, RBAC write,
or resource-deletion role.

The response comment may contain source IP, detection name, time window, and
recommended analyst action. It must not copy bearer tokens, application
secrets, or raw credentials into an incident.

## Human access model

Human access is separate from automation. Day-to-day development and security
investigation should use named Entra identities and role assignments rather
than shared accounts. The PoV assumes the human administrator has enough
pre-existing tenant/subscription rights to bootstrap the project, but the
architecture does not depend on retaining broad Owner access for routine work.

Suggested operational separation:

| Activity | Preferred actor | Expected scope |
|---|---|---|
| Bootstrap federated trust and initial policy | Administrator | Minimal tenant/subscription scope required |
| Deploy application infrastructure | GitHub workflow | `rg-novapay-dev` |
| Read customer/transaction data | App Service identity | NovaPay Storage account |
| Investigate an incident | Security analyst | Sentinel/Log Analytics read and incident response scope |
| Enrich an eligible incident | Logic App identity | Sentinel incident-management scope |

## Access validation cases

| Test | Expected result | Requirement evidence |
|---|---|---|
| App retrieves the permitted Blob objects | Succeeds | SEC-02, SEC-03 authorized-access evidence |
| App retrieves `demo-upstream-api-key` | Succeeds without an application credential | SEC-02 runtime authentication evidence |
| App attempts Storage write or resource-management action | Denied | SEC-03 least-privilege evidence |
| GitHub workflow signs in using OIDC | Succeeds only from trusted subject | SEC-11 workflow and federation evidence |
| Workflow runs from an untrusted ref/repository | Entra token exchange is rejected | SEC-11 trust-boundary evidence |
| Logic App handles eligible incident | Adds only the defined tag/comment | SEC-09 playbook run evidence |

## Design constraints and future improvements

- System-assigned identity is selected for the single App Service because its
  lifecycle matches the workload. A user-assigned identity is a future option
  only if multiple resources must share an identity.
- Role assignments are resource-scoped in the PoV. Enterprise use may add
  Privileged Identity Management, access reviews, group-based assignments, and
  Conditional Access.
- The app's public endpoint is intentional for attack simulation. A production
  design may add private ingress or a front-end security layer after the core
  controls are proven.

## References

- [Target architecture](09-target-architecture.md)
- [Requirement-to-control mapping](08-requirement-control-mapping.md)
- [Use Azure Login with GitHub OIDC](https://learn.microsoft.com/azure/developer/github/connect-from-azure-openid-connect)
- [Managed identities for Azure resources](https://learn.microsoft.com/entra/identity/managed-identities-azure-resources/overview)
- [Azure RBAC built-in roles](https://learn.microsoft.com/azure/role-based-access-control/built-in-roles)
