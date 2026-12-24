# Security (S) | PRFS-MTOD

> **Key question:** Can this implementation be exploited?

Security evaluates whether an implementation protects identities, permissions, data, secrets, and operations **in its actual deployment context**. A code review alone is insufficient: security depends on application behavior, cloud configuration, connected systems, deployment model, and operational controls.

**Guiding principle:** A secure cloud platform does not automatically make an application secure. Verify which controls the provider supplies, which the team must configure, and which the application must implement.

---
![Functionality](./images/Security-dim.png)
---

## 1. Scope and security context

Before scoring, the developer and reviewer should establish:

- **Business context:** What transactions and data are sensitive? What is the impact of unauthorized access, modification, or disclosure?
- **Threat exposure:** Is the service public, private, internal, partner-facing, or multi-tenant? Which actors and trust boundaries exist?
- **Identity model:** Human users, service accounts, workloads, third parties, and machine-to-machine calls.
- **Deployment:** On-premises, AWS, Azure, hybrid; IaaS, containers, serverless, PaaS, or SaaS.
- **Data lifecycle:** Classification, collection, transit, storage, retention, backup, deletion, and residency requirements.
- **Dependencies:** APIs, databases, queues, identity providers, libraries, CI/CD, and external vendors.
- **Ownership:** Which team owns each security control, and how is its operation verified?
- **Risk posture:** Applicable organizational policies, contracts, compliance obligations, and incident-response expectations.

**Context gate:** If deployment architecture, data sensitivity, or control ownership is unknown, record the assessment as **provisional**. Do not award a 4 or 5 until relevant controls have evidence.

## 2. Evaluation areas

### 2.1 Authentication

**Question:** Can the system reliably establish who or what is calling it?

- Verify trusted identity providers and token/session validation, including issuer, audience, expiration, and signature where applicable.
- Review session lifecycle, credential recovery, MFA requirements, and service-to-service authentication.
- Reject unauthenticated access to protected operations; test invalid, expired, and revoked credentials.
- Distinguish identity established by an API gateway from identity verified or propagated to downstream services.

**Evidence:** Identity-flow diagram, authentication configuration, negative tests, token-validation review.

### 2.2 Authorization

**Question:** Can an authenticated identity access only the permitted resources and actions?

- Enforce authorization server-side at each protected operation and object boundary.
- Test horizontal and vertical privilege escalation, cross-tenant access, and object-level authorization.
- Apply least privilege to users, services, cloud identities, and database access.
- Treat UI hiding and gateway authentication as insufficient substitutes for business authorization.

**Evidence:** Permission matrix, policy/config review, cross-role and cross-tenant tests.

### 2.3 Input validation and output safety

**Question:** Can untrusted data change intended execution or reach unsafe sinks?

- Validate type, length, format, range, and business constraints at trust boundaries.
- Use parameterized database operations and context-appropriate output encoding.
- Review injection, unsafe deserialization, path handling, file uploads, and server-side request forgery exposure.
- Avoid a generic “sanitize everything” rule: choose validation, encoding, and safe APIs appropriate to the data and destination.

**Evidence:** Boundary inventory, security-focused tests, static analysis findings, reviewed queries and output handling.

### 2.4 Secret management

**Question:** Can credentials or keys leak or be misused?

- Keep secrets out of source code, build artifacts, logs, and unprotected configuration.
- Prefer managed identity/workload identity where appropriate; use a secrets manager for necessary credentials.
- Scope access narrowly; establish rotation, revocation, and emergency response processes.
- Verify CI/CD and runtime access separately.

**Evidence:** Secret scanning, identity permissions, secret-store configuration, rotation procedure.

### 2.5 PII and sensitive-data handling

**Question:** Is sensitive data protected throughout its lifecycle?

- Identify PII, financial, health, and other regulated or confidential data where relevant.
- Minimize collection and exposure; limit fields returned by APIs and written to logs.
- Assess encryption in transit and at rest, key access, backups, retention, deletion, and access auditing.
- Review tenant isolation and downstream data sharing.
- Confirm requirements with the organization's privacy/security owners rather than assuming one universal rule.

**Evidence:** Data-flow and classification records, encryption settings, retention policy, access tests.

### 2.6 OWASP Top 10 and supply-chain risks

Use the [OWASP Top 10:2025](https://top10.owasp.org/2025/) as a risk-awareness baseline, not as a complete security certification:

1. A01 Broken Access Control
2. A02 Security Misconfiguration
3. A03 Software Supply Chain Failures
4. A04 Cryptographic Failures
5. A05 Injection
6. A06 Insecure Design
7. A07 Authentication Failures
8. A08 Software or Data Integrity Failures
9. A09 Security Logging and Alerting Failures
10. A10 Mishandling of Exceptional Conditions

Review dependencies, container images, build pipelines, artifact integrity, and exception handling in addition to application source code.

### 2.7 Security logging, detection, and response

- Record security-relevant actions with useful actor, action, target, outcome, and correlation context.
- Never expose credentials, raw tokens, or unnecessary PII in logs.
- Define alert ownership, investigation paths, retention, and incident escalation.
- Test that a suspicious or denied action produces the expected telemetry without leaking sensitive details.

## 3. Deployment platform and shared responsibility

**Developer responsibility includes understanding deployment context, even when a platform or security team operates the infrastructure.** Developers do not necessarily configure every cloud control, but must identify assumptions, dependencies, and evidence required for the application to be secure.

| Layer or control | Typical provider contribution | Team/application verification |
| --- | --- | --- |
| Physical datacenter and underlying infrastructure | Cloud provider manages underlying facilities and infrastructure | Select services and understand the applicable shared-responsibility model |
| Managed runtime/OS | Depends on IaaS vs PaaS/serverless service | Identify patching and runtime responsibilities |
| Network exposure | Platform offers network and filtering controls | Confirm ingress/egress, private endpoints, segmentation, and intended reachability |
| Identity | Cloud provides IAM/identity services | Configure roles, workload identities, authentication, and least privilege |
| Data protection | Platform offers encryption and key services; some services encrypt by default | Verify settings, key permissions, application data flows, and sensitive-data access |
| Application logic | Provider cannot validate business-specific authorization rules | Implement and test object-level and business-rule access control |
| Monitoring | Platform offers logging and detection services | Enable relevant signals, protect logs, assign alert owners, and test response |

### AWS review prompts

- Which services are used: EC2, ECS/EKS, Lambda, API Gateway, RDS, S3, etc.?
- Who owns guest OS patching, container images, IAM policies, security groups, bucket policies, and encryption settings for **these specific services**?
- Are workload roles least-privileged? Are secrets and audit events handled appropriately?
- Are application-level authentication and authorization independently verified?

AWS distinguishes security **of** the cloud from security **in** the cloud; customer duties vary by service. See [AWS shared responsibility](https://aws.amazon.com/compliance/shared-responsibility-model/).

### Azure review prompts

- Which services are used: Virtual Machines, App Service, Functions, AKS, Azure SQL, Storage, etc.?
- Which OS/runtime, networking, identity, and configuration controls are provider-managed, shared, or customer-managed?
- Are managed identities, role assignments, secrets, and network exposure configured for least privilege?
- Does the application enforce business-level access checks independently of Microsoft Entra ID authentication?

Azure describes differing responsibilities across IaaS, PaaS, and SaaS, while customer data, identities, and configurations remain customer responsibilities. See [Azure shared responsibility](https://learn.microsoft.com/en-us/azure/security/fundamentals/shared-responsibility).

**Review rule:** “AWS/Azure handles security” is not acceptable evidence. Name the service, control, owner, configuration, and verification result.

## 4. Security review checklist

### Application
- [ ] Are untrusted inputs validated at each relevant boundary?
- [ ] Are database queries parameterized and outputs encoded for their destination?
- [ ] Is authentication required and validated for protected operations?
- [ ] Is authorization enforced server-side, including object and tenant boundaries?
- [ ] Are secrets excluded from code and logs, with managed storage and rotation?
- [ ] Is sensitive data minimized and encrypted where required?
- [ ] Are dependencies and build artifacts reviewed for supply-chain risks?
- [ ] Are exceptions handled without exposing sensitive implementation details?

### Deployment and operations
- [ ] Is the production architecture and exposure model documented?
- [ ] Is the provider/team/application responsibility for each control identified?
- [ ] Are IAM, network, storage, and runtime configurations reviewed?
- [ ] Are required security events logged, protected, monitored, and actionable?
- [ ] Are backups, retention, key access, and incident response considered?
- [ ] Are security assumptions validated in the actual target environment?

### Review evidence
- [ ] Are threat scenarios and trust boundaries documented?
- [ ] Are negative authorization and input tests present?
- [ ] Are SAST, dependency, secret, and configuration scan findings triaged?
- [ ] Are critical/high findings fixed or formally risk-accepted by an authorized owner?
- [ ] Is the final assessment traceable to tests, configurations, and accountable reviewers?

## 5. Rubric (1–5)

| Score | Assessment | Suggested interpretation |
| --- | --- | --- |
| **1** | **Critical vulnerability** | Confirmed or strongly evidenced critical exposure, such as unrestricted sensitive access; urgent remediation required. |
| **2** | **High risk** | Material security gaps, weak controls, or serious unmitigated findings; not ready for ordinary production approval. |
| **3** | **Basic protection** | Core controls exist, but evidence, threat coverage, or deployment verification is incomplete. |
| **4** | **Secure implementation** | Context-specific controls are implemented and verified; no unresolved unacceptable findings; ownership is clear. |
| **5** | **Security-first design** | Threat-informed design, defense in depth, verified cloud responsibilities, automated checks, tested detection/response, and ongoing improvement. |

### Scoring guidance

- Rate **actual risk and evidence**, not the number of security products installed.
- A critical exploitable issue should prevent a passing overall security rating regardless of other strengths.
- Missing deployment or ownership evidence limits confidence; mark the score **provisional** rather than guessing.
- Document severity, exploitability, exposure, business impact, compensating controls, and remediation owner.
- Scores are a PRFS-MTOD review aid, **not** a substitute for penetration testing, formal risk acceptance, or compliance assessment.

## 6. Governing factor I: Quality Economics

**Key question:** What does the chosen security posture cost or save across the software lifecycle?

Consider both **preventive investment** and **downstream risk/cost**:

| Measure | Examples of what to record |
| --- | --- |
| Prevention effort | Threat modeling, secure coding, reviews, tests, cloud-control configuration, training |
| Detection and response | Monitoring, triage, incident investigation, containment, recovery |
| Remediation and rework | Vulnerability fixes, emergency patches, regression testing, redeployment |
| Operational security | Identity, key management, scanning, logging, retention, vendor services |
| Business impact | Downtime, customer impact, contractual exposure, investigation and notification costs where applicable |
| Residual risk | Unresolved findings, risk acceptance, exposure duration, and accountable owners |

**Suggested measurement:** Compare similar projects or the same project before/after adoption using consistent scope, time period, incident severity, and accounting rules. Record adoption overhead explicitly. Do not treat hypothetical avoided breaches as realized savings or claim that PRFS-MTOD has proven financial ROI without evidence.

A useful reporting structure is:

`Security lifecycle cost = prevention + security operations + incident response + remediation + other non-overlapping realized costs`

Track residual risk separately from realized cost; avoid double-counting labor and incident expenses. Security controls can add ongoing costs while reducing exposure, so evaluate both.

## 7. Governing factor II: Continuous Quality Learning

**Key question:** What did a security review, near miss, or incident teach us about the next implementation?

1. Capture the finding, affected assets, deployment context, impact, and evidence.
2. Identify the failure origin: requirement, threat model, architecture, code, test, cloud configuration, deployment, or monitoring.
3. Fix and validate the affected implementation and configuration.
4. Update versioned requirements, design guidance, coding/AI prompts, review checklists, and security tests.
5. Link the change to its finding or incident ID, approval, and regression evidence.
6. Reassess subsequent releases for recurrence and measure remediation effort.

### Example: Cross-tenant data exposure

A multi-tenant API correctly authenticates callers but fails to enforce ownership of a requested record.

- **Immediate correction:** Enforce server-side tenant/object authorization and add negative tests.
- **Architecture correction:** Specify tenant isolation at every relevant data-access boundary.
- **Prompt/specification correction:** Require explicit authorization tests for another tenant's resource.
- **Cloud-context check:** Verify that gateway authentication or IAM controls were not incorrectly assumed to enforce business-level tenant isolation.
- **Learning measure:** Track recurrence, review detection time, and remediation effort.

The lesson should change future development inputs, not only the vulnerable line of code.

## 8. Applying Security to AI-generated code

Before generation, provide the assistant with **non-secret** security context:

- Application purpose, threat model, trust boundaries, and sensitive-data classification.
- Authentication and authorization contracts, including tenant/object boundaries.
- Deployment target (e.g., AWS Lambda or Azure App Service) and explicit shared-responsibility assumptions.
- Approved libraries, secret handling, encryption, logging, and dependency requirements.
- Required negative tests and security acceptance criteria.

After generation, review the implementation and deployment configuration independently. AI-generated code should not receive a higher score merely because it appears idiomatic or passes functional tests.

### Copy-ready security review prompt

> Evaluate this implementation using PRFS-MTOD Security (S). First identify missing business, data, threat, and deployment context. Distinguish application responsibilities from cloud-provider and platform-team controls for the actual services used. Review authentication, authorization, input validation, secrets, sensitive data, OWASP Top 10:2025 risks, dependencies, logging, and exception handling. For each finding, provide the affected component, evidence, risk, recommended mitigation, responsible owner, and verification test. Do not assume cloud controls are enabled. Assign a provisional 1–5 score using the PRFS-MTOD rubric, explain confidence and missing evidence, and propose updates to tests and development specifications for Continuous Quality Learning. Do not invent configurations or claim tests were run unless evidence is supplied.

## 9. Suggested review record

| Field | Record |
| --- | --- |
| Change / PR | Identifier and revision |
| Feature and business context | Purpose and sensitive operations |
| Deployment | Provider, services, environment, exposure |
| Trust boundaries | Users, services, data stores, external systems |
| Sensitive data | Classification and handling requirements |
| Shared-responsibility owners | Provider / platform team / application team |
| Security findings | Severity, evidence, impacted assets, remediation |
| Verification | Tests, scans, configuration checks, reviewer |
| PRFS-MTOD Security score | 1–5, provisional/final, rationale |
| Quality Economics | Prevention, operations, remediation, realized costs |
| Continuous Quality Learning | Updated spec/prompt/test, version, incident link |
| Decision | Approved, blocked, or formally accepted risk |

## 10. References

- [PRFS-MTOD README: Security (S)](https://github.com/rajsandilya/PRFS-MTOD/blob/main/README.md#security-s)
- [PRFS-MTOD Governing Factors](https://github.com/rajsandilya/PRFS-MTOD/blob/main/docs/Governing-Factors.md)
- [OWASP Top 10:2025](https://top10.owasp.org/2025/)
- [AWS Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/)
- [Microsoft Azure Shared Responsibility](https://learn.microsoft.com/en-us/azure/security/fundamentals/shared-responsibility)

*This is a proposed expansion of the PRFS-MTOD Security dimension. It is guidance for engineering reviews, not a claim that any particular implementation has been audited.*
