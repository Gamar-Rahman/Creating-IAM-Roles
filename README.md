# Creating-IAM-Roles
Creating IAM Roles for Secure AWS Access (EC2 & DynamoDB)
### Overview

This project demonstrates how to securely manage access to AWS services using IAM Roles instead of long-term credentials.

Implemented:

IAM Role for EC2 service
IAM Role for DynamoDB access
Trust relationships
Temporary credential usage

### What is IAM?

AWS IAM (Identity and Access Management) allows you to:

Control who can access AWS resources
Define what actions they can perform
Enforce secure authentication and authorization
### Problem Statement

Using IAM users with long-term access keys creates security risks:

Credential leakage
Hardcoded secrets in applications
Over-permissioned users

### The challenge:
How do we securely grant access to AWS services without exposing credentials?

### Solution

We implemented IAM Roles:

Assigned roles to EC2 instances
Granted scoped permissions (DynamoDB access)
Used temporary credentials instead of static keys

### Implementation Steps

🔹 Step 1: Create IAM Role (EC2)
Select trusted entity: EC2
Attach permissions policy
🔹 Step 2: Define Trust Relationship
Allow EC2 service to assume the role
🔹 Step 3: Attach Role to EC2
Assign role during or after instance creation
🔹 Step 4: Create DynamoDB Role
Grant access to DynamoDB actions
🔹 Step 5: Test Access
Access DynamoDB from EC2 without credentials

### Security Controls Implemented

✅ Temporary credentials (no static keys)
✅ Least privilege access
✅ Service-to-service authentication
✅ Trust relationships

### Testing
| Test Case           | Result     |
| ------------------- | ---------- |
| EC2 assumes role    | Success ✅  |
| DynamoDB access     | Success ✅  |
| No credentials used | Verified ✅ |


### Key Security Insight

### IAM Roles eliminate the need for hardcoded credentials.

This reduces:
Credential exposure risk
Attack surface
Insider threats

### Future Improvements
Enable IAM Access Analyzer
Add CloudTrail logging
Implement cross-account roles
Integrate with Zero Trust architecture
