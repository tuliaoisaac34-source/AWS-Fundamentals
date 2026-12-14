# PHASE 3 — IAM + CYBERSECURITY
# WEEK 1 — SECURITY BASICS

## Project Overview

**Duration:** 5 days  
**Study time:** 1 hour per day  
**Level:** Beginner  
**Goal:** Understand the fundamental concepts of information security and apply them to realistic IT environments.

## Learning Objectives

By the end of this week, I should be able to:

- Explain the CIA Triad.
- Differentiate authentication and authorization.
- Identify common cybersecurity threats.
- Recognize vulnerabilities in IT environments.
- Understand basic risk assessment.
- Differentiate preventive, detective, and corrective security controls.
- Explain defense in depth.
- Apply the principle of least privilege.
- Connect security fundamentals to IT Support, IAM, AWS, and SOC responsibilities.

## Learning Method

Each study session follows this structure:

| Activity | Time |
|---|---:|
| Read and understand the concepts | 20 minutes |
| Study practical examples | 15 minutes |
| Complete the exercise | 15 minutes |
| Document and capture evidence | 10 minutes |
| **Total** | **60 minutes** |

---

# DAY 1 — THE CIA TRIAD

## Topics

- Confidentiality
- Integrity
- Availability

## 1. What is the CIA Triad?

The CIA Triad is a fundamental information security model consisting of three principles:

1. Confidentiality
2. Integrity
3. Availability

Organizations use these principles to protect information and maintain secure IT operations.

### A. Confidentiality

**Definition:** Confidentiality ensures that information is accessible only to authorized individuals or systems.

Simple question:

**Who is allowed to see this information?**

Examples:
- Only HR employees should access confidential employee records.
- Only authorized IT administrators should access privileged configurations.
- Private AWS S3 backup files should not be publicly accessible.

Recommended protections:
- Multi-Factor Authentication (MFA).
- Access permissions.
- Encryption.
- Role-Based Access Control (RBAC).
- Least privilege.

### B. Integrity

**Definition:** Integrity ensures that information remains accurate, complete, and protected against unauthorized modification.

Simple question:

**Can we trust that this information has not been changed without authorization?**

Examples:
- Payroll information should not be modified by unauthorized employees.
- Important server configurations should not be changed without approval.
- Backup files should be protected against unauthorized deletion or modification.

Recommended protections:
- Audit logs.
- File permissions.
- Versioning.
- Checksums and hashing.
- Change management.

### C. Availability

**Definition:** Availability ensures that authorized users can access information and systems when needed.

Simple question:

**Can authorized users access this system when they need it?**

Examples:
- Employees should be able to access company applications.
- Customers should be able to access a company's website.
- Important data should be recoverable after a server failure.

Recommended protections:
- Backups.
- Redundant infrastructure.
- Load balancing.
- Monitoring.
- Disaster recovery procedures.

## 2. CIA Triad Comparison

| Principle | Main Concern | Example |
|---|---|---|
| Confidentiality | Unauthorized access | Employee views confidential HR records without permission. |
| Integrity | Unauthorized modification | Someone changes company records without approval. |
| Availability | Service interruption | Company website becomes unavailable. |

### Remember

- Confidentiality = Protect information from unauthorized access.
- Integrity = Protect information from unauthorized changes.
- Availability = Keep systems accessible when needed.

## 3. Practical Exercise

Scenario:

A company operates:
- Employee accounts.
- Shared company folders.
- Windows workstations.
- An AWS EC2 application server.
- An S3 backup bucket.

Identify one possible security issue for each CIA principle.

| Principle | Possible Issue | Recommended Protection |
|---|---|---|
| Confidentiality | Unauthorized access to employee records | Access restrictions |
| Integrity | Unauthorized changes to company files | Permissions and audit logs |
| Availability | Web server outage | Backups and redundancy |

## 4. What I Must Understand

I should be able to explain:

1. Why should confidential employee records have restricted access?
2. Why is it important to detect unauthorized changes?
3. Why do companies need backups and redundant systems?
4. Can one security incident affect all three CIA principles?

## 5. Screenshot Evidence

**Filename:** `01-cia-triad.png`

Capture the rendered GitHub documentation showing:
- The three CIA principles.
- The comparison table.
- The practical exercise.

**Expected result:** A clear explanation of how confidentiality, integrity, and availability protect an organization.

---

# DAY 2 — AUTHENTICATION AND AUTHORIZATION

## Topics

- Authentication
- Authorization
- MFA
- SSO
- RBAC

## 1. What is Authentication?

Authentication is the process of verifying the identity of a user, device, application, or system.

Simple question:

**WHO ARE YOU?**

Examples:
- Signing in using a username and password.
- Completing MFA verification.
- Using a security key.
- Signing in through a trusted identity provider.

### Multi-Factor Authentication (MFA)

MFA requires two or more distinct authentication factors.

| Factor | Meaning | Example |
|---|---|---|
| Something you know | Information you know | Password or PIN |
| Something you have | Something you possess | Authenticator app or security key |
| Something you are | A physical characteristic | Fingerprint or facial recognition |

Example:

An employee enters a password and approves a verification request through an authenticator application.

Even if the password is stolen, the additional authentication factor provides another layer of protection.

### Single Sign-On (SSO)

SSO allows users to authenticate through a trusted identity provider and access multiple connected applications without separately signing in to each application.

Example:

An employee signs in to the company's identity provider and accesses approved Microsoft 365 applications.

SSO simplifies access management, but it does not automatically mean MFA is enabled.

## 2. What is Authorization?

Authorization determines what an authenticated user or system is permitted to access or perform.

Simple question:

**WHAT ARE YOU ALLOWED TO DO?**

Examples:
- An employee can access assigned business applications.
- IT Support can perform approved troubleshooting tasks.
- A developer can access development resources.
- An administrator can perform approved administrative actions.

### Role-Based Access Control (RBAC)

RBAC assigns permissions based on a user's organizational role.

Example:

| Role | Access |
|---|---|
| Employee | Assigned business applications |
| IT Support | Approved troubleshooting tools |
| Developer | Approved development resources |
| Administrator | Approved administrative resources |

## 3. Authentication vs. Authorization

| Authentication | Authorization |
|---|---|
| Verifies identity | Determines permissions |
| Who are you? | What can you access? |
| Password and MFA | Access permissions |
| Invalid credentials | Access denied |

### Practical IT Support Scenario

An employee signs in successfully to their company account.

However, they cannot access the Finance shared folder.

What happened?

1. Authentication succeeded because the user's identity was verified.
2. Authorization failed because the user did not have permission to access the folder.

This is an access permission issue, not necessarily a login issue.

## 4. Practical Exercise

Classify each scenario:

| Scenario | Authentication or Authorization? |
|---|---|
| Employee enters an incorrect password. | Authentication |
| User cannot complete MFA. | Authentication |
| Employee logs in but cannot open a restricted folder. | Authorization |
| Developer cannot terminate an EC2 instance because their policy does not allow it. | Authorization |
| Employee successfully signs in through SSO. | Authentication |

## 5. What I Must Understand

I should be able to explain:

1. What is the difference between authentication and authorization?
2. Why is MFA important?
3. What does SSO accomplish?
4. How does RBAC help manage access?
5. Why should IT Support verify a user's identity before resetting an account?

## 6. Screenshot Evidence

**Filename:** `02-authentication-authorization.png`

Capture the rendered GitHub documentation showing:
- Authentication and authorization definitions.
- MFA examples.
- Authentication vs. authorization comparison.
- Practical IT Support scenario.

**Expected result:** I can distinguish a login problem from an access permission problem.

---

# DAY 3 — THREATS, VULNERABILITIES, AND RISK

## Topics

- Threats
- Vulnerabilities
- Risk
- Likelihood
- Impact

## 1. What is a Threat?

A threat is a potential source of harm to an organization's systems, information, or operations.

Simple question:

**WHAT COULD CAUSE HARM?**

Examples:
- Phishing attacks.
- Malware.
- Credential theft.
- Insider misuse.
- Denial-of-Service attacks.
- Social engineering.

### Common Threats

| Threat | Explanation |
|---|---|
| Phishing | Tricks users into revealing information or clicking malicious links. |
| Malware | Malicious software designed to damage systems or steal information. |
| Credential Theft | Obtaining passwords, tokens, or other authentication information. |
| Insider Threat | An authorized individual intentionally or accidentally causes harm. |
| DoS Attack | Attempts to make a service unavailable. |
| Social Engineering | Manipulates people into performing actions that compromise security. |

## 2. What is a Vulnerability?

A vulnerability is a weakness in a system, application, process, or configuration that could be exploited by a threat.

Simple question:

**WHAT WEAKNESS COULD BE EXPLOITED?**

Examples:
- Weak passwords.
- Missing MFA.
- Outdated software.
- Excessive permissions.
- Misconfigured S3 buckets.
- Unnecessary network access.
- Missing security monitoring.

## 3. What is Risk?

Risk is the potential for loss or damage when a threat exploits a vulnerability.

Simple question:

**WHAT COULD HAPPEN, AND HOW SERIOUS WOULD IT BE?**

Example:

- Threat: An attacker attempts to steal employee credentials.
- Vulnerability: The employee uses a weak password and has no MFA.
- Risk: The attacker could gain unauthorized access to company resources.

## 4. Understanding Likelihood and Impact

Risk assessments help organizations prioritize security issues.

For this exercise, use:

**Risk Score = Likelihood × Impact**

Rate both from 1 to 5.

| Score | Likelihood | Impact |
|---|---|---|
| 1 | Rare | Insignificant |
| 2 | Unlikely | Minor |
| 3 | Possible | Moderate |
| 4 | Likely | Major |
| 5 | Almost certain | Severe |

Example:

Likelihood = 4

Impact = 5

Risk Score = 4 × 5 = 20

Suggested priority levels for this exercise:

| Score | Priority |
|---|---|
| 1–4 | Low |
| 5–9 | Medium |
| 10–16 | High |
| 17–25 | Critical |

These are simplified learning thresholds, not a universal industry standard.

## 5. Practical Exercise — Risk Assessment

Scenario:

A company uses Microsoft 365, Windows workstations, AWS EC2, and Amazon S3.

Identify possible risks.

| Threat | Vulnerability | Potential Risk | Recommended Control |
|---|---|---|---|
| Phishing | Employee lacks phishing awareness | Credential theft | Awareness training and MFA |
| Malware | Outdated workstation software | System compromise | Patch management |
| Credential theft | Weak password | Unauthorized account access | MFA and unique passwords |
| Insider misuse | Excessive permissions | Unauthorized data access | Least privilege |
| Data exposure | Public S3 bucket | Backup information exposed | Block Public Access and restrictive policies |

## 6. What I Must Understand

I should be able to explain:

1. What is the difference between a threat and a vulnerability?
2. What happens when a threat exploits a vulnerability?
3. What is risk?
4. What is the difference between likelihood and impact?
5. Why should organizations prioritize high-risk findings?

## 7. Screenshot Evidence

**Filename:** `03-threats-vulnerabilities-risk.png`

Capture the rendered GitHub documentation showing:
- Threat vs. vulnerability vs. risk.
- Risk assessment matrix.
- Likelihood and impact explanation.

**Expected result:** I can identify a threat, its related vulnerability, and the potential risk.

---

# DAY 4 — SECURITY CONTROLS AND DEFENSE IN DEPTH

## Topics

- Security controls.
- Preventive controls.
- Detective controls.
- Corrective controls.
- Defense in depth.

## 1. What Are Security Controls?

Security controls are safeguards used to protect systems, applications, networks, and information.

They help organizations prevent incidents, detect suspicious activity, and recover from security problems.

## 2. Three Main Types of Security Controls

### A. Preventive Controls

Designed to stop security incidents before they happen.

Examples:
- MFA.
- Firewalls.
- Access permissions.
- Least privilege.
- Software patching.
- Security awareness training.

Easy way to remember:

**Preventive = STOP IT.**

### B. Detective Controls

Designed to identify suspicious activity or security incidents.

Examples:
- Audit logs.
- Login monitoring.
- Intrusion Detection Systems.
- Endpoint Detection and Response.
- CloudWatch alarms.

Easy way to remember:

**Detective = FIND IT.**

### C. Corrective Controls

Designed to correct problems and help restore systems after an incident.

Examples:
- Backup restoration.
- Removing compromised access.
- Malware removal.
- Security patching.
- System recovery.

Easy way to remember:

**Corrective = FIX IT.**

## 3. Security Controls Comparison

| Type | Purpose | Example |
|---|---|---|
| Preventive | Stop incidents | MFA |
| Detective | Identify suspicious activity | Audit logs |
| Corrective | Fix problems and recover | Backup restoration |

### Practical Example

An employee's account is compromised.

The organization uses:

1. MFA to make account compromise more difficult.
2. Login monitoring to detect suspicious activity.
3. Account revocation and recovery procedures to respond to the incident.

These controls work together.

## 4. What Is Defense in Depth?

Defense in depth is a cybersecurity strategy that uses multiple layers of protection instead of relying on one security control.

Simple explanation:

**If one security layer fails, other layers may still protect the organization.**

### Seven Security Layers

| Layer | Example |
|---|---|
| Physical Security | CCTV and access cards |
| Network Security | Firewalls and security groups |
| Identity Security | MFA and IAM |
| Application Security | Secure configuration and patching |
| Data Security | Encryption and access restrictions |
| Monitoring | CloudTrail and CloudWatch |
| Incident Response and Recovery | Account revocation and backups |

### Practical Scenario

An attacker attempts to access a company's web application.

The organization uses:
- Network restrictions.
- MFA.
- IAM permissions.
- Application security.
- Data encryption.
- Monitoring.
- Incident response procedures.

Even if one layer is bypassed, other controls may reduce the chance or impact of a successful attack.

## 5. Practical Exercise — Security Controls Matrix

| Security Issue | Recommended Control | Control Type |
|---|---|---|
| Unauthorized account access | MFA | Preventive |
| Unnecessary network access | Security groups | Preventive |
| Suspicious login attempts | Login monitoring | Detective |
| Unexpected AWS API activity | CloudTrail investigation | Detective |
| Compromised account | Revoke compromised access | Corrective |
| Data loss | Restore protected backups | Corrective |

## 6. What I Must Understand

I should be able to explain:

1. What is a security control?
2. What is the difference between preventive, detective, and corrective controls?
3. What is defense in depth?
4. Why is relying on only one security control dangerous?
5. How do IAM, security groups, monitoring, and backups work together?

## 7. Screenshot Evidence

**Filename:** `04-security-controls-defense-in-depth.png`

Capture the rendered GitHub documentation showing:
- Preventive, detective, and corrective controls.
- Security controls matrix.
- Seven layers of defense in depth.

**Expected result:** I can identify the purpose of different controls and explain how multiple layers protect an organization.

---

# DAY 5 — LEAST PRIVILEGE AND WEEKLY SECURITY ASSESSMENT

## Topics

- Principle of least privilege.
- Access permissions.
- Role-based access.
- Access reviews.
- Weekly review.

## 1. What Is Least Privilege?

The principle of least privilege means giving users, applications, and systems only the permissions necessary to perform their assigned responsibilities.

Simple question:

**DOES THIS USER REALLY NEED THIS PERMISSION?**

Example:

An IT Support employee needs permission to reset passwords and troubleshoot approved user issues.

That does not mean the employee should automatically receive full administrator access to every company system.

The goal is to minimize unnecessary permissions and reduce the potential impact of compromised accounts.

## 2. Practical Role Comparison

A fictional company has four roles.

| Role | Required Access | Access That Should Be Restricted |
|---|---|---|
| Employee | Assigned business applications | Administrative permissions |
| IT Support | Approved troubleshooting tools | Unrestricted production access |
| Developer | Approved development resources | Unnecessary destructive actions |
| Administrator | Approved privileged operations | Unmonitored or unnecessary access |

## 3. Why Least Privilege Matters

Imagine a developer has permission to:
- View EC2 instances.
- Terminate EC2 instances.
- Delete S3 backups.
- Modify IAM policies.

Does the developer need all these permissions to perform normal development work?

Not necessarily.

If the developer's account is compromised, excessive permissions could allow an attacker to perform damaging actions.

A more secure approach is to provide only the permissions required for the developer's job.

## 4. Connection to AWS IAM

AWS IAM helps control which actions identities can perform.

Example:

A developer policy might allow:

`ec2:DescribeInstances`

This allows viewing EC2 instance information.

It does not automatically allow:

`ec2:TerminateInstances`

A policy must explicitly grant the required action, subject to all applicable AWS authorization rules.

### Connection to My Previous AWS IAM Project

In Week 3 of my AWS Fundamentals portfolio, I documented:

- Developer read-only policy.
- Support read-only policy.
- EC2 backup role.
- EC2 trust policy.

These examples demonstrate how permissions can be restricted according to responsibilities.

No live AWS IAM configuration is required for this exercise.

## 5. Practical Exercise — Access Review

Review this fictional access matrix.

| Role | Permission | Needed? | Recommendation |
|---|---|---|---|
| Employee | Read assigned business files | Yes | Keep |
| Employee | Manage IAM users | No | Remove |
| IT Support | Approved password reset actions | Yes | Keep |
| IT Support | Delete production databases | No | Remove |
| Developer | View EC2 information | Yes | Keep |
| Developer | Delete company backups | No | Remove |
| EC2 backup role | Upload objects to designated backup bucket | Yes | Keep |
| EC2 backup role | Delete all S3 objects | No | Remove |

### Exercise Questions

1. Which permissions are unnecessary?
2. What could happen if a developer has unrestricted administrative access?
3. Why should access be reviewed regularly?
4. Why should an EC2 role not have unrestricted access to every S3 bucket?

## 6. WEEKLY SECURITY ASSESSMENT

### Scenario

A fictional company operates:

- Employee accounts.
- Microsoft 365.
- Windows workstations.
- IT Support accounts.
- An AWS EC2 application server.
- An Amazon S3 backup bucket.

Identify the security concerns and recommend protections.

| Finding | Security Principle | Recommended Protection |
|---|---|---|
| Employee account without MFA | Confidentiality | Enforce MFA |
| Unauthorized file modification | Integrity | Permissions and audit logs |
| Web server outage | Availability | Monitoring and redundancy |
| Phishing email | Threat | Email filtering and awareness |
| Outdated workstation software | Vulnerability | Patch management |
| Excessive developer permissions | Risk | Least privilege |
| Missing login monitoring | Security control gap | Centralized logging and alerts |

These are hypothetical findings for learning purposes, not results of a real security audit.

## 7. What I Must Understand

I should be able to explain:

1. What is least privilege?
2. Why should users receive only the permissions they need?
3. How can excessive permissions increase security risk?
4. Why should organizations review access regularly?
5. How does AWS IAM support least privilege?
6. How does least privilege support confidentiality?

## 8. Screenshot Evidence

**Filename:** `05-least-privilege-access-review.png`

Capture the rendered GitHub documentation showing:
- Least privilege definition.
- Role comparison table.
- Access review matrix.
- Weekly security assessment.

**Expected result:** I can identify unnecessary permissions and recommend more secure access.

---

# WEEK 1 — FINAL REVIEW

## Completed Topics

- [ ] CIA Triad
- [ ] Confidentiality
- [ ] Integrity
- [ ] Availability
- [ ] Authentication
- [ ] Authorization
- [ ] Threats
- [ ] Vulnerabilities
- [ ] Risk
- [ ] Security controls
- [ ] Preventive controls
- [ ] Detective controls
- [ ] Corrective controls
- [ ] Defense in depth
- [ ] Least privilege

## Final Knowledge Check

Answer these questions without looking at the definitions.

**1.** What are the three principles of the CIA Triad?

**2.** What is the difference between authentication and authorization?

**3.** What is a cybersecurity threat?

**4.** What is a vulnerability?

**5.** How does a vulnerability create risk?

**6.** What is the difference between preventive, detective, and corrective controls?

**7.** What is defense in depth?

**8.** What is least privilege?

**9.** How can excessive permissions increase the impact of an account compromise?

**10.** How do these security concepts apply to an AWS environment?

---

# WEEK 1 — PORTFOLIO DELIVERABLES

## GitHub Folder Structure

```text
12-security-fundamentals/
│
├── README.md
│
└── screenshots/
    ├── 01-cia-triad.png
    ├── 02-authentication-authorization.png
    ├── 03-threats-vulnerabilities-risk.png
    ├── 04-security-controls-defense-in-depth.png
    └── 05-least-privilege-access-review.png
```

## Skills Demonstrated

- Cybersecurity fundamentals.
- Identity and access management awareness.
- Threat and vulnerability identification.
- Basic risk assessment.
- Security control classification.
- Defense in depth.
- Least privilege.
- Technical documentation.

## Project Limitations

This project is a beginner-level security fundamentals exercise.

It demonstrates conceptual understanding, security recommendations, and hypothetical assessments.

It does not claim that I performed:
- A live penetration test.
- A vulnerability scan.
- A production security audit.
- A real incident investigation.
- A live AWS security deployment.

## Final Outcome

I have documented the fundamental security concepts needed to progress into:

1. IAM Fundamentals.
2. AWS Security Services.
3. SOC Fundamentals.
4. Practical AWS IAM and Security Labs.
