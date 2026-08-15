
# NovaPay — Assumptions, Constraints, and Scope

## 1. Purpose

This document defines the assumptions, constraints, and scope boundaries for
the Azure Secure-by-Design Proof of Value.

The goal is to prevent unnecessary architecture complexity and ensure the PoV
remains technically meaningful, reproducible, and affordable.

---

# 2. Business Assumptions

## A-01 — Microsoft Azure is the Primary Cloud Platform

NovaPay has selected Microsoft Azure as the primary cloud platform for the
Customer Portal.

The PoV will therefore prioritize Microsoft-native security capabilities.

---

## A-02 — Small Security Operations Team

NovaPay has approximately two dedicated security analysts.

The solution should therefore minimize repetitive manual security operations
where practical.

---

## A-03 — Customer Portal is Business-Critical

The NovaPay Customer Portal is considered a business-critical application.

Security controls should prioritize:

- protection of customer information;
- secure access;
- configuration integrity;
- monitoring;
- incident detection and response.

---

## A-04 — Synthetic Data Only

The PoV will not process real customer, banking, payment, or personal
information.

All demonstration data will be synthetic.

---

# 3. Technical Constraints

## C-01 — Infrastructure Must Be Reproducible

Core Azure infrastructure should be deployable using source-controlled
Infrastructure as Code.

Manual Azure Portal deployment should be minimized.

---

## C-02 — Student-Level Cost

The environment must remain affordable for a student project.

Where possible, the project should use:

- Azure student credits;
- free tiers;
- trial capabilities;
- low-volume telemetry;
- short-lived Azure resources.

---

## C-03 — Environment Must Be Disposable

Azure resources should be designed so that the environment can be destroyed
when not required.

This reduces unnecessary cloud cost.

---

## C-04 — Limited Telemetry Volume

Attack simulations will generate only the amount of telemetry required to
validate detection scenarios.

The project will not generate enterprise-scale log volume.

---

## C-05 — Safe Attack Simulation

All attack simulations must target only project resources owned and controlled
by the project author.

No attack simulation will target public third-party systems.

---

## C-06 — Controlled Complexity

The project will prioritize integration depth and security reasoning over the
number of Microsoft services included.

A technology will be added only where it provides a clear architectural or
security benefit.

---

# 4. Security Assumptions

## S-01 — Least Privilege

Users, applications, and deployment identities should receive the minimum
permissions required to perform their intended functions.

---

## S-02 — Secrets Should Be Minimized

The architecture should avoid static cloud credentials wherever an
identity-based authentication mechanism is available.

---

## S-03 — Security Events Must Be Observable

Security-relevant activity used in PoV scenarios must produce sufficient
telemetry for investigation and detection.

---

## S-04 — Preventive and Detective Controls Are Both Required

The architecture should demonstrate both:

### Preventive controls

Controls designed to stop insecure behavior before or during execution.

### Detective controls

Controls designed to identify suspicious or unauthorized behavior after or
while it occurs.

---

# 5. Project Scope

The initial Proof of Value will include:

- one customer-facing demonstration workload;
- Azure infrastructure deployment using Infrastructure as Code;
- workload identity and secret protection;
- least-privilege access;
- selected Azure configuration guardrails;
- centralized security telemetry;
- Microsoft security monitoring;
- several attack simulations;
- detection engineering;
- one automated incident-response scenario;
- programmatic validation of selected controls;
- customer-facing documentation and presentation material.

---

# 6. Out of Scope

The initial Proof of Value will not attempt to implement:

- a production payment-processing system;
- enterprise-scale Azure landing zones;
- multi-region disaster recovery;
- full PCI DSS certification;
- real customer data;
- enterprise identity lifecycle management;
- full Microsoft 365 security architecture;
- Microsoft Intune device management;
- enterprise endpoint security deployment;
- multicloud architecture;
- production Kubernetes infrastructure;
- large-scale SOC operations;
- enterprise-scale SIEM ingestion;
- production availability SLAs;
- advanced AI security architecture.

These capabilities may be considered future extensions but are not required to
demonstrate the core PoV objectives.

---

# 7. Design Principle

The PoV will follow the principle:

> Implement the smallest architecture that can clearly demonstrate the
> customer's required security outcomes.

The goal is not to maximize the number of Azure services.

The goal is to demonstrate that security requirements can be translated into
working, testable, and explainable cloud controls.