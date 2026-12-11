# DAY 2 — THREATS, VULNERABILITIES, AND RISK

## 1. Learning Objectives

By the end of this lesson, I should be able to:

- Explain the difference between a threat, vulnerability, and risk.
- Identify common cybersecurity threats.
- Recognize vulnerabilities in IT environments.
- Understand how threats exploit vulnerabilities.
- Evaluate the potential impact of security incidents.
- Recommend security controls to reduce risks.
- Apply basic risk assessment to an AWS and corporate IT environment.

---

# 2. UNDERSTANDING CYBERSECURITY THREATS

## Definition

A threat is a potential event, action, or circumstance that could cause harm to an information system, organization, or its data.

A threat may come from an external attacker, malicious software, an insider, or an unexpected environmental event.

In simple terms:

**Threat = Something that could cause harm.**

## Common Cybersecurity Threats

### A. Phishing

Phishing is a social engineering technique where attackers attempt to trick individuals into revealing sensitive information, clicking malicious links, or opening harmful attachments.

Example:

An employee receives an email pretending to come from the company's IT department.

The email asks the employee to click a link and enter their company credentials.

Potential impact:
- Credential theft.
- Unauthorized account access.
- Data exposure.
- Business email compromise.

Recommended protection:
- Security awareness training.
- Email filtering.
- MFA.
- Verification of suspicious requests.
- Reporting procedures.

### B. Malware

Malware is malicious software designed to damage systems, disrupt operations, steal information, or gain unauthorized access.

Common types include:

| Malware Type | Description |
|---|---|
| Virus | Malicious code that can attach itself to files or programs. |
| Worm | Malware that can spread between systems. |
| Trojan | Malicious software disguised as legitimate software. |
| Ransomware | Malware that can encrypt or otherwise deny access to data and demand payment. |
| Spyware | Software designed to secretly collect information. |
| Keylogger | Software or hardware that records keystrokes. |

Recommended protection:
- Endpoint protection.
- Regular software updates.
- Email security.
- Restricted administrative permissions.
- Backups.
- Security monitoring.

### C. Credential Theft

Credential theft occurs when attackers obtain usernames, passwords, tokens, or other authentication information.

Example:

An employee reuses a password that was exposed in a previous data breach.

An attacker uses that password to attempt access to the employee's company account.

Recommended protection:
- Unique passwords.
- MFA.
- Password managers.
- Conditional access policies where appropriate.
- Monitoring suspicious sign-in activity.

### D. Denial-of-Service (DoS)

A Denial-of-Service attack attempts to make a system or service unavailable to legitimate users.

A Distributed Denial-of-Service (DDoS) attack uses multiple systems or sources to generate disruptive traffic.

Example:

A company's public website receives an overwhelming volume of malicious requests, making the service unavailable to customers.

Recommended protection:
- DDoS protection services.
- Traffic filtering.
- Rate limiting.
- Monitoring.
- Redundant infrastructure.

### E. Insider Threat

An insider threat involves a person with legitimate access who intentionally or accidentally causes harm to an organization.

Examples:
- An employee shares confidential files with unauthorized individuals.
- An employee accidentally deletes important company data.
- A privileged user misuses administrative access.

Recommended protection:
- Least privilege.
- Access reviews.
- Audit logging.
- Security awareness training.
- Separation of duties.

### F. Social Engineering

Social engineering manipulates people into revealing information or performing actions that compromise security.

Examples:
- Pretending to be an executive requesting an urgent payment.
- Impersonating IT Support to obtain an employee's password.
- Convincing an employee to approve an unexpected MFA request.

Recommended protection:
- Identity verification.
- Employee awareness.
- Approved request procedures.
- Reporting suspicious activity.

---

# 3. UNDERSTANDING VULNERABILITIES

## Definition

A vulnerability is a weakness in a system, application, process, or security configuration that could be exploited by a threat.

In simple terms:

**Vulnerability = A weakness that can be exploited.**

A vulnerability does not always mean that a system has already been attacked. It means that a weakness exists and may create an opportunity for harm.

## Common IT Vulnerabilities

| Vulnerability | Description | Example |
|---|---|---|
| Weak passwords | Passwords are easy to guess or reuse. | Employee uses a common password. |
| Missing MFA | Accounts rely only on passwords. | No additional authentication factor. |
| Unpatched software | Known security weaknesses remain unfixed. | An outdated operating system. |
| Excessive permissions | Users have more access than necessary. | Standard employee has administrator rights. |
| Misconfiguration | Security settings are incorrectly configured. | Publicly accessible S3 bucket. |
| Weak network security | Unnecessary network access is permitted. | Management port exposed to the internet. |
| Missing monitoring | Suspicious activity is not adequately recorded or detected. | No useful logs for investigating account activity. |

## Important Distinction

A threat and a vulnerability are not the same.

Example:

- Threat: A cybercriminal attempting to steal company credentials.
- Vulnerability: An employee account does not have MFA and uses a weak password.
- Possible result: Unauthorized access to the employee account.

The threat is the potential source of harm. The vulnerability is the weakness that could make the attack successful.

---

# 4. UNDERSTANDING CYBERSECURITY RISK

## Definition

Risk is the potential for loss or damage when a threat exploits a vulnerability.

Risk assessment helps organizations determine which security issues deserve attention first.

In simple terms:

**Risk = The possibility and impact of something harmful happening.**

Risk is commonly evaluated by considering:
- Likelihood: How likely is the incident to occur?
- Impact: How serious would the consequences be?

## Basic Risk Assessment Formula

A simple qualitative risk scoring method is:

**Risk Score = Likelihood × Impact**

For this exercise, use a scale from 1 to 5:

| Score | Likelihood | Impact |
|---|---|---|
| 1 | Rare | Insignificant |
| 2 | Unlikely | Minor |
| 3 | Possible | Moderate |
| 4 | Likely | Major |
| 5 | Almost certain | Severe |

Example:

A risk with likelihood 4 and impact 5 receives a score of:

4 × 5 = 20

This would be considered a high-priority risk in the example scoring system.

**Note:** This is a simplified learning model. Actual organizations may use different risk methodologies and scoring thresholds.

## Example Risk Levels

| Risk Score | Suggested Risk Level |
|---|---|
| 1–4 | Low |
| 5–9 | Medium |
| 10–16 | High |
| 17–25 | Critical |

---

# 5. THREAT VS. VULNERABILITY VS. RISK

| Concept | Meaning | Example |
|---|---|---|
| Threat | Potential source of harm | Attacker attempting to steal credentials |
| Vulnerability | Weakness that could be exploited | Employee account has no MFA |
| Risk | Potential loss or damage | Unauthorized access to company resources |

### Easy Way to Remember

- **Threat:** What could cause harm?
- **Vulnerability:** What weakness could be exploited?
- **Risk:** What could happen, and how serious would it be?

---

# 6. PRACTICAL APPLICATION — FICTIONAL COMPANY RISK ASSESSMENT

## Scenario

A fictional company has the following IT environment:

- Employees use Microsoft 365.
- IT Support manages user accounts and troubleshooting.
- Windows workstations are used by employees.
- The company hosts an application on AWS EC2.
- Application backups are stored in Amazon S3.
- AWS IAM roles and policies control cloud access.

As an entry-level IT Security Analyst, I need to identify potential threats and vulnerabilities and evaluate their risks.

## Risk Assessment Matrix

| Threat | Vulnerability | Potential Risk | Recommended Control |
|---|---|---|---|
| Phishing attacker | Employee lacks phishing awareness | Stolen company credentials | Awareness training, email filtering, and MFA |
| Malware | Outdated workstation software | System compromise and data loss | Patch management and endpoint protection |
| Credential theft | Weak or reused passwords | Unauthorized account access | MFA and unique passwords |
| Insider misuse | Excessive permissions | Unauthorized data access or modification | Least privilege and access reviews |
| Data exposure | Publicly accessible S3 bucket | Confidential backup information exposed | Block Public Access and restrictive policies |
| Service disruption | No redundancy for critical application components | Application downtime | High availability and recovery planning |
| Unauthorized system changes | Missing audit logging | Security incidents may go undetected | Centralized logging and monitoring |

## Risk Prioritization

| Finding | Likelihood | Impact | Score | Example Priority |
|---|---:|---:|---:|---|
| Employee account without MFA | 4 | 5 | 20 | Critical |
| Publicly accessible backup bucket | 3 | 5 | 15 | High |
| Excessive user permissions | 4 | 4 | 16 | High |
| Outdated workstation software | 3 | 4 | 12 | High |
| Missing monitoring alerts | 3 | 3 | 9 | Medium |

These are hypothetical ratings for practice, not measured results from a real company.

## Risk Analysis

The assessment identifies several issues that could affect the organization's confidentiality, integrity, and availability.

The highest-priority examples involve:
- Account compromise due to missing MFA.
- Potential exposure of confidential backup data.
- Excessive access permissions.

These should receive attention because their potential impact on company information and operations could be significant.

The organization should prioritize remediation based on its actual environment, threat exposure, business impact, and applicable security requirements.

---

# 7. CONNECTION TO IT SERVICE DESK AND SOC

## IT Service Desk Perspective

IT Support may be the first team to receive reports of potential security incidents.

Examples:
- Employee reports suspicious emails.
- User receives unexpected MFA approval requests.
- Employee notices unusual account activity.
- Workstation behaves unexpectedly.
- User reports files becoming inaccessible.

An IT Support Analyst should:
1. Listen to the user's report.
2. Record the symptoms and relevant details.
3. Follow the organization's incident reporting process.
4. Avoid deleting evidence or making unauthorized changes.
5. Escalate suspected security incidents to the appropriate security team.

## SOC Analyst Perspective

A Security Operations Center (SOC) Analyst monitors systems and investigates suspicious activity.

Examples:
- Multiple failed login attempts.
- Unusual sign-in locations or patterns.
- Unexpected privilege escalation.
- Suspicious endpoint activity.
- Unusual outbound network traffic.

A SOC Analyst may correlate logs, investigate alerts, determine the scope of an incident, and recommend containment or escalation.

**Important distinction:** IT Support commonly handles initial user troubleshooting, while SOC teams investigate security threats and incidents according to their organization's procedures. Responsibilities can overlap depending on the company.

---

# 8. KEY TAKEAWAYS

1. A threat is a potential source of harm.
2. A vulnerability is a weakness that may be exploited.
3. Risk represents the potential consequences of a threat exploiting a vulnerability.
4. Phishing, malware, credential theft, and insider threats are common cybersecurity threats.
5. Weak passwords, missing MFA, outdated software, and excessive permissions are common vulnerabilities.
6. Risk assessments help organizations prioritize security improvements.
7. Likelihood and impact help evaluate risk.
8. IT Support should recognize and escalate suspected security incidents.
9. SOC Analysts investigate suspicious activity and security alerts.
10. Preventive, detective, and corrective controls help reduce security risks.

---

# 9. KNOWLEDGE CHECK

Answer these questions in your own words.

**1.** What is the difference between a threat and a vulnerability?

**2.** An attacker sends a fake Microsoft 365 login email to an employee. What type of threat is this?

**3.** An employee uses the same weak password across multiple websites. What vulnerability exists?

**4.** What is the potential risk if an attacker obtains the employee's company credentials?

**5.** Why is outdated software considered a vulnerability?

**6.** What is the difference between likelihood and impact?

**7.** Why should organizations prioritize critical risks?

**8.** How can excessive IAM permissions increase security risk?

**9.** An employee receives an unexpected MFA approval request. What should the employee do, and how should IT Support respond?

**10.** What is the difference between the responsibilities of an IT Service Desk Analyst and a SOC Analyst when a suspected security incident is reported?

---

# 10. REFERENCES

- NIST Cybersecurity Framework: https://www.nist.gov/cyberframework
- NIST Risk Management Framework: https://csrc.nist.gov/projects/risk-management
- CISA Secure Our World: https://www.cisa.gov/secure-our-world
- AWS Security Best Practices: https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html
- OWASP Top 10: https://owasp.org/www-project-top-ten/

---

# 11. PROJECT COMPLETION

**Project:** Threats, Vulnerabilities, and Risk Fundamentals

**GitHub File:** `threats-vulnerabilities-risk.md`

**Screenshot Evidence:** `03-threats-vulnerabilities-risk.png`

**Skills Demonstrated:**
- Cybersecurity threat identification.
- Vulnerability awareness.
- Basic risk assessment.
- Risk prioritization.
- Security control recommendations.
- IT Support security awareness.
- SOC fundamentals.

**Status:** Learning documentation and hypothetical risk assessment.

No real penetration test, vulnerability scan, security incident investigation, or production security audit was performed.
