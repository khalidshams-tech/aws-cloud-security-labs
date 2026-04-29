# Lab 01: IAM Basics

## Goal

Practice AWS Identity and Access Management concepts and document how IAM supports secure cloud administration.

## Topics Practiced

- IAM users
- IAM groups
- IAM roles
- Policies and permissions
- Least privilege
- Multi-factor authentication awareness

## Lab Summary

IAM controls who can access AWS resources and what actions they can perform. In this lab, I practiced the difference between identities, groups, roles, and permissions. The main security lesson is that users and services should receive only the access they need.

## Security Notes

- Avoid using the root account for daily work
- Use MFA when possible
- Prefer groups and roles over direct user permissions
- Review permissions regularly
- Never upload access keys or secret keys to GitHub

## Screenshot Placeholder

Add a cleaned screenshot here:

```markdown
![IAM lab screenshot](../screenshots/iam-basics.png)
```

Before uploading, remove or blur account IDs, usernames, and private details.

## What I Learned

- IAM is the foundation of AWS security
- Least privilege reduces risk
- Roles are useful for temporary or service-based access
- Documentation helps track why permissions exist
