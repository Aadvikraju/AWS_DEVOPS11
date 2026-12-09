
# Day 13 – AWS IAM Practical Training

## 1. What is IAM?
IAM stands for Identity and Access Management.

IAM manages authentication and authorization in AWS.

## 2. IAM Components
- IAM Users
- IAM Groups
- IAM Policies
- IAM Roles
- IAM Instance Profiles

## 3. IAM User
An IAM user represents an individual identity.

Example: devuser1

## 4. IAM Group
An IAM group is a collection of IAM users.

Practical:
1. Created Developers group.
2. Attached ReadOnlyAccess policy.
3. Created devuser1.
4. Added devuser1 to Developers group.

Users inherit permissions assigned through their group.

## 5. IAM Policy
A policy defines which AWS actions are allowed or denied.

Policy used: ReadOnlyAccess.

## 6. IAM Role
An IAM role provides temporary credentials to an authorized identity or AWS service.

Practical:
Role name: EC2-S3-ReadOnly-Role

Policy: AmazonS3ReadOnlyAccess

Trusted entity: EC2

## 7. IAM Instance Profile
An instance profile is a container for an IAM role.
It allows an IAM role to be associated with an EC2 instance.

An instance profile contains one IAM role at a time.

## 8. AWS CLI Commands

Check AWS identity:

aws sts get-caller-identity

List S3 buckets:

aws s3 ls

List buckets using S3 API:

aws s3api list-buckets

## 9. EC2 to S3 Access Workflow

1. Create an IAM role.
2. Select EC2 as trusted entity.
3. Attach AmazonS3ReadOnlyAccess.
4. Attach role to EC2.
5. Verify identity using AWS STS.
6. Test S3 listing.

## 10. Important Interview Questions

Q1. What is IAM?
Q2. Difference between IAM user and group?
Q3. What is an IAM role?
Q4. Why use IAM roles with EC2?
Q5. What is an instance profile?
Q6. What is least privilege?
Q7. Difference between authentication and authorization?
Q8. Difference between aws configure and EC2 IAM roles?

## 11. Important Security Practices

- Never hardcode AWS access keys.
- Never upload secret credentials to GitHub.
- Use IAM roles for EC2 workloads.
- Follow least privilege.
- Enable MFA for the root account.

# Day 13 – AWS IAM Practical Training

## 1. What is IAM?
IAM stands for Identity and Access Management.

IAM manages authentication and authorization in AWS.

## 2. IAM Components
- IAM Users
- IAM Groups
- IAM Policies
- IAM Roles
- IAM Instance Profiles

## 3. IAM User
An IAM user represents an individual identity.

Example: devuser1

## 4. IAM Group
An IAM group is a collection of IAM users.

Practical:
1. Created Developers group.
2. Attached ReadOnlyAccess policy.
3. Created devuser1.
4. Added devuser1 to Developers group.

Users inherit permissions assigned through their group.

## 5. IAM Policy
A policy defines which AWS actions are allowed or denied.

Policy used: ReadOnlyAccess.

## 6. IAM Role
An IAM role provides temporary credentials to an authorized identity or AWS service.

Practical:
Role name: EC2-S3-ReadOnly-Role

Policy: AmazonS3ReadOnlyAccess

Trusted entity: EC2

## 7. IAM Instance Profile
An instance profile is a container for an IAM role.
It allows an IAM role to be associated with an EC2 instance.

An instance profile contains one IAM role at a time.

## 8. AWS CLI Commands

Check AWS identity:

aws sts get-caller-identity

List S3 buckets:

aws s3 ls

List buckets using S3 API:

aws s3api list-buckets

## 9. EC2 to S3 Access Workflow

1. Create an IAM role.
2. Select EC2 as trusted entity.
3. Attach AmazonS3ReadOnlyAccess.
4. Attach role to EC2.
5. Verify identity using AWS STS.
6. Test S3 listing.


Hands-on practice:


# Practical 04 – EC2 to S3 Access

## Objective
Allow an EC2 instance to access S3 using an IAM role.

## Implementation
1. Created EC2-S3-ReadOnly-Role.
2. Selected EC2 as trusted entity.
3. Attached AmazonS3ReadOnlyAccess.
4. Attached role to EC2 instance.

## Command 1
aws sts get-caller-identity

## Expected verification
ARN contains:
assumed-role/EC2-S3-ReadOnly-Role/

## Command 2
aws s3 ls

## Actual result
Bucket listed successfully:
rajuraichal11

## Learning
EC2 can use temporary credentials
provided through its IAM role.
No long-term access keys are required.



## 10. Important Interview Questions

Q1. What is IAM?
Q2. Difference between IAM user and group?
Q3. What is an IAM role?
Q4. Why use IAM roles with EC2?
Q5. What is an instance profile?
Q6. What is least privilege?
Q7. Difference between authentication and authorization?
Q8. Difference between aws configure and EC2 IAM roles?


