# Lab 04: Security Groups

## Goal

Understand how AWS security groups control traffic to cloud resources.

## Topics Practiced

- Inbound rules
- Outbound rules
- Port numbers
- Source IP ranges
- Least privilege access
- Rule documentation

## Lab Summary

Security groups work like virtual firewalls for AWS resources. In this lab, I practiced reviewing rules and thinking about which traffic should be allowed or denied.

## Example Rule Review

| Service | Port | Source | Security Question |
| --- | --- | --- | --- |
| SSH | 22 | Trusted IP only | Is access limited to the correct administrator? |
| HTTP | 80 | Public when needed | Is the web service meant to be public? |
| HTTPS | 443 | Public when needed | Is encrypted web traffic required? |

## Security Notes

- Avoid `0.0.0.0/0` for SSH
- Keep rule descriptions clear
- Remove old temporary rules
- Review security groups after each lab
- Allow only required ports

## Screenshot Placeholder

Add a cleaned screenshot here:

```markdown
![Security group rules screenshot](../screenshots/security-groups.png)
```

Before uploading, remove or blur live IP addresses and account details.

## What I Learned

- Security group rules should be specific and easy to explain
- Open ports increase risk
- Documentation makes later troubleshooting easier
- Security rules should be reviewed after lab work
