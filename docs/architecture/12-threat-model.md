# NovaPay — Threat Model

## Purpose and scope

This threat model examines the frozen NovaPay MVP architecture in
[the target architecture](09-target-architecture.md). It uses the project's
existing risk identifiers to make threats traceable to preventive, detective,
and response controls.

The scope is the internet-facing Python API, deployment trust, managed
identities, Azure data services, telemetry pipeline, Sentinel, and Logic App.
It is not a full PCI DSS assessment, penetration test, availability assessment,
or enterprise landing-zone threat model.

## Method

Each threat is assessed qualitatively:

| Rating | Meaning |
|---|---|
| Likelihood | Low, Medium, or High likelihood in the PoV's public/demo context |
| Impact | Low, Medium, or High potential effect on confidentiality, integrity, availability, or security operations |
| Residual risk | Remaining risk after the MVP control design; requires acceptance, monitoring, or a future enhancement |

Risk references used in this document:

| Risk ID | Risk |
|---|---|
| R-01 | Customer-data exposure from insecure storage configuration |
| R-02 | Credential or secret exposure |
| R-03 | Excessive workload privilege |
| R-04 | Credential attack against customer login |
| R-05 | Application endpoint reconnaissance |
| R-06 | Unauthorised or uninvestigated administrative change |
| R-07 | Loss of security visibility |
| R-08 | Slow, inconsistent, or unsafe security response |
| R-09 | CI/CD identity compromise |
| R-10 | Configuration drift or insecure infrastructure change |

## Assets and trust boundaries

| Asset | Security property | Important boundaries |
|---|---|---|
| A-01 — Synthetic customer and transaction data | Confidentiality and integrity | TB-03: App Service to Blob Storage |
| A-02 — NovaPay API | Availability, safe request handling, and observability | TB-01: Internet to App Service |
| A-03 — Workload and deployment identities | Credential safety and least privilege | TB-02 and TB-03 |
| A-04 — Azure configuration and policies | Integrity and auditability | TB-02 and TB-05 |
| A-05 — Security telemetry and incidents | Integrity, availability, and appropriate access | TB-04, TB-05, and TB-06 |
| A-06 — Logic App automation | Bounded authority and predictable action | TB-06: SIEM to response |

## Threat summary

| Threat | Risk | Prevent | Detect | Respond |
|---|---|---|---|---|
| TH-01 Credential attack | R-04 | Application access control and safe login handling | KQL/Sentinel login-failure rule | Playbook enriches incident; analyst investigates |
| TH-02 Endpoint reconnaissance | R-05 | Restricted endpoints and safe responses | KQL/Sentinel path-correlation rule | Incident for analyst review |
| TH-03 Public storage | R-01 | Secure Terraform defaults and Azure Policy deny guardrail | Policy compliance and Activity Log | Correct configuration; preserve denial evidence |
| TH-04 Secret exposure | R-02 | Managed identity, Key Vault, repository secret scanning | CI checks and configuration review | Remove/rotate fake secret and investigate exposure |
| TH-05 App identity compromise | R-03 | Resource-scoped least privilege | Azure and application logs | Disable/recreate workload and review role assignments |
| TH-06 CI/CD identity compromise | R-09 | GitHub OIDC, restricted federation subject, scoped RBAC | GitHub workflow history and Azure Activity Log | Disable federation/role access; investigate workflow |
| TH-07 Insecure IaC | R-10 | Review, Terraform validation, security scan, Azure Policy | Plan review and policy evaluation | Block deployment; remediate definition |
| TH-08 RBAC modification | R-06 | Restricted administrator and deployment permissions | AzureActivity/Sentinel administrative-change rule | Investigate and revert unauthorized assignment |
| TH-09 Logging loss | R-07 | IaC-managed diagnostics and DCR configuration | Validation checks and telemetry-health queries | Restore route; assess visibility gap |
| TH-10 SOAR abuse | R-08 | Minimum Logic App authority; non-destructive action | Automation and workflow run history | Disable workflow and revoke/remediate identity access |

## Detailed threats

### TH-01 — Credential attack against login

| Attribute | Assessment |
|---|---|
| Scenario | An attacker repeatedly submits login attempts to the public API, possibly against several demo usernames. |
| Assets / risk | A-01, A-02; R-04 |
| Likelihood / impact | High / Medium |
| Preventive design | Application returns controlled 200 or 401 outcomes and does not expose credentials or detailed authentication diagnostics. |
| Detection design | Structured authentication_failure events are grouped by SourceIP in DET-01. |
| Response design | Sentinel creates an incident; the playbook tags and enriches it for analyst action. |
| Residual risk | The MVP does not rate-limit or automatically block IP addresses. Production controls may add rate limiting, bot protection, WAF, and stronger customer authentication. |

### TH-02 — Application endpoint reconnaissance

| Attribute | Assessment |
|---|---|
| Scenario | An attacker probes /.env, /admin, /config, and /debug to discover exposed configuration or administrative functions. |
| Assets / risk | A-02; R-05 |
| Likelihood / impact | High / Medium |
| Preventive design | Sensitive endpoints require authorization or return a safe 403/404 with no configuration, source code, stack trace, or secret. |
| Detection design | The API emits a structured security event; DET-02 correlates distinct suspicious paths by source IP. |
| Response design | Sentinel incident provides context for an analyst. |
| Residual risk | Public probing remains possible by design. A future front-end/WAF layer can reduce exposure. |

### TH-03 — Storage becomes anonymously accessible

| Attribute | Assessment |
|---|---|
| Scenario | A developer or compromised workflow requests a storage account that permits anonymous Blob access. |
| Assets / risk | A-01, A-04; R-01 |
| Likelihood / impact | Medium / High |
| Preventive design | Terraform configures anonymous Blob access as disabled; Azure Policy deny effect rejects attempts to allow it. |
| Detection design | Policy compliance results and control-plane records provide observable evidence. |
| Response design | Fix the definition, retain the denied deployment evidence, and investigate any attempted production change. |
| Residual risk | The PoV has no private endpoint. Entra-based access and the deny guardrail reduce but do not replace private network segmentation. |

### TH-04 — Secret committed to GitHub or application configuration

| Attribute | Assessment |
|---|---|
| Scenario | A developer commits an upstream API key, Azure credential, or storage key to source control. |
| Assets / risk | A-03; R-02 |
| Likelihood / impact | Medium / High |
| Preventive design | Managed identity removes Azure app credentials; Key Vault holds the one fake external-secret example; CI/repository scanning checks for secrets. |
| Detection design | Secret-scanning and code-review output; configuration review confirms no static Azure credential. |
| Response design | Remove the value from history where appropriate, rotate/recreate it, and review access. |
| Residual risk | A Key Vault secret can still be disclosed by unsafe application logging or human handling. The event contract prohibits secret values. |

### TH-05 — Application managed identity compromise

| Attribute | Assessment |
|---|---|
| Scenario | An attacker gains code execution or token access in the application context. |
| Assets / risk | A-01, A-03, A-04; R-03 |
| Likelihood / impact | Medium / High |
| Preventive design | The identity can read only the designated Blob data, one vault secret, and the DCR stream. It cannot create VMs, alter RBAC, change policy, or manage the subscription. |
| Detection design | App telemetry, resource logging where available, Activity Log for management actions, and validation of role assignments. |
| Response design | Stop/recreate the workload identity path, remove affected assignments, rotate the fake secret, and investigate logs. |
| Residual risk | Read access to synthetic Blob data remains an intentional capability. Production data would require additional isolation and monitoring. |

### TH-06 — CI/CD identity compromise

| Attribute | Assessment |
|---|---|
| Scenario | A malicious GitHub workflow, repository change, or untrusted ref attempts Azure deployment access. |
| Assets / risk | A-03, A-04; R-09 |
| Likelihood / impact | Medium / High |
| Preventive design | Entra federation validates the GitHub issuer, audience, and narrow repository/ref/environment subject; Azure RBAC is resource-group scoped. |
| Detection design | GitHub workflow history and Azure Activity Log show token-authenticated resource changes. |
| Response design | Disable the federated credential and workflow access, revoke scoped permissions if needed, investigate commits and deployments. |
| Residual risk | Workflow source remains a supply-chain asset. Protected branches, review, pinned actions, and GitHub environment protections are needed during implementation. |

### TH-07 — Insecure infrastructure-as-code change

| Attribute | Assessment |
|---|---|
| Scenario | A Terraform change would weaken storage or diagnostic configuration. |
| Assets / risk | A-01, A-04, A-05; R-10 |
| Likelihood / impact | Medium / High |
| Preventive design | Pull-request review, Terraform validation, security scanning, secure defaults, and Azure Policy deny enforcement. |
| Detection design | Terraform plan review, policy evaluation, and Activity Log. |
| Response design | Block the deployment, remediate source, and capture the policy-denial evidence. |
| Residual risk | Azure Policy only covers defined rules. Review and validation remain necessary for the rest of the configuration. |

### TH-08 — Unauthorised RBAC modification

| Attribute | Assessment |
|---|---|
| Scenario | A privileged or compromised identity creates a role assignment to expand access. |
| Assets / risk | A-01, A-03, A-04; R-06 |
| Likelihood / impact | Medium / High |
| Preventive design | Only designated bootstrap/deployment actors may write role assignments; app and playbook identities cannot. |
| Detection design | Activity Log export and DET-03 identify roleAssignments write/delete operations. |
| Response design | Investigate caller and correlation ID; remove unauthorised assignment through approved administration. |
| Residual risk | A highly privileged subscription administrator can still make changes. Enterprise controls can add PIM and stronger approval workflows. |

### TH-09 — Security log manipulation or visibility loss

| Attribute | Assessment |
|---|---|
| Scenario | Diagnostic settings, DCR configuration, or application ingestion fails or is altered, leaving the SOC blind. |
| Assets / risk | A-05; R-07 |
| Likelihood / impact | Medium / High |
| Preventive design | Deploy diagnostics and DCR through IaC; limit who can change them. |
| Detection design | Telemetry-health queries, configuration validation, and DET-03 for diagnostic-setting changes. |
| Response design | Restore the IaC-managed configuration, identify gap duration, and record the incident. |
| Residual risk | The MVP does not implement a separate immutable log archive or multi-region SIEM. |

### TH-10 — SOAR automation abuse

| Attribute | Assessment |
|---|---|
| Scenario | A misconfigured or compromised playbook uses excessive rights to make harmful changes. |
| Assets / risk | A-04, A-05, A-06; R-08 |
| Likelihood / impact | Low / High |
| Preventive design | Logic App identity has only the incident-update permission needed; initial action is tag/comment enrichment, not containment. |
| Detection design | Automation-rule configuration, Logic App run history, and Sentinel incident history. |
| Response design | Disable the automation rule/playbook, revoke the identity permission, and investigate workflow runs. |
| Residual risk | Automated response still has authority to alter incident records. Future containment requires a new threat model and approval/rollback design. |

## Security assumptions and accepted residual risks

- All attack simulations target only NovaPay PoV resources owned and controlled
  by the project author.
- The application processes synthetic data only. This lowers privacy impact but
  does not remove the need to model confidentiality.
- The MVP has public App Service ingress and no private endpoints, VNet
  integration, WAF, or DDoS architecture. These are consciously deferred.
- There is no automatic blocking, user disablement, or destructive response.
- Azure service and platform logging is relied on for management visibility;
  cross-tenant and enterprise SOC use cases are outside scope.

## Validation linkage

| Threats primarily validated by | Planned proof |
|---|---|
| TH-01 and TH-02 | Controlled attack simulator generates events, KQL rules create documented incidents |
| TH-03 and TH-07 | Intentionally insecure Storage configuration is rejected by Azure Policy |
| TH-04 through TH-06 | Credential/configuration scan, OIDC workflow test, role assignment review, allowed/denied access tests |
| TH-08 through TH-10 | Activity Log queries, diagnostic/DCR validation, and non-destructive playbook run history |

## References

- [Target architecture and trust boundaries](09-target-architecture.md)
- [Identity and access design](10-identity-access-design.md)
- [Logging and detection design](11-logging-detection-design.md)
- [Azure Storage public-access prevention](https://learn.microsoft.com/azure/storage/blobs/anonymous-read-access-prevent)
