# AWS IAM Access Matrix

## Project Context

This access matrix defines the identities and permissions
required for the AWS web server architecture designed in Week 2.

## Identity and Access Matrix

| Identity | Group / Role | Required Access |
|---|---|---|
| CloudAdmin | Administrators | Administrative access |
| Developer01 | Developers | View EC2 instance information |
| Support01 | ReadOnlySupport | View EC2 status and tags |
| EC2-Nginx-Backup-Role | EC2 Instance Role | Upload backups to designated S3 bucket |

## Access Requirements

### CloudAdmin
Responsible for managing AWS infrastructure and IAM configuration.
Administrative permissions should be restricted to authorized administrators.

### Developer01
Can view EC2 instance information.
Cannot terminate or modify EC2 instances.

### Support01
Can inspect EC2 instance status and tags for troubleshooting.
Cannot modify or terminate infrastructure.

### EC2-Nginx-Backup-Role
Allows an EC2 instance to upload backup files to a designated S3 bucket.
It does not need permission to delete or read backup objects.

## Security Principles

- Least privilege
- Role-based access
- Separation of duties
- MFA for privileged human access
- No unnecessary long-term access keys
