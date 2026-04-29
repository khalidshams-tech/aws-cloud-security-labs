# Lab 03: EC2 Secure Access

## Goal

Practice launching an EC2 instance and connecting securely while limiting unnecessary exposure.

## Topics Practiced

- EC2 instance launch basics
- SSH access
- Key pairs
- Security groups
- Instance state review
- Basic troubleshooting

## Lab Summary

EC2 provides virtual servers in AWS. In this lab, I practiced the process of launching an instance, using SSH access, and reviewing the security settings that control inbound connections.

## Security Notes

- Protect private key files
- Do not commit `.pem` files to GitHub
- Limit SSH access to trusted IP ranges
- Close unused inbound ports
- Stop or terminate lab instances when finished to control cost

## Screenshot Placeholder

Add a cleaned screenshot here:

```markdown
![EC2 secure access screenshot](../screenshots/ec2-secure-access.png)
```

Before uploading, remove or blur public IP addresses, instance IDs, account IDs, and private key names.

## What I Learned

- Secure access requires both correct keys and correct network rules
- Security groups control inbound access to instances
- SSH troubleshooting includes username, key, port, and network checks
- Cloud labs should be cleaned up after use
