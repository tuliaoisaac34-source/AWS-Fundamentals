# AWS IAM Security Design

## Project Overview

This project demonstrates an IAM security design
for the AWS web server architecture developed in Week 2.

The objective is to apply least privilege,
role-based access, and secure service authentication.

## Architecture Components

- IAM users and groups
- IAM permission policies
- EC2 IAM role
- EC2 trust policy
- S3 backup permissions
- MFA and IAM security controls

## Project Structure

- access-matrix.md
- security-controls.md
- validation-results.md
- policies/
- diagrams/
- screenshots/

## Security Design

Developer and support access are limited to
specific EC2 information.

The EC2 backup role is designed to upload objects
to a designated S3 bucket.

The trust policy allows EC2 to assume the role.
The permission policy defines the permitted S3 action.

## Validation

JSON syntax validation was performed using
Python in Ubuntu WSL.

No live AWS deployment was performed.

## Key Learnings

- IAM users, groups, roles, and policies
- Trust policies versus permission policies
- JSON policy structure
- Least-privilege access
- Temporary credentials for EC2
- MFA and IAM security controls

## Limitations

This project is a documented security design.
It does not represent a live AWS deployment
or verified AWS permission simulation.
