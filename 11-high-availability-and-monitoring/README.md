# AWS High Availability and Monitoring

## Project Overview

This project extends the previous AWS networking,
compute, storage, and IAM designs into a high-availability
cloud application architecture.

## AWS Services

- Amazon Route 53
- Application Load Balancer
- Amazon RDS Multi-AZ
- Amazon CloudWatch
- Amazon EC2
- Amazon S3
- AWS IAM

## Architecture

Users access the application through Route 53
and an Application Load Balancer.

The ALB distributes traffic to EC2 application
servers across two Availability Zones.

The application connects to a private RDS
Multi-AZ database.

EC2 uses an IAM role to upload backup objects
to S3.

CloudWatch monitors application and infrastructure
metrics and collects application logs.

## Project Documents

- alb-design.md
- rds-multiaz-design.md
- route53-failover-design.md
- cloudwatch-monitoring-strategy.md
- disaster-recovery-runbook.md

## High Availability

- ALB across multiple Availability Zones
- EC2 application servers across two AZs
- RDS Multi-AZ standby
- Route 53 DNS routing and failover design

## Monitoring

- EC2 CPU utilization
- ALB unhealthy host count
- RDS free storage space
- Nginx access and error logs

## Disaster Recovery

Proposed RTO: 1 hour
Proposed RPO: 15 minutes

These are design objectives, not tested guarantees.

## Limitations

This is a documented architecture and design exercise.
No live AWS infrastructure, DNS failover, RDS failover,
or CloudWatch alarm deployment was performed.
