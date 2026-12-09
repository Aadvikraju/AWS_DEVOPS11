# Day 12 - AWS IAM Practical

## 1. What is IAM?
IAM stands for Identity and Access Management.
It controls who can access AWS resources and what actions they can perform.

## 2. IAM Users
An IAM user represents an identity that can access AWS resources.

## 3. IAM Groups
An IAM group is a collection of IAM users.
Policies attached to a group provide permissions to its users.

## 4. IAM Policies
IAM policies are JSON documents that define permissions.
Important elements:
- Effect: Allow or Deny
- Action: AWS operation
- Resource: AWS resource

## 5. IAM Policy vs Bucket Policy
- IAM policy: Attached to a user, group or role.
- Bucket policy: Attached to an S3 bucket.

## 6. Explicit Deny
Explicit Deny overrides Allow.
If no applicable Allow exists, access is implicitly denied.

## 7. AccessDenied Troubleshooting
1. Check IAM policies.
2. Check group permissions.
3. Check resource-based policies.
4. Check for explicit Deny.
5. Check permissions boundaries and SCPs if applicable.

## 8. Practical Learning
- IAM users and groups
- Managed and custom policies
- Read-only permissions
- Allow and Deny
- AccessDenied troubleshooting

## 9. Interview Questions

Q1. What is IAM?
A: IAM manages identities and access to AWS resources.

Q2. What is an IAM group?
A: A collection of IAM users that can share permissions.

Q3. What happens when Allow and explicit Deny both apply?
A: Explicit Deny takes precedence.

Q4. What is AccessDenied?
A: The requested action is not authorized.

Q5. What is the principle of least privilege?
A: Give users only the permissions they need.
