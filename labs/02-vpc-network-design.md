# Lab 02: VPC Network Design

## Goal

Practice the basic building blocks of an AWS Virtual Private Cloud and understand how cloud networks are organized.

## Topics Practiced

- VPCs
- Public and private subnets
- Route tables
- Internet gateways
- CIDR blocks
- Network segmentation

## Lab Summary

A VPC is a private network space inside AWS. In this lab, I practiced how subnets, route tables, and gateways control traffic flow. This connects directly to networking fundamentals such as IP addressing, routing, and segmentation.

## Security Notes

- Keep only required resources public
- Use private subnets when systems do not need direct internet access
- Review route tables carefully
- Document network ranges and purpose
- Avoid exposing unnecessary services to the internet

## Screenshot Placeholder

Add a cleaned screenshot here:

```markdown
![VPC network design screenshot](../screenshots/vpc-network-design.png)
```

Before uploading, remove or blur account IDs, live public IP addresses, and private naming details.

## What I Learned

- VPC design affects both connectivity and security
- Subnets help separate resources by purpose
- Route tables decide where traffic can go
- Network planning should be documented before deployment
