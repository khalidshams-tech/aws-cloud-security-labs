# S3 Static Website Lab

## Overview

This project documents Amazon S3 practice for creating buckets, understanding object storage, and learning static website hosting concepts.

## What I Built

- Created or reviewed an S3 bucket
- Practiced object storage navigation
- Reviewed access control concepts
- Documented safe sharing rules for S3 screenshots

## AWS Services Used

- Amazon S3
- S3 buckets
- S3 objects
- Bucket permissions
- Static website hosting concepts

## Architecture

```text
User browser
  |
S3 static website endpoint
  |
S3 bucket objects
```

## Security Best Practices

- Keep buckets private unless public access is required
- Review block public access settings
- Avoid uploading sensitive files
- Use clear bucket policies only when needed
- Do not expose private bucket names if they should not be public

## Screenshots

Add screenshot here: S3 bucket objects page.

```markdown
![S3 bucket objects](screenshots/s3-bucket-objects.png)
```

## Step-by-Step Process

1. Opened the Amazon S3 console
2. Created or reviewed an S3 bucket
3. Checked the Objects tab
4. Reviewed upload and permissions options
5. Documented public access risks

## Lessons Learned

- S3 is used for object storage
- Static websites can be hosted from S3 when configured correctly
- Bucket permissions must be reviewed carefully
- Public access should be intentional, not accidental

## Future Improvements

- Add static website hosting configuration notes
- Add an example `index.html`
- Add bucket policy notes
- Add sanitized screenshots for permissions and properties
