# CIA Triad

Protects data and systems through **Confidentiality**, **Integrity**, and **Availability**.

| Pillar | Goal | Prevents | AWS / Security Control |
| :--- | :--- | :--- | :--- |
| **Confidentiality** | Restrict access to authorized users | Data leaks & exposure | IAM least privilege, MFA, TLS, KMS |
| **Integrity** | Keep data accurate & untampered | Unauthorized edits & corruption | S3 versioning/hashes, read-only roles, audit logs |
| **Availability** | Keep systems & data reachable | Downtime & single-point failure | ALB, RDS Multi-AZ, Route 53 failover, backups |

## Practical Exercise (AWS Web App)
- **Confidentiality:** Use an IAM role (`ec2-s3-backup-policy`) so only EC2 uploads backups and block public S3 access.
- **Integrity:** Enable S3 versioning/checksums and restrict write permissions so support stays read-only.
- **Availability:** Run EC2 across multiple AZs behind an ALB with RDS Multi-AZ failover.
