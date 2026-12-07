# Amazon RDS Multi-AZ Architecture

## Objective

Design a private PostgreSQL database architecture
using traditional RDS Multi-AZ deployment.

## Architecture

- Amazon RDS PostgreSQL
- Primary database in Private DB-A
- Standby database in Private DB-B
- DB subnet group across two Availability Zones
- TCP 5432 database connection
- No public database access
- Encryption enabled
- Automated backups with a proposed 7-day retention

## Security

The database security group allows TCP 5432
only from the application security group.

The database is not publicly accessible.

## High Availability

RDS maintains a standby database in a separate
Availability Zone.

During a supported failover, the database endpoint
is updated to point to the new primary.

Applications must be able to reconnect.

## Important Notes

Traditional Multi-AZ DB instance standby
is not used for normal read traffic.

Multi-AZ is not the same as a read replica.

## Limitations

This is a proposed architecture.
No live RDS instance was deployed or tested.
