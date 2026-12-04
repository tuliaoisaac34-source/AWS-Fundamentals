# AWS IAM Security Controls

## 1. Least Privilege
Grant only the permissions needed for assigned responsibilities.

## 2. Multi-Factor Authentication
Require an additional authentication factor for human users,
especially privileged administrators.

## 3. IAM Roles
Use roles and temporary credentials for AWS services
instead of embedding long-term access keys.

## 4. Permission Boundaries
Define the maximum permissions an IAM identity-based
policy can grant. A boundary does not grant permissions.

## 5. Service Control Policies
SCPs are AWS Organizations guardrails. They restrict
maximum permissions and do not grant permissions.

## 6. IAM Access Analyzer
Helps identify unintended access and review resource policies.

## 7. Credential Security
Never commit access keys, passwords, or secrets
to a public GitHub repository.
