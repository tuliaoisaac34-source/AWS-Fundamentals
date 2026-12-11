# DAY 3 — SECURITY CONTROLS

## 1. Project Overview

Security controls are safeguards, policies, procedures, and technologies used to protect an organization's systems, networks, applications, and information.

Organizations use security controls to:

- Prevent unauthorized access.
- Reduce the likelihood of cyberattacks.
- Detect suspicious activities.
- Minimize the impact of security incidents.
- Restore systems and information after an incident.

Security controls are an important part of cybersecurity because no single protection can prevent every possible threat.

### Learning Objectives

By the end of this lesson, I should be able to:

- Explain what security controls are.
- Differentiate preventive, detective, and corrective controls.
- Understand administrative, technical, and physical controls.
- Identify security controls used in IT environments.
- Recommend appropriate controls for common security risks.
- Apply security controls to AWS and IT Service Desk scenarios.

---

# 2. WHAT ARE SECURITY CONTROLS?

## Definition

A security control is a safeguard or countermeasure designed to protect an information system, organization, or asset against security threats.

Security controls can be implemented through:
- Policies and procedures.
- Security technologies.
- Physical protection.
- Monitoring and response processes.
- Employee training and awareness.

### Simple Example

A company wants to protect employee accounts from unauthorized access.

It implements:
- Multi-Factor Authentication (MFA).
- Strong password requirements.
- Account lockout policies.
- Sign-in monitoring.
- An account recovery procedure.

These are security controls designed to reduce the risk of account compromise.

---

# 3. THREE MAIN TYPES OF SECURITY CONTROLS

Security controls can be classified according to what they are intended to accomplish.

## A. PREVENTIVE CONTROLS

### Definition

Preventive controls are designed to stop security incidents or unauthorized activities before they happen.

Their purpose is to reduce the likelihood that a threat will successfully exploit a vulnerability.

### Examples

| Preventive Control | Purpose |
|---|---|
| Multi-Factor Authentication | Makes unauthorized account access more difficult. |
| Firewall | Restricts unauthorized network traffic. |
| Access Permissions | Limits access to authorized users. |
| Least Privilege | Prevents unnecessary permissions. |
| Encryption | Protects sensitive information from unauthorized disclosure. |
| Security Awareness Training | Helps employees recognize phishing and social engineering. |
| Software Patching | Fixes known software vulnerabilities. |

### IT Support Scenario

An employee receives an email requesting their company password.

The company provides phishing awareness training and uses email filtering to help prevent employees from interacting with malicious messages.

**Control type:** Preventive.

**Why?** These safeguards are intended to stop credential theft before an account is compromised.

### AWS Scenario

An EC2 instance hosts a company web application.

The administrator configures a security group to allow only the required inbound traffic.

**Control type:** Preventive.

**Why?** Restricting unnecessary network traffic helps prevent unauthorized connections.

---

## B. DETECTIVE CONTROLS

### Definition

Detective controls are designed to identify suspicious activity, security violations, or incidents that have already occurred or may be occurring.

Their purpose is to help organizations discover security problems as early as possible.

### Examples

| Detective Control | Purpose |
|---|---|
| Audit Logs | Records user and system activities. |
| Security Monitoring | Identifies unusual activity. |
| Intrusion Detection System (IDS) | Detects potentially malicious network activity. |
| Endpoint Detection and Response (EDR) | Identifies suspicious endpoint behavior. |
| CloudWatch Alarms | Alerts administrators when monitored AWS metrics meet configured conditions. |
| Login Monitoring | Identifies unusual authentication patterns. |

### IT Support Scenario

An employee reports receiving unexpected MFA approval requests.

The IT team reviews available sign-in logs and investigates whether someone is attempting to access the employee's account.

**Control type:** Detective.

**Why?** Reviewing authentication activity helps identify suspicious behavior.

### AWS Scenario

An organization uses Amazon CloudWatch to monitor EC2 CPU utilization and application logs.

An alarm notifies administrators when a configured threshold is reached.

**Control type:** Detective.

**Why?** Monitoring and alerting help the organization identify potential operational or security problems.

---

## C. CORRECTIVE CONTROLS

### Definition

Corrective controls are designed to reduce the impact of a security incident, correct an identified problem, or restore systems to a secure and operational state.

They are especially important after a security incident or system failure.

### Examples

| Corrective Control | Purpose |
|---|---|
| Backup Restoration | Recovers information after data loss. |
| Security Patching | Fixes identified software weaknesses. |
| Account Revocation | Removes compromised or unnecessary access. |
| System Recovery | Restores affected systems to operation. |
| Malware Removal | Removes malicious software from affected systems. |
| Configuration Remediation | Corrects insecure system settings. |

### IT Support Scenario

An employee's workstation is confirmed to contain malware.

The IT team follows its incident response procedure, isolates the affected device when authorized, coordinates malware removal, and restores the workstation to a secure state.

**Control type:** Corrective.

**Why?** These actions address an existing security problem and help restore the affected system.

### AWS Scenario

A company discovers that an application backup is corrupted.

The administrator follows the approved recovery procedure and restores data from a valid backup.

**Control type:** Corrective.

**Why?** The organization is recovering from a data integrity or availability problem.

---

# 4. PREVENTIVE VS. DETECTIVE VS. CORRECTIVE

| Control Type | Main Purpose | When It Helps | Example |
|---|---|---|---|
| Preventive | Stop incidents from happening. | Before an incident | MFA and firewall rules |
| Detective | Identify suspicious activity. | During or after suspicious activity | Audit logs and monitoring |
| Corrective | Fix problems and restore systems. | After an incident or failure | Backup restoration and patching |

### Easy Way to Remember

- **Preventive:** Stop it.
- **Detective:** Find it.
- **Corrective:** Fix it.

### Important Concept

These three control types should work together.

For example, an organization should not rely only on MFA.

It should also:
- Monitor suspicious sign-ins.
- Investigate compromised accounts.
- Revoke unauthorized access.
- Restore affected systems if necessary.

This creates a more complete security approach.

---

# 5. OTHER CLASSIFICATIONS OF SECURITY CONTROLS

Security controls can also be grouped according to how they are implemented.

## A. ADMINISTRATIVE CONTROLS

Administrative controls are policies, procedures, and organizational practices that guide how people manage security.

Examples:
- Password policies.
- Employee security awareness training.
- Acceptable Use Policy.
- Access approval procedures.
- Incident response procedures.
- Change management policies.

**Scenario:**

Before an employee receives access to a restricted company application, their manager must approve the access request.

This is an administrative control because it relies on an organizational approval process.

## B. TECHNICAL CONTROLS

Technical controls use technology to protect systems, networks, and information.

Examples:
- Firewalls.
- MFA.
- Antivirus and EDR.
- Encryption.
- IAM policies.
- Network access controls.
- Security monitoring tools.

**Scenario:**

An AWS IAM policy allows an EC2 role to upload backup objects only to a designated S3 bucket.

This is a technical control because the permission restriction is enforced through AWS policy configuration.

## C. PHYSICAL CONTROLS

Physical controls protect buildings, equipment, and physical infrastructure.

Examples:
- CCTV cameras.
- Door access cards.
- Biometric access systems.
- Security guards.
- Locked server rooms.
- Fire suppression systems.

**Scenario:**

Only authorized IT personnel can enter the company's server room using an access card.

This is a physical control because it protects access to physical infrastructure.

## Comparison

| Classification | What It Protects | Examples |
|---|---|---|
| Administrative | People, processes, and organizational responsibilities | Policies and approval procedures |
| Technical | Systems, applications, and digital information | Firewalls, MFA, and IAM |
| Physical | Buildings and equipment | CCTV and access cards |

**Important:** These classifications are different from preventive, detective, and corrective controls. A control can belong to both categories.

For example:
- MFA is technical and preventive.
- Audit logging is technical and detective.
- Security awareness training is administrative and preventive.
- CCTV can be physical and detective.

---

# 6. PRACTICAL APPLICATION — COMPANY SECURITY CONTROLS MATRIX

## Scenario

A fictional company operates the following IT environment:

- Microsoft 365 employee accounts.
- Windows workstations.
- IT Support accounts.
- An AWS EC2 application server.
- An Amazon S3 backup bucket.
- CloudWatch monitoring.

As an entry-level IT Security Analyst, I need to recommend controls to reduce the company's security risks.

## Security Controls Matrix

| Security Concern | Recommended Control | Control Type | Classification |
|---|---|---|---|
| Unauthorized account access | MFA | Preventive | Technical |
| Excessive user permissions | Least privilege and access reviews | Preventive | Administrative / Technical |
| Phishing attacks | Security awareness training | Preventive | Administrative |
| Unauthorized network traffic | Security groups and firewalls | Preventive | Technical |
| Suspicious login activity | Sign-in log monitoring | Detective | Technical |
| Unexpected file modifications | Audit logging | Detective | Technical |
| Malware infection | Endpoint detection and response | Detective | Technical |
| Data loss | Backup restoration procedure | Corrective | Administrative / Technical |
| Compromised account | Revoke compromised access | Corrective | Technical |
| Unauthorized server room access | Door access cards | Preventive | Physical |

## Analysis

The company needs multiple types of controls because security threats can affect different parts of its environment.

For example:

- MFA helps prevent unauthorized access.
- Sign-in monitoring helps detect suspicious authentication activity.
- Account revocation helps contain compromised access.

These controls address different stages of a security incident.

---

# 7. CONNECTION TO MY IT SERVICE DESK EXPERIENCE

IT Service Desk Analysts regularly work with security-related controls, even when their job title is not cybersecurity-focused.

Examples of practical responsibilities include:

| IT Support Activity | Security Control | Security Purpose |
|---|---|---|
| Password reset | Identity verification | Prevent unauthorized account recovery |
| MFA troubleshooting | Authentication controls | Maintain secure account access |
| Account access requests | Authorization and approval | Prevent unauthorized permissions |
| VPN troubleshooting | Secure remote access | Maintain protected connectivity |
| Software updates | Patch management | Reduce known vulnerabilities |
| Ticket documentation | Audit trail | Maintain records of IT activities |
| Escalating suspicious activity | Incident reporting | Support security investigation |

### Key Lesson

IT Support is often the first point of contact when users experience security-related issues.

An analyst should follow approved procedures, document relevant findings, protect user information, and escalate suspected incidents to the appropriate security team.

---

# 8. CONNECTION TO MY AWS FUNDAMENTALS PORTFOLIO

| AWS Service or Feature | Security Control | Purpose |
|---|---|---|
| IAM Policies | Preventive | Restrict permitted actions. |
| IAM Roles | Preventive | Provide controlled permissions to AWS services. |
| Security Groups | Preventive | Restrict network traffic. |
| S3 Block Public Access | Preventive | Reduce accidental public exposure. |
| S3 Versioning | Corrective / Recovery support | Helps recover previous object versions. |
| CloudTrail | Detective | Records AWS account activity and API events. |
| CloudWatch | Detective | Monitors metrics and logs and supports alerting. |
| AWS Backup | Recovery support | Helps protect and restore supported resources. |

### Connection to Previous Projects

**Week 2 — Compute and Storage**
- EC2 security groups restrict network access.
- S3 access restrictions protect backup data.
- EBS snapshots support recovery.

**Week 3 — IAM and Security Design**
- IAM policies restrict user and service permissions.
- Least privilege reduces excessive access.
- Trust policies control which principals can assume a role.

**Week 4 — High Availability and Monitoring**
- CloudWatch monitors system performance and configured logs.
- ALB health checks identify unhealthy application targets.
- RDS Multi-AZ supports database availability.

**Important:** These are examples of how the services and controls can be used. They do not indicate that live AWS security monitoring or recovery procedures have been configured or tested.

---

# 9. KEY TAKEAWAYS

1. Security controls are safeguards used to protect systems and information.
2. Preventive controls aim to stop incidents before they occur.
3. Detective controls identify suspicious activities and security problems.
4. Corrective controls help fix problems and restore systems.
5. Administrative controls involve policies and procedures.
6. Technical controls use security technologies.
7. Physical controls protect buildings and equipment.
8. One control can belong to multiple classifications.
9. Security controls should work together to reduce risk.
10. IT Support activities often contribute directly to an organization's security.

---

# 10. KNOWLEDGE CHECK

Answer these questions in your own words.

**1.** What is a security control?

**2.** What is the difference between preventive, detective, and corrective controls?

**3.** An organization requires MFA for employee accounts. What type of control is this?

**4.** An administrator reviews login logs to identify suspicious sign-in attempts. What type of control is this?

**5.** An IT team restores files from a backup after data loss. What type of control is this?

**6.** What is the difference between administrative, technical, and physical controls?

**7.** Why is MFA considered both a technical and preventive control?

**8.** How can access reviews reduce security risks?

**9.** Why should companies combine prevention, detection, and correction?

**10.** Give one example of a security control you have encountered in an IT Service Desk environment.

---

# 11. REFERENCES

- NIST Cybersecurity Framework: https://www.nist.gov/cyberframework
- AWS Security Pillar: https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html
- AWS CloudTrail: https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html
- AWS CloudWatch: https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html
- CISA Cybersecurity Best Practices: https://www.cisa.gov/

---

# 12. PROJECT COMPLETION

**Project:** Security Controls Fundamentals

**GitHub File:** `security-controls.md`

**Screenshot Evidence:** `04-security-controls-matrix.png`

**Skills Demonstrated:**
- Security control identification.
- Preventive, detective, and corrective control classification.
- Administrative, technical, and physical control classification.
- Security risk reduction.
- IT Support security awareness.
- AWS security control awareness.

**Status:** Learning documentation and hypothetical security assessment.

No live security audit, security configuration change, or production environment modification was performed.
