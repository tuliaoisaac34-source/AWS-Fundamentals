# 🛡️ Threats, Vulnerabilities, and Risk

## 📌 Topics
- Threats
- Vulnerabilities
- Risk
- Likelihood
- Impact

---

## 1. What is a Threat?
A **threat** is a potential source of harm to an organization's systems, information, or operations.

> **Simple question:** WHAT COULD CAUSE HARM?

**Examples:**
- Phishing attacks
- Malware
- Credential theft
- Insider misuse
- Denial-of-Service (DoS) attacks
- Social engineering

### Common Threats
| Threat | Explanation |
| :--- | :--- |
| **Phishing** | Tricks users into revealing information or clicking malicious links. |
| **Malware** | Malicious software designed to damage systems or steal information. |
| **Credential Theft** | Obtaining passwords, tokens, or other authentication information. |
| **Insider Threat** | An authorized individual intentionally or accidentally causes harm. |
| **DoS Attack** | Attempts to make a service unavailable. |
| **Social Engineering** | Manipulates people into performing actions that compromise security. |

---

## 2. What is a Vulnerability?
A **vulnerability** is a weakness in a system, application, process, or configuration that could be exploited by a threat.

> **Simple question:** WHAT WEAKNESS COULD BE EXPLOITED?

**Examples:**
- Weak passwords
- Missing MFA
- Outdated software
- Excessive permissions
- Misconfigured S3 buckets
- Unnecessary network access
- Missing security monitoring

---

## 3. What is Risk?
**Risk** is the potential for loss or damage when a threat exploits a vulnerability.

> **Simple question:** WHAT COULD HAPPEN, AND HOW SERIOUS WOULD IT BE?

**Example:**
- **Threat:** An attacker attempts to steal employee credentials.
- **Vulnerability:** The employee uses a weak password and has no MFA.
- **Risk:** The attacker could gain unauthorized access to company resources.

---

## 4. Understanding Likelihood and Impact
Risk assessments help organizations prioritize security issues.

$$\text{Risk Score} = \text{Likelihood} \times \text{Impact}$$

Rate both from **1 to 5**:

| Score | Likelihood | Impact |
| :---: | :--- | :--- |
| **1** | Rare | Insignificant |
| **2** | Unlikely | Minor |
| **3** | Possible | Moderate |
| **4** | Likely | Major |
| **5** | Almost certain | Severe |

**Example:**
- **Likelihood:** `4`
- **Impact:** `5`
- **Risk Score:** `4 × 5 = 20`

### Suggested Priority Levels
| Score | Priority |
| :---: | :--- |
| **1–4** | 🟢 Low |
| **5–9** | 🟡 Medium |
| **10–16** | 🟠 High |
| **17–25** | 🔴 Critical |

*(Note: These are simplified learning thresholds for this exercise, not a universal industry standard.)*

---

## 5. Practical Exercise — Risk Assessment
**Scenario:** A company uses Microsoft 365, Windows workstations, AWS EC2, and Amazon S3.

| Threat | Vulnerability | Potential Risk | Recommended Control |
| :--- | :--- | :--- | :--- |
| **Phishing** | Employee lacks phishing awareness | Credential theft | Awareness training and MFA |
| **Malware** | Outdated workstation software | System compromise | Patch management |
| **Credential theft** | Weak password | Unauthorized account access | MFA and unique passwords |
| **Insider misuse** | Excessive permissions | Unauthorized data access | Least privilege |
| **Data exposure** | Public S3 bucket | Backup information exposed | Block Public Access and restrictive policies |

---

## 6. What I Must Understand
I should be able to explain:
1. **What is the difference between a threat and a vulnerability?** A threat is a potential source of harm, whereas a vulnerability is a weakness in a system or process that a threat can exploit.
2. **What happens when a threat exploits a vulnerability?** A security incident occurs, turning potential risk into actual damage, disruption, or data loss.
3. **What is risk?** The potential for loss or damage resulting from a threat exploiting a vulnerability.
4. **What is the difference between likelihood and impact?** Likelihood measures how probable an event is to occur; impact measures the severity of the consequences if it does occur.
5. **Why should organizations prioritize high-risk findings?** Organizations have finite time, budget, and personnel, so addressing high-risk items first reduces the greatest potential damage to critical assets.

---

## 7. Screenshot Evidence
- **Filename:** `screenshots/03-threats-vulnerabilities-risk.png`
- **Captured:** Rendered GitHub documentation showing Threat vs. Vulnerability vs. Risk, the Risk Assessment Matrix, and Likelihood/Impact scoring.
- **Expected Result:** Verified ability to identify a threat, its related vulnerability, and the potential risk.
