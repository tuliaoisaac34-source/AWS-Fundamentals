# AWS Disaster Recovery and Troubleshooting Runbook

## Recovery Objectives

- Proposed RTO: 1 hour
- Proposed RPO: 15 minutes

These are design targets, not AWS guarantees.

## Scenario 1: HTTP 502 Bad Gateway

Possible causes:
- Application server unavailable
- Backend returning an invalid response
- Application service stopped
- Incorrect target group configuration

Troubleshooting:
1. Check ALB target health.
2. Check EC2 instance status.
3. Check whether the application service is running.
4. Review Nginx and application logs.
5. Verify backend port and security group rules.

## Scenario 2: HTTP 504 Gateway Timeout

Possible causes:
- Backend response timeout
- Slow application processing
- Database connectivity issues
- Network or security group problems

Troubleshooting:
1. Check application health.
2. Review EC2 CPU and memory.
3. Check database connectivity.
4. Review application and database logs.
5. Verify routing and security group rules.

## Scenario 3: RDS Failover

Expected behavior:
- RDS performs a supported Multi-AZ failover.
- The database endpoint is updated to point to the new primary.
- The application may experience a temporary interruption.
- The application should reconnect using the database endpoint.

Recovery actions:
1. Check RDS database status.
2. Check application connectivity.
3. Verify the application reconnects.
4. Review relevant logs and alarms.

## Scenario 4: Application Availability

1. Check Route 53 health-check status.
2. Check ALB target health.
3. Confirm the recovery destination is available.
4. Follow the documented DNS failover procedure.
5. Verify application access after recovery.

## Limitations

This is a proposed operational runbook.
No live failover or disaster recovery test was performed.
