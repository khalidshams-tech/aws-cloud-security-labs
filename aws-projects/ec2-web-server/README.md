# EC2 Web Server Lab

## Overview

This project documents Amazon EC2 practice for launching instances, reviewing instance status, using SSH access, and understanding security group rules.

## What I Built

- Launched EC2 lab instances
- Reviewed instance state and status checks
- Practiced secure SSH access concepts
- Reviewed bastion host and web server placement
- Documented security risks around public access

## AWS Services Used

- Amazon EC2
- Security groups
- SSH key pairs
- AWS regions and availability zones
- VPC networking concepts

## Architecture

```text
Administrator
  |
SSH
  |
Bastion host or public EC2 instance
  |
Private or internal web server
```

## Security Best Practices

- Protect private key files
- Do not upload `.pem` files to GitHub
- Limit SSH access to trusted IP ranges
- Keep only required ports open
- Stop or terminate lab instances when finished
- Redact public IPs, instance IDs, and account IDs before sharing screenshots

## Screenshots

Sanitized EC2 screenshots:

```markdown
![EC2 instances](screenshots/ec2-instances.png)
![EC2 dashboard user 1](screenshots/ec2-dashboard-user1.png)
![EC2 dashboard user 2](screenshots/ec2-dashboard-user2.png)
```

## Step-by-Step Process

1. Opened the EC2 console
2. Reviewed the selected AWS region
3. Launched or reviewed EC2 instances
4. Checked instance state and status checks
5. Reviewed SSH key pair and security group settings
6. Documented what should be protected before sharing screenshots

## Lessons Learned

- EC2 access depends on instance state, key pairs, security groups, and network routing
- Bastion hosts can help control administrative access
- Security groups should be reviewed before and after a lab
- Cloud screenshots must be checked carefully before publishing

## Future Improvements

- Add web server installation steps
- Add a sanitized security group screenshot
- Add SSH troubleshooting notes
- Add a simple architecture diagram
