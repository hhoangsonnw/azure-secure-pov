# NovaPay — Proof of Value Success Criteria

## 1. Purpose

This document defines how NovaPay will determine whether the Azure
Secure-by-Design Proof of Value successfully meets the agreed security
requirements.

Each success criterion must be:

- observable;
- repeatable;
- measurable where practical;
- supported by technical evidence.

The PoV is considered successful when the defined mandatory criteria can be
demonstrated consistently.

---

# SC-01 — Reproducible Environment Deployment

## Objective

Demonstrate that the NovaPay security environment can be created from
source-controlled infrastructure definitions.

## Test

Deploy a clean demonstration environment from the repository.

## Pass Condition

Core PoV infrastructure deploys successfully without manually creating the
required resources through the Azure Portal.

## Related Requirement

SEC-01

## Evidence

- deployment logs;
- Infrastructure-as-Code repository;
- deployed resource inventory.

---

# SC-02 — Insecure Configuration Prevention

## Objective

Demonstrate that a high-risk cloud configuration can be automatically blocked.

## Test

Attempt to deploy an intentionally prohibited Azure configuration.

Example scenario:

```text
Developer
    |
    v
Insecure infrastructure definition
    |
    v
Azure deployment attempted
    |
    v
Security governance control
    |
    v
DENIED