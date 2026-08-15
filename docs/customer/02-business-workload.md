# NovaPay Customer Portal

## Purpose

The NovaPay Customer Portal is a customer-facing web application that
allows users to:

- authenticate;
- view account information;
- retrieve transaction history;
- manage account profile information.

## Business criticality

The application is considered business-critical because:

1. Customers depend on it to access financial services.
2. Unauthorized access could expose customer information.
3. Service disruption could affect business operations.
4. Security incidents could cause regulatory and reputational impact.

## Information processed

The Proof of Value will use synthetic data only.

Example data:

- Customer ID
- Name
- Email address
- Account number
- Synthetic transaction records

No real financial or personal data will be used.

## Expected users

### External

Customers accessing the application through the internet.

### Internal

Developers responsible for application deployment.

Cloud administrators responsible for Azure infrastructure.

Security analysts responsible for monitoring and incident response.

## Security objectives

The workload should provide:

- confidentiality of customer information;
- integrity of application and cloud configuration;
- availability of the customer-facing service;
- least-privilege access;
- secure secret management;
- centralized security logging;
- detection of suspicious activity;
- auditability of administrative actions;
- repeatable infrastructure deployment;
- automated response to selected threats.