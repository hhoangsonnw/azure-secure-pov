# NovaPay — Architecture Decision Records

## Purpose

These records capture the material decisions that freeze the NovaPay MVP
architecture. A decision is accepted for the PoV unless marked otherwise.
Changes require an updated record, impact assessment, and traceability review.

---

## ADR-001 — Use Azure App Service for the Python API

**Status:** Accepted

### Context

NovaPay needs an internet-facing Python demonstration workload that supports
managed identity, Azure RBAC, telemetry, governance, and attack simulation.

### Options considered

- Azure Virtual Machine
- Azure Kubernetes Service (AKS)
- Azure Container Apps
- Azure App Service

### Decision

Host the FastAPI application on Azure App Service.

### Rationale

App Service provides managed web hosting and direct Python support without
turning the PoV into an operating-system, container-registry, or Kubernetes
administration project. It retains the identity and telemetry integrations
needed to prove the security requirements.

### Consequences

- The PoV can focus on cloud identity, governance, logging, detection, and
  response.
- Kubernetes, node, ingress, and container-orchestration controls are outside
  MVP scope.
- Public ingress remains a deliberate attack-simulation boundary.

---

## ADR-002 — Use Blob Storage instead of Azure SQL

**Status:** Accepted

### Context

The workload needs a small synthetic customer and transaction dataset so that
the application can demonstrate protected data access.

### Options considered

- Azure SQL Database
- Azure Cosmos DB
- Azure Blob Storage with JSON objects

### Decision

Store customers.json and transactions.json in a private Blob container.

### Rationale

The security objective is data access through managed identity and RBAC, not
database engineering. Blob Storage is low-cost, simple to dispose of, and still
supports meaningful data-plane authorization and a strong public-access
guardrail demonstration.

### Consequences

- The API uses a simple synthetic data model.
- Relational schema, query performance, backups, and database threat modelling
  are explicitly not demonstrated.
- The application identity receives read-only Blob data access.

---

## ADR-003 — Use a system-assigned managed identity for App Service

**Status:** Accepted

### Context

SEC-02 prohibits static Azure credentials in source code or application
configuration. The single App Service needs access to Blob Storage, Key Vault,
and the DCR.

### Options considered

- Application service principal with client secret
- Application certificate credential
- User-assigned managed identity
- System-assigned managed identity

### Decision

Enable a system-assigned managed identity on the NovaPay App Service and grant
it resource-scoped roles.

### Rationale

The identity lifecycle aligns with the one App Service lifecycle, eliminating
the need to provision, store, or rotate an Azure credential. It demonstrates
the standard DefaultAzureCredential design pattern cleanly.

### Consequences

- Deleting the App Service removes this identity, so its roles must be managed
  declaratively and cleanup must be verified.
- A user-assigned identity is deferred until there is a genuine shared-identity
  requirement.
- Managed identity authenticates; Azure RBAC separately authorizes actions.

---

## ADR-004 — Use the Azure Monitor Logs Ingestion API with a direct DCR endpoint

**Status:** Accepted

### Context

Application security events must reach Log Analytics as structured,
queryable data. The legacy HTTP Data Collector API is not the target
architecture for a new PoV.

### Options considered

- Only stdout/App Service logging
- Legacy Log Analytics Data Collector API
- Azure Monitor Logs Ingestion API through a DCE
- Azure Monitor Logs Ingestion API through a direct DCR endpoint

### Decision

Use the Logs Ingestion API, a custom NovaPaySecurity_CL table, and a DCR with a
direct ingestion endpoint.

### Rationale

The current ingestion architecture supports OAuth authentication,
DCR-controlled schema/transformation, and custom tables. A direct DCR endpoint
removes the need for a separate DCE when private-link connectivity is not part
of the design.

### Consequences

- The app requires DCR ingestion permission and must handle telemetry-delivery
  errors safely.
- DCR/table configuration becomes part of the Terraform and validation scope.
- A DCE is a future option for private-link or other advanced requirements.

---

## ADR-005 — Do not use private endpoints or VNet integration in the MVP

**Status:** Accepted

### Context

Private networking would strengthen a production design but introduces VNet
integration, private endpoints, private DNS, debugging effort, and added cost.

### Options considered

- App Service VNet integration with private endpoints for Storage and Key Vault
- Public Azure service endpoints with identity-based data access

### Decision

Use public Azure service endpoints for the MVP. Do not add private endpoints,
VNet integration, private DNS, Azure Firewall, or Application Gateway.

### Rationale

The PoV must remain affordable and explainable while concentrating on the
requirements it explicitly proves. The relevant compensating controls are
Microsoft Entra authentication, resource-scoped Azure RBAC, anonymous Blob
access disabled, secure Terraform defaults, and Azure Policy enforcement.

### Consequences

- The MVP is not asserted to be production-complete network architecture.
- A future enterprise iteration can add VNet integration, private endpoints,
  private DNS, and controlled ingress.
- The decision and residual risk are documented in the threat model.

---

## ADR-006 — Use one Log Analytics workspace

**Status:** Accepted

### Context

The PoV generates small telemetry volume and needs easy cross-source
correlation between application events, App Service logs, and Azure Activity.

### Options considered

- Separate application, security, SOC, and development workspaces
- One Log Analytics workspace: law-novapay-dev

### Decision

Use law-novapay-dev as the sole MVP workspace and Sentinel data source.

### Rationale

One workspace provides the required correlation while minimizing configuration,
cost, retention, and evidence-collection complexity.

### Consequences

- Workspace access must still be scoped appropriately.
- The design does not demonstrate enterprise workspace segregation,
  cross-workspace queries, or central SOC tenancy.
- Any later split must update DCR destinations, diagnostics, detections, and
  cost analysis.

---

## ADR-007 — Use GitHub Actions OIDC federation for CI/CD

**Status:** Accepted

### Context

Terraform deployment needs Azure authorization without embedding an Azure
client secret in GitHub or the repository.

### Options considered

- Static service-principal secret in GitHub
- Static certificate credential
- GitHub Actions OIDC federation to Microsoft Entra ID

### Decision

Authenticate GitHub Actions with a GitHub-issued OIDC token and an Entra
federated identity credential, constrained to the trusted repository and
protected ref/environment.

### Rationale

OIDC exchanges an asserted GitHub workload identity for a short-lived Azure
token. It avoids a long-lived Azure secret and gives a clear trust boundary
that can be audited and restricted.

### Consequences

- Bootstrap Terraform or an approved administrator must create the initial
  Entra trust and RBAC assignment.
- Workflow permissions, action versions, branch protection, and federation
  claims are security-critical configuration.
- Azure client ID, tenant ID, and subscription ID remain identifiers, but no
  client secret is stored.

---

## ADR-008 — Start automated response with non-destructive enrichment

**Status:** Accepted

### Context

SEC-09 requires automated response. Automated IP blocking, account disabling,
or configuration changes can create an unsafe blast radius in a learning PoV.

### Options considered

- Automatically block source IPs
- Automatically disable identities or revoke roles
- Tag and enrich the Sentinel incident for an analyst

### Decision

The initial Logic App adds the AUTO-INVESTIGATED tag and a structured comment
to eligible credential-attack incidents.

### Rationale

The workflow proves Sentinel-to-Logic-App orchestration, permission scoping,
and evidence collection without changing production-like access or network
state. It is safe to replay in a controlled demonstration.

### Consequences

- A human analyst remains responsible for containment and remediation.
- The Logic App gets only incident-update authority, not subscription-wide
  management permissions.
- Destructive containment is a future change that needs approval, rollback,
  and a new threat-model review.

---

## ADR-009 — Keep a single disposable PoV resource group

**Status:** Accepted

### Context

NovaPay needs an affordable, short-lived environment that a student can deploy,
demonstrate, evidence, and tear down.

### Options considered

- Separate app, monitoring, security, and network resource groups
- One workload resource group: rg-novapay-dev

### Decision

Place workload resources in rg-novapay-dev. Retain bootstrap identity and
governance responsibilities separately where Azure scope requires it.

### Rationale

A single group makes cost attribution, teardown, inventory, and Terraform
state easier without weakening the controls being demonstrated.

### Consequences

- This is not the target operating model for a multi-team enterprise.
- The resource group is a natural scope boundary for the deployment identity.
- Future separation requires explicit logging, RBAC, and dependency redesign.

## References

- [Target architecture](09-target-architecture.md)
- [Identity and access design](10-identity-access-design.md)
- [Logging and detection design](11-logging-detection-design.md)
- [Cost and scope](14-cost-and-scope.md)
