# Lab 05: Network Security Checklist

## Goal

Create a practical checklist for reviewing basic AWS cloud network security.

## Checklist

- [ ] Root account is not used for daily work
- [ ] MFA is enabled where possible
- [ ] IAM permissions follow least privilege
- [ ] Public subnets are used only when needed
- [ ] Private resources are not directly exposed to the internet
- [ ] Security groups allow only required ports
- [ ] SSH is limited to trusted IP ranges
- [ ] Unused rules are removed
- [ ] Lab instances are stopped or terminated after use
- [ ] Screenshots are cleaned before being uploaded to GitHub

## Troubleshooting Notes

When a connection fails, check:

1. Instance state
2. Correct public IP or DNS name
3. SSH key file permissions
4. Username for the AMI
5. Security group inbound rule
6. Route table and internet gateway
7. Local firewall or network restrictions

## What I Learned

Cloud troubleshooting works best when checking one layer at a time: identity, instance state, network path, firewall rules, and local client setup.
