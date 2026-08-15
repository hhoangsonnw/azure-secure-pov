# NovaPay — Current State Assessment

## 1. Overview

NovaPay is currently in the early stages of adopting Microsoft Azure for
customer-facing workloads.

The development team has significant freedom to deploy cloud resources,
while the small security team performs mostly manual reviews.

The organization currently lacks a standardized cloud security architecture,
centralized security monitoring, automated security validation, and automated
incident response.

The purpose of this assessment is to identify the key security gaps that the
Azure Secure-by-Design Proof of Value will address.

---

## 2. Current Deployment Model

The current deployment process is primarily manual.

Developers may create or modify Azure resources directly without a consistent
Infrastructure-as-Code deployment process.

Conceptually, the environment currently operates as follows:

```text
Developer
    |
    | Manual deployment
    v
Microsoft Azure
    |
    +---------------------+
    |                     |
    v                     v
Web Application        Storage
    |
    v
Application Configuration
including secrets