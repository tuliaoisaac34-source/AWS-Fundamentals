# DAY 2 — AUTHENTICATION AND AUTHORIZATION

## 1. Learning Objectives

By the end of this lesson, I should be able to:

- Explain authentication and authorization.
- Differentiate AuthN and AuthZ.
- Understand how credentials and MFA protect user accounts.
- Explain how permissions control access to company resources.
- Identify common authentication and authorization failures.
- Apply these concepts to IT Support, IAM, and AWS environments.

---

# 2. AUTHENTICATION (AuthN)

## Definition

Authentication is the process of verifying the identity of a user, device, application, or system before allowing access.

In simple terms:

**Authentication answers: WHO ARE YOU?**

Before a user can access a company application, the system needs to verify that the user is who they claim to be.

## Common Authentication Methods

### A. Username and Password

A user provides a username and password to prove their identity.

Example:

An employee enters their company email address and password to sign in to Microsoft 365.

Security consideration:

Passwords should be strong, unique, and protected. Reused or compromised passwords can expose accounts to unauthorized access.

### B. Multi-Factor Authentication (MFA)

MFA requires users to provide two or more distinct authentication factors.

The common authentication factors are:

| Factor | Description | Example |
|---|---|---|
| Something you know | Information the user knows | Password or PIN |
| Something you have | Something the user possesses | Authenticator app or security key |
| Something you are | A physical characteristic | Fingerprint or facial recognition |

Example:

An employee signs in using a password and then approves a verification request through an authenticator application.

Even if someone obtains the employee's password, the additional authentication factor provides another layer of protection.

**Important:** Two passwords are not two different authentication factors. MFA requires distinct factor categories.

### C. Single Sign-On (SSO)

SSO allows users to authenticate once through a trusted identity provider and access multiple connected applications without separately signing in to each one.

Example:

An employee signs in to their company identity provider and then accesses approved Microsoft 365 and other business applications.

Benefits:
- Simplifies user access.
- Reduces repeated login prompts.
- Centralizes authentication.
- Supports centralized access policies.

SSO does not automatically mean MFA is enabled. MFA must be configured through the identity provider or relevant authentication policies.

### D. Biometric Authentication

Biometric authentication uses physical or behavioral characteristics to verify identity.

Examples:
- Fingerprint recognition.
- Facial recognition.
- Iris recognition.

Biometrics are commonly used on smartphones and laptops.

---

# 3. AUTHORIZATION (AuthZ)

## Definition

Authorization determines what an authenticated user, application, or system is allowed to access or perform.

In simple terms:

**Authorization answers: WHAT ARE YOU ALLOWED TO DO?**

After a user successfully authenticates, the system evaluates their permissions before allowing them to access a resource or perform an action.

## Examples of Authorization

| User | Resource | Authorized Action |
|---|---|---|
| Employee | Company email | Read and send emails |
| HR Staff | Employee records | Access authorized HR records |
| IT Support | Approved support tools | Perform assigned troubleshooting tasks |
| Developer | Development environment | View and modify approved development resources |
| AWS Administrator | AWS infrastructure | Perform approved administrative actions |

Authentication does not automatically grant access to everything.

A user may successfully sign in but still receive an access-denied message because they do not have the required permissions.

## Common Authorization Models

### A. Role-Based Access Control (RBAC)

RBAC assigns permissions based on a user's organizational role.

Example:

- HR employees receive access to HR applications.
- IT Support receives access to approved troubleshooting tools.
- Developers receive access to development resources.

The goal is to make access management consistent with job responsibilities.

### B. Attribute-Based Access Control (ABAC)

ABAC makes access decisions using attributes associated with the user, resource, action, or environment.

Example:

A user may access a company application only when:
- Their department is Finance.
- Their account is active.
- They are using an approved device.

### C. Least Privilege

Least privilege means giving users and systems only the permissions required to perform their responsibilities.

Example:

An IT Support employee may need permission to reset passwords but does not automatically need permission to modify production server configurations.

This reduces unnecessary access and limits the potential impact of compromised accounts.

---

# 4. AUTHENTICATION VS. AUTHORIZATION

| Category | Authentication (AuthN) | Authorization (AuthZ) |
|---|---|---|
| Main purpose | Verify identity | Determine permissions |
| Main question | Who are you? | What can you access? |
| When it happens | During identity verification | When access or an action is requested |
| Example | Entering a password and completing MFA | Opening an approved company folder |
| Common failure | Invalid credentials | Access denied |
| Security focus | Identity verification | Access control |

### Practical Scenario

An employee signs in to Microsoft 365 using their company credentials and completes MFA.

The login succeeds.

However, when the employee attempts to access a restricted HR folder, the system denies access because the employee does not have the required permissions.

What happened?

1. Authentication succeeded because the employee's identity was verified.
2. Authorization failed because the employee did not have permission to access the HR folder.

This is a normal security behavior, not necessarily a system malfunction.

---

# 5. IT SERVICE DESK APPLICATION

As an IT Service Desk Analyst, I may receive tickets involving authentication and authorization.

### Scenario 1 — Authentication Failure

**User issue:** "I cannot log in to my company account."

Possible causes:
- Incorrect password.
- Expired password.
- Locked account.
- MFA verification failure.
- Authentication service interruption.
- Network or connectivity issue.

Recommended troubleshooting:
1. Verify the user's identity using the organization's approved process.
2. Confirm the exact error message.
3. Check account status and sign-in information using authorized tools.
4. Investigate password or MFA issues.
5. Follow the approved password reset or account recovery process.
6. Escalate suspected account compromise or unresolved identity-provider issues.

### Scenario 2 — Authorization Failure

**User issue:** "I can log in, but I cannot access a shared folder."

Possible causes:
- Missing group membership.
- Incorrect folder permissions.
- User has the wrong role.
- Access request has not been approved.
- Resource-level permissions are configured incorrectly.

Recommended troubleshooting:
1. Verify the user's identity.
2. Confirm which resource the user is trying to access.
3. Check the error message.
4. Review the user's approved role or group membership.
5. Confirm whether access has been approved by the resource owner.
6. Follow the organization's access provisioning process.
7. Escalate if the permissions are controlled by another team.

**Security reminder:** Never bypass access controls simply to resolve a ticket quickly.

---

# 6. AWS APPLICATION

Authentication and authorization are also essential in AWS.

### AWS Authentication

AWS verifies the identity of a principal, such as:
- An IAM user.
- A federated workforce identity.
- An assumed IAM role.
- An AWS service.

Examples:
- Signing in through the AWS Management Console.
- Using an approved federated identity provider.
- Using temporary credentials associated with an assumed role.

### AWS Authorization

AWS evaluates policies to determine whether a principal can perform a requested action on a resource.

Example:

An IAM policy may allow a developer to view EC2 instance information but not terminate instances.

Example permission:

`ec2:DescribeInstances`

An action that is not allowed by the intended policy:

`ec2:TerminateInstances`

The actual authorization decision can also depend on other applicable policies and AWS policy evaluation rules.

### AWS Example

| Component | Purpose |
|---|---|
| IAM Identity | Represents a user or workload identity |
| IAM Policy | Defines allowed or denied actions |
| IAM Role | Provides permissions that an authorized principal can assume |
| MFA | Adds authentication protection |
| IAM Identity Center | Supports centralized workforce access management |

### Connection to My Previous IAM Project

In Week 3, I created example IAM policies for:
- Developer read-only access.
- Support read-only access.
- EC2 S3 backup permissions.
- EC2 trust relationships.

These policies demonstrate authorization: they define which actions a principal is permitted to perform.

**Important:** IAM permission policies do not independently authenticate a person. Authentication establishes identity; authorization evaluates permissions.

---

# 7. KEY TAKEAWAYS

1. Authentication verifies identity.
2. Authorization determines what an authenticated identity can access.
3. MFA adds protection by requiring multiple distinct authentication factors.
4. SSO centralizes authentication across connected applications.
5. RBAC assigns permissions based on organizational roles.
6. ABAC uses attributes to make access decisions.
7. Least privilege limits unnecessary permissions.
8. A successful login does not mean the user has access to every resource.
9. IT Support must verify identity and follow approved access procedures.
10. AWS IAM policies help define authorization.

---

# 8. KNOWLEDGE CHECK

Answer these questions in your own words.

**1.** What is the difference between authentication and authorization?

**2.** An employee enters an incorrect password and cannot sign in. Which security process failed?

**3.** An employee successfully signs in but cannot access the Finance folder. Is this an authentication or authorization issue?

**4.** Why is MFA stronger than relying on a password alone?

**5.** What is the purpose of Single Sign-On?

**6.** How does RBAC help organizations manage access?

**7.** What is the difference between RBAC and ABAC?

**8.** Why should an IT Support Analyst verify a user's identity before performing a password reset?

**9.** An AWS developer can view EC2 instances but cannot terminate them. What security concept does this demonstrate?

**10.** Why should an organization avoid giving every employee administrator privileges?

---

# 9. REFERENCES

- AWS IAM — What is IAM? https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html
- AWS IAM Policy Evaluation Logic: https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html
- Microsoft Entra ID Documentation: https://learn.microsoft.com/en-us/entra/identity/
- NIST Digital Identity Guidelines: https://pages.nist.gov/800-63-4/

---

# 10. PROJECT COMPLETION

**Project:** Authentication and Authorization Fundamentals

**GitHub File:** `authentication-authorization.md`

**Screenshot Evidence:** `02-authentication-authorization.png`

**Skills Demonstrated:**
- Identity and access management fundamentals.
- Authentication troubleshooting.
- Authorization concepts.
- MFA and SSO awareness.
- RBAC and ABAC understanding.
- AWS IAM fundamentals.
- IT Service Desk security practices.

**Status:** Learning documentation and conceptual IT security scenarios.

No live identity provider, IAM account, or production access configuration was modified.
