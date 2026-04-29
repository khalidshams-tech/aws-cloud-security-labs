# VPC Lab

## Overview

This project documents AWS VPC and networking practice. The lab focuses on basic cloud network design, public and private subnets, route tables, and secure communication between services.

## What I Built

- Reviewed a VPC architecture with public and private subnets
- Practiced network segmentation concepts
- Studied internet gateway and route table placement
- Connected the design to EC2 and database access patterns

## AWS Services Used

- Amazon VPC
- Subnets
- Route tables
- Internet gateway
- Security groups
- Amazon EC2
- Amazon RDS concepts

## Architecture

```text
Internet
  |
Internet Gateway
  |
VPC
+-- Public subnet
|   +-- EC2 web server
+-- Private subnet
    +-- Database or private service
```

## Security Best Practices

- Keep only required resources public
- Place databases in private subnets
- Use security groups to control service-to-service access
- Avoid opening management ports to the entire internet
- Document CIDR ranges and route table purpose

## Screenshots

Sanitized architecture screenshots:

```markdown
![VPC with EC2 and RDS architecture](screenshots/vpc-ec2-rds-architecture.png)
![Application Load Balancer and Auto Scaling architecture](screenshots/alb-auto-scaling-architecture.png)
![RDS connectivity and security summary](screenshots/rds-connectivity-security.png)
```

## Step-by-Step Process

1. Reviewed VPC structure
2. Identified public and private subnet roles
3. Reviewed internet gateway placement
4. Connected route table behavior to public access
5. Documented security rules for public and private resources

## Lessons Learned

- VPC design controls how cloud systems communicate
- Public and private subnets support better security separation
- Route tables are important for troubleshooting network access
- Network documentation helps explain architecture decisions

## Future Improvements

- Add a cleaned VPC console screenshot
- Add route table examples
- Add a subnet planning table
- Add a network troubleshooting checklist
