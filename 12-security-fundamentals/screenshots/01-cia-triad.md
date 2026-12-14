# The CIA Triad in Information Security

The **CIA Triad**—**Confidentiality**, **Integrity**, and **Availability**—is the foundational model used to guide security policies and protect organizational systems and data.

---

## 1. The Three CIA Principles

### Confidentiality
Ensures that sensitive information is accessible only to authorized individuals, systems, or processes.
- **How it protects an organization:** Prevents data breaches, unauthorized disclosure of customer records, intellectual property theft, and compliance violations.
- **Common controls:** Encryption at rest and in transit (TLS/HTTPS), Identity and Access Management (IAM), Multi-Factor Authentication (MFA), and role-based access control (RBAC).

### Integrity
Ensures that data remains accurate, complete, and unaltered unless modified by an authorized entity.
- **How it protects an organization:** Prevents silent data corruption, unauthorized tampering with financial records or configurations, and supply-chain injection attacks.
- **Common controls:** Cryptographic hashing (SHA-256), digital signatures, file integrity monitoring (FIM), version control, and strict write permissions.

### Availability
Ensures that authorized users can reliably access systems, applications, and data whenever needed.
- **How it protects an organization:** Minimizes costly downtime, maintains business continuity during hardware failures or traffic spikes, and protects customer trust.
- **Common controls:** High-availability architectures (load balancers, Multi-AZ databases), automated backups, DDoS protection, and disaster recovery failover.

---

## 2. CIA Triad Comparison Table

| Principle | Primary Goal | Threat Prevented | Example Security Controls |
| :--- | :--- | :--- | :--- |
| **Confidentiality** | Keep data private and restricted to authorized users | Unauthorized access, eavesdropping, data leaks | IAM least-privilege policies, MFA, TLS/HTTPS, KMS encryption |
| **Integrity** | Keep data trustworthy, accurate, and untampered | Unauthorized modification, corruption, man-in-the-middle tampering | Checksums/hashes, S3 Object Lock, audit logs, read-only permissions |
| **Availability** | Keep systems and data accessible when needed | Downtime, hardware failure, DDoS attacks, single points of failure | Application Load Balancer, RDS Multi-AZ, Route 53 failover, S3 backups |

---

## 3. Practical Exercise: Applying the CIA Triad to an AWS Web Application

**Scenario:** An organization hosts a customer portal on AWS using an Application Load Balancer, EC2 web servers, an Amazon RDS database, and an S3 backup bucket.

1. **Confidentiality Control:** Restrict S3 backup bucket access using an IAM role (`ec2-s3-backup-policy`) so only the EC2 web servers can upload backups, and block all public bucket access.
2. **Integrity Control:** Enable versioning and checksum verification on S3 backup objects, and restrict database write access so support staff only have read-only permissions.
3. **Availability Control:** Deploy EC2 instances across multiple Availability Zones behind an ALB and configure RDS Multi-AZ with automated failover so a single server or AZ outage does not take the portal offline.
