# AWS CloudWatch Monitoring Strategy

## Objective

Define a monitoring strategy for EC2, ALB, RDS,
and the Nginx application.

## Metrics and Alarms

| Resource | Metric | Threshold |
|---|---|---|
| EC2 | CPUUtilization | Above 80% for 2 consecutive 5-minute periods |
| ALB | UnHealthyHostCount | At least 1 unhealthy host for 1 minute |
| RDS | FreeStorageSpace | Below 5 GiB |

## Alarm Actions

- EC2 CPU alarm: Investigate server utilization.
- ALB alarm: Investigate unhealthy targets and application health.
- RDS storage alarm: Investigate database storage usage.

SNS email notifications may be configured
for alarm actions.

## Log Collection

CloudWatch Agent can collect Nginx access and error logs.

Proposed log groups:
- /aws/ec2/nginx/access
- /aws/ec2/nginx/error

Proposed retention: 30 days.

The EC2 role must have appropriate permissions
to publish logs.

## Limitations

These are proposed monitoring configurations.
No live CloudWatch alarms, log groups, or notifications
were deployed or tested.
