# CloudWatch Monitoring Lab

## Overview

This project documents cloud monitoring and security visibility practice. The focus is on understanding dashboards, failed login attempts, denied events, root user activity, and security group changes.

## What I Built

- Reviewed a security monitoring dashboard
- Studied failed console login attempts
- Reviewed access denied events
- Reviewed security group and network ACL changes
- Documented why monitoring matters for cloud security

## AWS Services Used

- Amazon CloudWatch concepts
- AWS CloudTrail concepts
- IAM security events
- EC2 security group monitoring
- Network ACL monitoring concepts

## Architecture

```text
AWS account activity
  |
CloudTrail and service logs
  |
CloudWatch metrics and dashboard
  |
Security review and investigation
```

## Security Best Practices

- Monitor failed login attempts
- Watch for root user activity
- Review destructive actions
- Track security group changes that allow public access
- Investigate unusual access denied events
- Blur IP addresses, account IDs, and usernames before sharing screenshots

## Screenshots

Add screenshot here: security monitoring dashboard.

```markdown
![Security monitoring dashboard](screenshots/security-monitoring-dashboard.png)
```

## Step-by-Step Process

1. Reviewed security dashboard panels
2. Checked failed login attempt charts
3. Reviewed access denied event trends
4. Looked for security group and network ACL changes
5. Documented which events should be investigated

## Lessons Learned

- Monitoring helps detect risky behavior
- Failed logins and root user activity should be reviewed
- Security group changes can create public exposure
- Dashboards help summarize cloud security events quickly

## Future Improvements

- Add CloudWatch alarm examples
- Add CloudTrail event examples
- Add a monitoring response checklist
- Add sanitized screenshots for key dashboard panels
