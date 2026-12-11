# DAY 1 — SECURITY FUNDAMENTALS: THE CIA TRIAD

## 1. Project Overview

The CIA Triad is one of the fundamental concepts in cybersecurity. It represents three core principles used to protect information systems and data:

1. **Confidentiality** — Protecting information from unauthorized access.
2. **Integrity** — Protecting information from unauthorized modification.
3. **Availability** — Ensuring information and systems remain accessible when needed.

These principles help organizations design security controls, identify vulnerabilities, reduce risks, and protect business operations.

### Learning Objectives

By the end of this lesson, I should be able to:

- Explain the CIA Triad in simple terms.
- Differentiate confidentiality, integrity, and availability.
- Identify security issues that affect each principle.
- Recommend appropriate security controls.
- Apply the CIA Triad to a realistic IT environment.

---

# 2. Understanding the CIA Triad

## A. CONFIDENTIALITY

### Definition

Confidentiality ensures that sensitive information is accessible only to authorized users, applications, or systems.

Its purpose is to prevent unauthorized individuals from viewing, accessing, or disclosing protected information.

In an organization, not every employee should have access to every file, application, or system. Access should depend on the employee's responsibilities and authorization.

### Real-World Examples

- Only HR employees should access confidential employee records.
- Only authorized IT administrators should access privileged system configurations.
- Employees should not be able to view another department's confidential documents without permission.
- AWS S3 buckets containing company backups should not be publicly accessible.

### Common Threats to Confidentiality

| Threat | Description |
|---|---|
| Phishing | Attackers trick employees into revealing credentials. |
| Credential theft | Stolen usernames and passwords are used to access accounts. |
| Unauthorized access | Individuals access information without permission. |
| Data leakage | Sensitive information is accidentally or intentionally exposed. |
| Misconfigured storage | Cloud storage is configured to allow unintended public access. |

### Recommended Security Controls

| Security Control | Purpose |
|---|---|
| Multi-Factor Authentication (MFA) | Adds another verification factor during login. |
| Role-Based Access Control (RBAC) | Limits access based on assigned job responsibilities. |
| Least Privilege | Gives users only the permissions necessary for their tasks. |
| Encryption | Helps protect information from unauthorized disclosure. |
| Access Reviews | Identifies and removes unnecessary permissions. |

### IT Support / IAM Scenario

An employee contacts the IT Service Desk because they cannot access a shared company folder.

Before granting access, the IT support analyst must verify the employee's identity and check whether the employee is authorized to access that folder.

The analyst should not simply grant access because someone requested it.

**Security principle:** Confidentiality.

**Why?** The organization must prevent unauthorized users from accessing sensitive information.

---

## B. INTEGRITY

### Definition

Integrity ensures that information remains accurate, complete, and trustworthy throughout its lifecycle.

It protects data against unauthorized modification, deletion, or manipulation.

Organizations rely on accurate information to make decisions and perform daily operations. If information is modified without authorization, the organization may make incorrect decisions or experience operational problems.

### Real-World Examples

- Employee payroll information must not be modified by unauthorized individuals.
- IT administrators should prevent unauthorized changes to server configurations.
- Financial records should remain accurate and protected from unauthorized modifications.
- Backup files should be protected against unauthorized deletion or alteration.

### Common Threats to Integrity

| Threat | Description |
|---|---|
| Unauthorized modification | Someone changes information without approval. |
| Malware | Malicious software modifies or damages files. |
| Insider threat | An employee intentionally or accidentally changes important data. |
| Data corruption | Information becomes damaged or incomplete. |
| Unauthorized deletion | Important records or files are deleted without permission. |

### Recommended Security Controls

| Security Control | Purpose |
|---|---|
| Access Permissions | Restricts who can modify or delete information. |
| Audit Logs | Records activities and changes performed by users or systems. |
| File Integrity Monitoring | Detects unexpected changes to important files. |
| Versioning | Helps recover previous versions of files or objects. |
| Checksums and Hashing | Helps detect whether data has been altered. |
| Change Management | Ensures important system changes are reviewed and approved. |

### IT Support / Cloud Scenario

An administrator notices that an important configuration file on a company server has been modified unexpectedly.

The IT team reviews system logs to identify the account responsible for the change, determines whether it was authorized, and restores the correct configuration if necessary.

**Security principle:** Integrity.

**Why?** The organization must ensure that its configurations and information remain accurate and are not changed without authorization.

---

## C. AVAILABILITY

### Definition

Availability ensures that authorized users can access systems, applications, and information whenever they are needed.

A secure system must not only protect information but also remain operational and accessible.

If an important business application becomes unavailable, employees may be unable to perform their responsibilities, customers may lose access to services, and business operations may be interrupted.

### Real-World Examples

- Employees should be able to access company applications during business hours.
- A company website should remain accessible to customers.
- Critical business data should be recoverable after hardware failure.
- Cloud infrastructure should be designed to reduce service interruptions.

### Common Threats to Availability

| Threat | Description |
|---|---|
| Denial-of-Service (DoS) | Attempts to make a service unavailable by overwhelming it with traffic or requests. |
| Hardware Failure | A server, disk, or network device stops functioning. |
| Power Outage | A loss of electrical power interrupts system operations. |
| Software Failure | An application crashes or stops responding. |
| Ransomware | Malicious software can prevent access to files or systems. |
| Network Outage | Connectivity problems prevent users from reaching services. |

### Recommended Security Controls

| Security Control | Purpose |
|---|---|
| Regular Backups | Allows data recovery after loss or corruption. |
| Redundancy | Provides alternative components or systems when one fails. |
| Load Balancing | Distributes incoming traffic across multiple servers. |
| Disaster Recovery Planning | Defines how systems and services can be restored. |
| Monitoring and Alerts | Helps IT teams identify service interruptions. |
| High Availability Architecture | Reduces the impact of individual infrastructure failures. |

### IT Support / Cloud Scenario

Employees report that the company's web application is unavailable.

The IT support analyst checks the service status, network connectivity, server health, and monitoring alerts. The infrastructure team investigates the affected server and restores service using the organization's recovery procedures.

**Security principle:** Availability.

**Why?** The organization must ensure that authorized users can access critical services when they need them.

---

# 3. CIA TRIAD COMPARISON

| Principle | Main Objective | Main Security Concern | Example |
|---|---|---|---|
| Confidentiality | Protect information from unauthorized access. | Data exposure | Unauthorized employee viewing payroll records. |
| Integrity | Protect information from unauthorized changes. | Data manipulation | Unauthorized modification of company records. |
| Availability | Keep systems and information accessible. | Service disruption | Company website becomes unavailable. |

### Easy Way to Remember

- **Confidentiality:** Who can see the information?
- **Integrity:** Can we trust that the information is accurate?
- **Availability:** Can authorized users access the information when needed?

All three principles work together to protect an organization's information and technology resources.

---

# 4. PRACTICAL APPLICATION — FICTIONAL COMPANY SECURITY ASSESSMENT

## Scenario

A fictional company operates an IT environment with the following resources:

- Employee accounts and company email.
- Shared folders containing confidential employee records.
- Windows workstations used by employees.
- IT support accounts used for troubleshooting.
- An AWS EC2 instance hosting a company web application.
- An Amazon S3 bucket used to store application backups.

As an entry-level IT Security Analyst, I need to identify possible security issues and recommend controls based on the CIA Triad.

## Security Assessment Matrix

| Security Principle | Possible Security Issue | Potential Impact | Recommended Protection |
|---|---|---|---|
| Confidentiality | Unauthorized access to employee records. | Exposure of sensitive employee information. | RBAC, MFA, and least privilege. |
| Confidentiality | S3 backup bucket is publicly accessible. | Unauthorized exposure of backup data. | Block Public Access, restrictive bucket policies, and encryption. |
| Integrity | Unauthorized changes to company files. | Inaccurate or manipulated information. | File permissions, audit logging, and versioning. |
| Integrity | Unauthorized modification of EC2 configurations. | Application malfunction or security compromise. | Restricted administrative permissions and change management. |
| Availability | EC2 web server becomes unavailable. | Employees or customers cannot access the application. | Health monitoring, recovery procedures, and redundancy. |
| Availability | Important backup files are deleted. | Difficulty recovering business data. | Backup protection, versioning, and restricted deletion permissions. |

## Analysis

The assessment shows that security issues can affect more than one principle.

For example, ransomware can affect:

- **Confidentiality:** Sensitive information may be exposed.
- **Integrity:** Files may be modified or corrupted.
- **Availability:** Users may lose access to their files.

This demonstrates why organizations should implement multiple security controls rather than depending on only one protection mechanism.

---

# 5. CONNECTION TO MY AWS FUNDAMENTALS PORTFOLIO

The CIA Triad can be applied to the AWS architecture and IAM policies documented in my previous projects.

| AWS Component | CIA Principle | Security Implementation |
|---|---|---|
| IAM Policies | Confidentiality | Restrict access to authorized users and services. |
| IAM Roles | Confidentiality | Give AWS services only the permissions they require. |
| Security Groups | Confidentiality / Availability | Control network access to AWS resources. |
| S3 Bucket | Confidentiality / Integrity / Availability | Restrict access, protect stored objects, and maintain backups. |
| EBS Volumes | Integrity / Availability | Protect stored data and support recovery through snapshots. |
| Application Load Balancer | Availability | Distribute incoming application traffic across healthy targets. |
| Amazon RDS Multi-AZ | Availability | Provide a standby database deployment for failover. |
| Amazon CloudWatch | Integrity / Availability | Monitor system activity and identify operational issues. |

### Connection to Previous Projects

**Week 2 — AWS Compute and Storage**

I designed an EC2-hosted Nginx web server, EBS storage, and an S3 backup destination.

The CIA Triad helps explain why the architecture needs:
- Restricted access to EC2 and S3.
- Protection against unauthorized data modification.
- Backups and recovery procedures.

**Week 3 — IAM and Security Design**

I created example IAM permission policies and an EC2 trust policy.

The CIA Triad helps explain why:
- Users should receive only authorized permissions.
- AWS services should use appropriately scoped roles.
- Access to sensitive resources must be restricted.

**Week 4 — High Availability and Monitoring**

I documented ALB, RDS Multi-AZ, Route 53, and CloudWatch designs.

These services help support availability through traffic distribution, database failover, DNS routing, and monitoring.

**Note:** These are documented architecture and policy designs, not proof of a live AWS deployment or production security assessment.

---

# 6. KEY TAKEAWAYS

1. Confidentiality protects information from unauthorized access.
2. Integrity protects information from unauthorized modification.
3. Availability ensures authorized users can access systems and information when needed.
4. Authentication and authorization help enforce confidentiality.
5. Access permissions, audit logs, encryption, backups, and monitoring help protect the CIA Triad.
6. A security incident may affect multiple CIA principles at the same time.
7. Security requires multiple controls working together.

## Why the CIA Triad Matters

The CIA Triad provides a foundation for evaluating information security.

When reviewing a system, an IT or security professional should ask:

- Is the information protected from unauthorized access?
- Is the information accurate and protected from unauthorized modification?
- Can authorized users access the system when needed?

These questions help identify security weaknesses and determine which controls should be implemented.

---

# 7. KNOWLEDGE CHECK

Answer these questions to verify your understanding.

**1.** An employee accesses confidential payroll records without authorization. Which CIA principle is affected?

**2.** An attacker modifies information in a company's database. Which CIA principle is affected?

**3.** A company website becomes unavailable because its server crashes. Which CIA principle is affected?

**4.** Why is MFA useful for confidentiality?

**5.** How can audit logs help protect integrity?

**6.** Why are backups important for availability?

**7.** Can one security incident affect all three CIA principles? Explain your answer.

**8.** How does the principle of least privilege help protect confidentiality?

**9.** What is the difference between protecting data and ensuring that data remains accessible?

**10.** If you were an IT Security Analyst, what security controls would you recommend for a company storing sensitive files in Amazon S3?

---

# 8. REFERENCES

- AWS Security Pillar: https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html
- AWS Shared Responsibility Model: https://aws.amazon.com/compliance/shared-responsibility-model/
- NIST Cybersecurity Framework: https://www.nist.gov/cyberframework
- NIST Computer Security Resource Center: https://csrc.nist.gov/

---

# 9. PROJECT COMPLETION

**Project:** CIA Triad — Security Fundamentals

**Deliverable:** `cia-triad.md`

**Screenshot Evidence:** `01-cia-triad.png`

**Skills Demonstrated:**
- Cybersecurity fundamentals.
- Security risk identification.
- Security control selection.
- Basic cloud security awareness.
- CIA Triad application.
- Technical documentation.

**Status:** Documentation and conceptual security assessment.

No live security audit, penetration test, AWS deployment, or production environment modification was performed.
