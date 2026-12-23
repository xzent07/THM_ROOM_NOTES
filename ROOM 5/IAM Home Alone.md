# IAM Home Alone

**TryHackMe:** Advent of Cyber 2026 – Day 23  
**Topic:** AWS IAM and cloud security

## Learning objectives
- Understand IAM users, roles and policies.
- Learn how role assumption changes active permissions.
- Understand Amazon S3 objects and AWS Lambda functions.

## Key concepts

### IAM users
An IAM user is an identity within an AWS account. Permissions can be granted directly through policies or through group membership.

### IAM roles
A role is an identity with permissions that can be assumed temporarily. Unlike a user, it does not have its own permanent login credentials.

### IAM policies
Policies define permissions. A role's permissions policy describes what it can do, while its trust policy describes who can assume it.

### STS and Switch Role
AWS Security Token Service (STS) provides temporary credentials. The console's Switch Role feature lets a user work under a role's permissions for a temporary session.

### Amazon S3
S3 stores objects inside buckets. Objects may include text files and other data. Access is governed by permissions.

### AWS Lambda
Lambda runs code without requiring server management. The console's Test feature invokes a function with a JSON event and displays the result.

## Room observations
- The lab account contained six IAM users.
- The first role was `PowerPlantAuditRole`.
- The second role was `PowerPlantOpsRole`.
- The room used the us-east-1 region.

## Lab answers
| Question | Answer |
| --- | --- |
| Total IAM users | 6 |
| First role | PowerPlantAuditRole |
| Access code | TechoWasHere99 |
| Second role | PowerPlantOpsRole |
| Flag | THM{th3_f1n4l_sh0wd0wn} |

## Security takeaways
- Follow the principle of least privilege.
- Review role trust relationships and permission policies.
- Avoid storing sensitive credentials in object storage.
- Limit access to sensitive functions and audit cloud activity.
