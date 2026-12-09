# Amazon Route 53 DNS and Failover Design

## Objective

Design DNS routing for the AWS web application
and document a primary/secondary failover strategy.

## Primary DNS Configuration

- Domain: example.com
- Record type: A / Alias
- Target: Application Load Balancer
- Routing policy: Simple

## Failover Design

- Primary endpoint: Application Load Balancer
- Secondary endpoint: Recovery or maintenance site
- Routing policy: Failover
- Health check: Monitor the primary endpoint

## DNS Considerations

DNS caching and record TTL can affect how quickly
clients use the secondary destination.

Failover is not guaranteed to be instantaneous.

## HTTPS Consideration

For a custom domain with HTTPS and an S3 static
website origin, use CloudFront in front of S3.

## Limitations

This is a DNS architecture design.
No hosted zone, health check, or failover record
was created in AWS.
