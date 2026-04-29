# IAM Lab

## Overview

This project documents AWS Identity and Access Management practice. The lab focuses on IAM users, user groups, permissions, and least privilege access.

## What I Built

- Created IAM user groups for different access needs
- Practiced separating administrative and support roles
- Reviewed how permissions can be assigned to groups
- Documented security best practices for identity management

## AWS Services Used

- AWS IAM
- IAM users
- IAM user groups
- IAM permissions and policies

## Architecture

```text
IAM
+-- User groups
|   +-- EC2-Admin
|   +-- EC2-Support
|   +-- S3-Support
+-- Users assigned to groups
+-- Permissions assigned by role
```

## Security Best Practices

- Use least privilege permissions
- Assign permissions through groups instead of directly to users
- Use MFA where possible
- Avoid using the root account for daily work
- Review unused access regularly
- Never upload access keys or credentials to GitHub

## Screenshots

Add screenshot here: IAM user groups page.

```markdown
![IAM user groups](screenshots/iam-user-groups.png)
```

## Step-by-Step Process

1. Opened the IAM console
2. Reviewed user groups
3. Created or identified groups for EC2 and S3 support roles
4. Confirmed each group had defined permissions
5. Documented how groups support least privilege access

## Lessons Learned

- IAM is the foundation of AWS security
- Groups make permissions easier to manage
- Role-based access is safer than giving every user broad permissions
- Documentation helps explain why access was created

## Future Improvements

- Add example policy summaries
- Add MFA notes
- Add an access review checklist
- Add more screenshots after redacting sensitive details
