# Day 13 - Amazon S3 Practical Training

## 1. What is Amazon S3?
S3 stands for Simple Storage Service.
It is an AWS object storage service used to store files, backups, logs and application data.

## 2. S3 Bucket and Objects
- Bucket: Container for objects.
- Object: A file stored in S3.
- Object key: The name used to identify an object.

## 3. S3 Versioning
Versioning maintains multiple versions of an object.

When we upload a file again with the same key, S3 creates a new version if Versioning is enabled.

Benefits:
- Recover from accidental overwrites.
- Recover from normal deletions.
- Keep multiple versions of important files.

Permanently deleting a specific version removes that version.

## 4. Delete Marker
When we normally delete an object in a versioned bucket, S3 creates a delete marker.

Previous versions remain stored.

Permanently deleting the delete marker can make the previous version visible again.

## 5. S3 IAM Permissions
- s3:GetObject: Read or download objects.
- s3:PutObject: Upload objects.
- s3:DeleteObject: Delete objects.

These permissions are separate.

## 6. IAM Policy vs S3 Bucket Policy
IAM policy:
Attached to an IAM user, group or role.

Bucket policy:
Attached to an S3 bucket. It can grant permissions to specified principals.

Explicit Deny overrides Allow.

## 7. Practical: S3 Bucket Policy

Bucket name:
raju-devops-practical-2026

Test IAM user:
s3-test-user

Practical objective:
Allow the test user to upload objects using s3:PutObject.

The bucket policy allowed:
s3:PutObject

The test user successfully uploaded an object.

The test user was not granted s3:DeleteObject.

## 8. S3 Lifecycle Policy
Lifecycle policies automate object transitions and expiration.

Example:
- Keep recent logs in S3 Standard.
- Move objects to S3 Standard-IA after 30 days.
- Delete objects after 90 days.

Lifecycle rules must be configured manually. AWS performs the configured actions automatically.

## 9. S3 Storage Classes

S3 Standard:
- For frequently accessed data.
- Designed for low-latency access.
- No retrieval fee.

S3 Standard-IA:
- For infrequently accessed data.
- Provides immediate access when needed.
- Lower storage cost than Standard.
- Retrieval charges and minimum storage duration apply.

## 10. S3 Data Protection Features

Versioning:
Maintains multiple versions of objects.

MFA Delete:
Adds MFA protection for certain versioning-related operations.

Object Lock:
Helps protect objects from deletion or modification during configured retention periods.

Cross-Region Replication (CRR):
Replicates objects across AWS Regions when configured correctly.

Replication alone is not a complete backup strategy.

## 11. Interview Questions and Answers

Q1. What is Amazon S3?
A: Amazon S3 is an object storage service used to store and retrieve data.

Q2. What happens when we upload the same file name with Versioning enabled?
A: S3 creates a new version and retains the previous version.

Q3. What happens when we normally delete an object in a versioned bucket?
A: S3 usually creates a delete marker. Previous versions remain.

Q4. Can we recover a permanently deleted object version?
A: No. That specific version cannot be recovered using Versioning.

Q5. What is the difference between GetObject and PutObject?
A: GetObject allows reading or downloading an object. PutObject allows uploading an object.

Q6. Does deleting an IAM user delete the S3 objects uploaded by that user?
A: No. IAM identities and S3 objects are separate AWS resources.

Q7. What is an S3 Lifecycle Policy?
A: It automates object transitions and expiration based on configured rules.

Q8. What is the difference between S3 Standard and Standard-IA?
A: Standard is for frequently accessed data. Standard-IA is for infrequently accessed data that needs immediate retrieval.

Q9. What happens if a user has PutObject but not GetObject?
A: The user can upload objects but cannot read or download them, assuming no other permissions grant access.

## 12. Important Practical Reminders
- Versioning cannot recover permanently deleted versions.
- GetObject, PutObject and DeleteObject are separate permissions.
- Explicit Deny overrides Allow.
- Lifecycle rules can delete data. Review them carefully.
- S3 storage, requests and retrieval can incur charges.
