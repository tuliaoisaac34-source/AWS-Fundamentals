# DAY 3 — DEFENSE IN DEPTH

## 1. Project Overview

Defense in depth is a cybersecurity strategy that uses multiple layers of security controls to protect an organization's systems, applications, networks, and information.

Instead of relying on a single security solution, organizations implement several protective layers.

The objective is to make it more difficult for attackers to compromise systems and to reduce the impact if one security control fails.

### Learning Objectives

By the end of this lesson, I should be able to:

- Explain the concept of defense in depth.
- Identify different layers of security.
- Understand how security controls work together.
- Recognize why a single security control is insufficient.
- Apply defense in depth to an IT and AWS environment.
- Explain the relationship between defense in depth and the CIA Triad.

---

# 2. WHAT IS DEFENSE IN DEPTH?

## Definition

Defense in depth is a security approach that uses multiple independent or complementary layers of protection to reduce the likelihood and impact of security incidents.

In simple terms:

**Defense in depth = Multiple layers of security working together.**

If an attacker bypasses one security control, other controls may still prevent unauthorized access, detect suspicious activity, or reduce the damage.

### Simple Example

Imagine a company protects its employee accounts using only passwords.

If an attacker steals an employee's password, they may be able to access the account.

Now imagine the company also uses:

1. Multi-Factor Authentication.
2. Conditional access policies.
3. Role-based access permissions.
4. Sign-in monitoring.
5. Incident response procedures.

Even if one layer fails, other controls can help protect the account and limit the consequences.

This is the basic idea behind defense in depth.

---

# 3. THE DIFFERENT LAYERS OF DEFENSE IN DEPTH

Organizations can implement security controls at different layers of their IT environment.

## LAYER 1 — PHYSICAL SECURITY

### Definition

Physical security protects the physical infrastructure, equipment, and facilities that support an organization's IT environment.

Examples:
- CCTV cameras.
- Security guards.
- Door access cards.
- Biometric access systems.
- Locked server rooms.
- Environmental controls.

### Scenario

An organization stores its servers in a restricted server room.

Only authorized personnel can enter using an access card.

**Purpose:** Prevent unauthorized physical access to critical IT infrastructure.

---

## LAYER 2 — NETWORK SECURITY

### Definition

Network security protects communication between systems and controls which network connections are permitted.

Examples:
- Firewalls.
- Network segmentation.
- Security groups.
- VPN.
- Intrusion detection systems.
- Network access controls.

### Scenario

A company hosts an application on an AWS EC2 instance.

The administrator configures the security group to allow only required inbound traffic.

The database is placed in a private subnet and is not directly accessible from the public internet.

**Purpose:** Reduce unauthorized network access and limit the exposure of internal resources.

---

## LAYER 3 — IDENTITY AND ACCESS SECURITY

### Definition

Identity and access security ensures that only authorized users and systems can access company resources.

Examples:
- Multi-Factor Authentication.
- IAM policies.
- Role-Based Access Control.
- Least privilege.
- Access reviews.
- Single Sign-On.

### Scenario

An employee signs in to a company application using their credentials and MFA.

After authentication, the application checks whether the employee has permission to access the requested information.

**Purpose:** Verify identities and restrict access based on approved permissions.

---

## LAYER 4 — APPLICATION SECURITY

### Definition

Application security protects software and applications against vulnerabilities, unauthorized access, and malicious activities.

Examples:
- Secure coding practices.
- Input validation.
- Software updates.
- Application authentication.
- Secure configuration.
- Web Application Firewall (WAF).

### Scenario

A company operates a public web application.

The development team applies security updates and validates user input to reduce application vulnerabilities.

**Purpose:** Protect applications from attacks that target software weaknesses.

---

## LAYER 5 — DATA SECURITY

### Definition

Data security protects information against unauthorized access, modification, disclosure, and loss.

Examples:
- Data encryption.
- Access permissions.
- Backup protection.
- Data classification.
- S3 Block Public Access.
- Data retention policies.

### Scenario

A company stores application backups in an Amazon S3 bucket.

The bucket is private, access is restricted through appropriate policies, and stored data is encrypted.

**Purpose:** Protect sensitive information and support recovery when data is lost.

---

## LAYER 6 — MONITORING AND DETECTION

### Definition

Monitoring and detection help organizations identify suspicious activities, unusual behavior, and potential security incidents.

Examples:
- Audit logs.
- CloudTrail.
- CloudWatch.
- Security Information and Event Management (SIEM).
- Endpoint Detection and Response (EDR).
- Security alerts.

### Scenario

An organization monitors AWS account activity and application logs.

An unusual sign-in or unexpected API activity is investigated by the appropriate security team.

**Purpose:** Identify suspicious activities and support timely investigation.

---

## LAYER 7 — INCIDENT RESPONSE AND RECOVERY

### Definition

Incident response and recovery involve the processes used to investigate security incidents, contain their impact, restore affected systems, and reduce the chance of recurrence.

Examples:
- Incident response plans.
- Account revocation.
- Device isolation.
- Backup restoration.
- System recovery.
- Security remediation.

### Scenario

An employee's account is confirmed to be compromised.

The security team follows its incident response process, revokes compromised sessions or credentials where appropriate, investigates the activity, and restores secure access.

**Purpose:** Reduce the impact of an incident and restore normal operations.

---

# 4. DEFENSE IN DEPTH SUMMARY

| Security Layer | Main Purpose | Example Controls |
|---|---|---|
| Physical Security | Protect physical infrastructure | CCTV, access cards |
| Network Security | Restrict network access | Firewalls, security groups |
| Identity and Access | Verify identity and control permissions | MFA, IAM, RBAC |
| Application Security | Protect software and applications | Patching, input validation |
| Data Security | Protect stored and transmitted information | Encryption, access restrictions |
| Monitoring and Detection | Identify suspicious activities | CloudTrail, CloudWatch, SIEM |
| Incident Response and Recovery | Contain incidents and restore systems | Account revocation, backups |

---

# 5. PRACTICAL APPLICATION — COMPANY SECURITY ARCHITECTURE

## Scenario

A fictional company operates a web application hosted in AWS.

The environment includes:

- Employees accessing the application.
- An internet-facing Application Load Balancer.
- EC2 instances hosting the application.
- An Amazon RDS database.
- An S3 bucket used for backups.
- IAM roles and policies.
- CloudWatch monitoring.

As an entry-level IT Security Analyst, I need to identify how defense in depth can protect this environment.

## Security Layers and Recommended Controls

| Layer | Potential Security Issue | Recommended Protection |
|---|---|---|
| Physical | Unauthorized access to company equipment | Restricted facility access |
| Network | Unnecessary inbound traffic | Security groups and network segmentation |
| Identity | Stolen employee credentials | MFA and access policies |
| Application | Vulnerable application components | Patching and secure coding |
| Data | Unauthorized access to backups | Encryption and restrictive S3 policies |
| Monitoring | Suspicious activity goes unnoticed | CloudTrail and CloudWatch monitoring |
| Recovery | Data loss or compromised systems | Backups and incident response procedures |

## Analysis

Each security layer addresses a different part of the company's IT environment.

For example:

- Network security restricts connections.
- IAM controls who can perform actions.
- Application security reduces software vulnerabilities.
- Data security protects stored information.
- Monitoring helps identify suspicious behavior.
- Recovery procedures help restore operations.

If an attacker bypasses a network control, identity and application controls may still prevent unauthorized access.

This is why organizations should not depend on a single firewall, password, or antivirus solution.

---

# 6. DEFENSE IN DEPTH AND THE CIA TRIAD

Defense in depth supports the three principles of information security.

| CIA Principle | How Defense in Depth Helps | Example |
|---|---|---|
| Confidentiality | Multiple layers restrict unauthorized access to information. | MFA, IAM policies, and encryption |
| Integrity | Multiple controls help prevent and identify unauthorized changes. | Permissions, audit logs, and versioning |
| Availability | Multiple controls help maintain and restore services. | Load balancing, backups, and monitoring |

### Example

An attacker attempts to gain unauthorized access to a company's application.

The organization has:
- MFA to protect user authentication.
- IAM policies to restrict permissions.
- Application security controls.
- Monitoring to identify unusual behavior.

These controls help protect confidentiality.

The organization also maintains logs and versioned backups to help identify and recover from unauthorized modifications, supporting integrity.

Finally, it uses redundant infrastructure and recovery procedures to help maintain service availability.

Defense in depth helps support all three CIA principles.

---

# 7. CONNECTION TO MY AWS FUNDAMENTALS PORTFOLIO

My previous AWS projects demonstrate several layers of defense in depth.

## Week 1 — Network Design

Security layers:
- Public and private subnet separation.
- Internet Gateway design.
- Route table configuration.
- Security group rules.

Security purpose:

Restrict network exposure and separate application components.

## Week 2 — Compute and Storage

Security layers:
- EC2 security group design.
- Private S3 bucket design.
- EBS encryption considerations.
- Backup planning.

Security purpose:

Protect compute resources and stored information.

## Week 3 — IAM and Security Design

Security layers:
- Developer read-only permissions.
- Support read-only permissions.
- EC2 backup role.
- Least privilege.
- EC2 trust policy.

Security purpose:

Control who and what can access AWS resources and perform actions.

## Week 4 — High Availability and Monitoring

Security and operational layers:
- Application Load Balancer.
- RDS Multi-AZ.
- Route 53.
- CloudWatch.
- Disaster recovery planning.

Security purpose:

Improve service availability, monitor system health, and support recovery.

### Important Observation

These AWS services and configurations do not all perform the same security function.

For example:
- IAM controls permissions.
- Security groups control network traffic.
- CloudTrail records AWS account activity.
- CloudWatch monitors metrics and logs.
- RDS Multi-AZ supports database availability.

Understanding the purpose of each component helps build a more complete security architecture.

---

# 8. KEY TAKEAWAYS

1. Defense in depth uses multiple layers of security.
2. A single security control cannot protect against every threat.
3. Physical security protects equipment and facilities.
4. Network security restricts communication and network access.
5. Identity security verifies users and controls permissions.
6. Application security protects software from vulnerabilities.
7. Data security protects sensitive information.
8. Monitoring helps identify suspicious activities.
9. Incident response and recovery help reduce the impact of security incidents.
10. Defense in depth supports confidentiality, integrity, and availability.

---

# 9. KNOWLEDGE CHECK

Answer these questions in your own words.

**1.** What is defense in depth?

**2.** Why should organizations use multiple layers of security?

**3.** What is the purpose of physical security?

**4.** How do security groups contribute to network security in AWS?

**5.** How do IAM policies contribute to identity and access security?

**6.** What is the difference between network security and application security?

**7.** Why is encryption important for data security?

**8.** How can CloudTrail and CloudWatch support monitoring?

**9.** If an attacker bypasses one security control, how can other layers reduce the impact?

**10.** Give an example of how defense in depth protects confidentiality, integrity, and availability.

---

# 10. REFERENCES

- AWS Security Pillar: https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html
- AWS Shared Responsibility Model: https://aws.amazon.com/compliance/shared-responsibility-model/
- AWS IAM Documentation: https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html
- AWS CloudTrail: https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html
- NIST Cybersecurity Framework: https://www.nist.gov/cyberframework

---

# 11. PROJECT COMPLETION

**Project:** Defense in Depth — Layered Security Architecture

**GitHub File:** `defense-in-depth.md`

**Diagram Evidence:** `defense-in-depth-architecture.png`

**Screenshot Evidence:** `05-defense-in-depth.png`

**Skills Demonstrated:**
- Layered security concepts.
- Security architecture fundamentals.
- Network security awareness.
- Identity and access security.
- Cloud security fundamentals.
- Security monitoring awareness.
- Incident response and recovery concepts.

**Status:** Conceptual security architecture and learning documentation.

No live security deployment, penetration test, or production security assessment was performed.
