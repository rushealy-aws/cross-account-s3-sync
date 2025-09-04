# Cross-Account S3 Sync Guide

Built and tested September 2, 2025, by Boris Cortes.

## Overview
This guide explains how to sync data from an S3 bucket in one AWS account to another S3 bucket in a different AWS account using AWS CLI.

## Prerequisites
- AWS CLI installed and configured with destination account credentials
- Access to source bucket's AWS account to modify bucket policy

## Step 1: Configure Source Bucket Policy

The source account owner needs to add this bucket policy to **SOURCE-BUCKET**:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::DESTINATION-ACCOUNT-ID:root"
      },
      "Action": [
        "s3:GetObject",
        "s3:ListBucket",
        "s3:GetObjectTagging",
        "s3:GetObjectVersion",
        "s3:GetObjectVersionTagging",
        "s3:ListBucketVersions"
      ],
      "Resource": [
        "arn:aws:s3:::SOURCE-BUCKET",
        "arn:aws:s3:::SOURCE-BUCKET/*"
      ]
    }
  ]
}
```

**Replace:**
- `DESTINATION-ACCOUNT-ID` with the destination AWS account ID
- `SOURCE-BUCKET` with the actual source bucket name

### How to Apply the Policy

1. Go to AWS S3 Console
2. Select the **SOURCE-BUCKET**
3. Go to **Permissions** tab
4. Click **Bucket policy**
5. Paste the JSON policy above
6. Click **Save changes**

## Step 2: Configure AWS CLI (Destination Account)

Ensure your AWS CLI is configured with destination account credentials:

```bash
aws configure
```

## Step 3: Test Access to Source Bucket

```bash
aws s3 ls s3://SOURCE-BUCKET
```

If successful, you'll see the bucket contents.

## Step 4: Preview the Sync (Dry Run)

```bash
aws s3 sync s3://SOURCE-BUCKET s3://DESTINATION-BUCKET --dryrun
```

This shows what will be copied without actually executing the sync.

## Step 5: Execute the Sync

```bash
aws s3 sync s3://SOURCE-BUCKET s3://DESTINATION-BUCKET
```

## Troubleshooting

### Access Denied on GetObjectTagging

If you encounter tagging permission errors, use:

```bash
aws s3 sync s3://SOURCE-BUCKET s3://DESTINATION-BUCKET --no-copy-tags
```

### Minimal Permissions (Alternative)

For basic sync without tags or versioning, use this minimal bucket policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::DESTINATION-ACCOUNT-ID:root"
      },
      "Action": [
        "s3:GetObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::SOURCE-BUCKET",
        "arn:aws:s3:::SOURCE-BUCKET/*"
      ]
    }
  ]
}
```

Then sync with:
```bash
aws s3 sync s3://SOURCE-BUCKET s3://DESTINATION-BUCKET --no-copy-tags
```

## Common Sync Options

- `--delete`: Remove files in destination not in source
- `--exclude "*.tmp"`: Skip files matching pattern
- `--include "*.jpg"`: Include only files matching pattern
- `--storage-class STANDARD_IA`: Set storage class for cost optimization
- `--dryrun`: Preview changes without executing

## Complete Example

```bash
# Test access
aws s3 ls s3://SOURCE-BUCKET

# Preview changes
aws s3 sync s3://SOURCE-BUCKET s3://DESTINATION-BUCKET --dryrun

# Execute sync
aws s3 sync s3://SOURCE-BUCKET s3://DESTINATION-BUCKET

# Sync with options
aws s3 sync s3://SOURCE-BUCKET s3://DESTINATION-BUCKET --delete --no-copy-tags
```

## Security Notes

- The bucket policy grants access to the entire destination AWS account
- For enhanced security, consider creating a specific IAM role instead of using account root
- Review and remove the policy after sync completion if it's a one-time operation
