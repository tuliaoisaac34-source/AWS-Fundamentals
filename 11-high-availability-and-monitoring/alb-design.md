# Application Load Balancer Design

## Objective

Design an internet-facing Application Load Balancer
that distributes application traffic across two EC2
application servers in separate Availability Zones.

## Architecture

- Internet-facing Application Load Balancer
- Public Subnet A and Public Subnet B
- HTTPS listener on port 443
- HTTP port 80 redirects to HTTPS
- ACM certificate for HTTPS
- Target group using EC2 instances
- Backend application port TCP 8080
- Health check path: /health

## Traffic Flow

Internet → ALB → Target Group → EC2 App-A / App-B

## Security Design

- ALB security group allows HTTPS 443 from the internet.
- App security group allows TCP 8080 only from the ALB security group.
- Application servers remain in private subnets.
- Administrative access is restricted.

## Availability

The ALB spans two public subnets in separate
Availability Zones and distributes requests
to healthy registered targets.

## Limitations

This is an architecture design exercise.
No live ALB or EC2 deployment was performed.
