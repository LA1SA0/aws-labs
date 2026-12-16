# 🔐 Introduction to AWS Identity and Access Management (IAM)

> This project documents an AWS Skill Builder lab where I managed access to AWS resources using IAM users, groups, and policies. I assigned permissions through groups based on job roles and tested the effect of each policy by signing in as different users.

## Architecture

### Business Scenario

The company is growing its use of Amazon EC2 and Amazon S3 and needs to give new team members access according to their job roles, without granting more permissions than necessary.

| User | Group | Permissions |
|---|---|---|
| user-1 | S3-Support | Read-only access to Amazon S3 |
| user-2 | EC2-Support | Read-only access to Amazon EC2 |
| user-3 | EC2-Admin | View, start, and stop Amazon EC2 instances |

## Services Used

| Service | Purpose |
|---|---|
| AWS IAM | Users, groups, and policies |
| Amazon EC2 | Resource used to test permissions |
| Amazon S3 | Resource used to test permissions |
| AWS Skill Builder | Lab environment |

## Workflow

```
Explore users and groups
          ↓
Inspect attached policies
          ↓
Add users to groups
          ↓
Sign in as each user
          ↓
Test allowed and denied actions
```

## Users and Groups

![IAM users before](images/01-iam-users-before.png)

Three users were pre-created (`user-1`, `user-2`, and `user-3`). Before any change, none of them belonged to a group, so they had no permissions.

![IAM groups](images/02-iam-groups.png)

Three groups were also available: `EC2-Admin`, `EC2-Support`, and `S3-Support`.

## Policies

![EC2-Support permissions](images/03-ec2-support-permissions.png)

| Group | Policy | Type |
|---|---|---|
| EC2-Support | AmazonEC2ReadOnlyAccess | AWS managed |
| S3-Support | AmazonS3ReadOnlyAccess | AWS managed |
| EC2-Admin | EC2-Admin-Policy | Inline |

A policy statement is made of three main elements:

- **Effect:** Allow or Deny
- **Action:** the API calls that can be made (e.g. `cloudwatch:ListMetrics`)
- **Resource:** the scope the rule applies to (a specific bucket, an instance, or `*` for any resource)

## How it Works

```
IAM User
   ↓
IAM Group
   ↓
Attached Policy
   ↓
Allow / Deny
   ↓
AWS Resource (EC2 or S3)
```

Instead of attaching policies directly to each user, users are added to groups and inherit the permissions from the group. When a user is added to a group, the new permissions apply right away.

![Add user to group](images/05-add-user-s3-support.png)

![User added](images/06-user1-added.png)

After adding each user to the matching group, every group showed 1 user.

![IAM users after](images/07-iam-users-after.png)

## Testing Each User

I used the IAM sign-in link in a private window to log in as each user.

| User | Tested | Result |
|---|---|---|
| user-1 | Open S3 bucket | Allowed |
| user-1 | View EC2 instances | Denied |
| user-2 | View EC2 instances | Allowed |
| user-2 | Stop EC2 instance | Denied |
| user-2 | List S3 buckets | Denied (no buckets listed) |
| user-3 | Stop EC2 instance | Allowed |

## Key Concepts Learned

- IAM users
- IAM user groups
- AWS managed policies
- Inline policies
- Policy structure (Effect, Action, Resource)
- Principle of least privilege
- Implicit deny
- Permission inheritance through groups
- IAM sign-in URL
- Testing permissions with different identities

## Real-World Applications

IAM is the foundation of access control in every AWS account, and this pattern of assigning permissions by role is used in most organizations.

- Onboarding new team members
- Separating support and admin roles
- Restricting access to production resources
- Read-only access for auditors
- Controlling access to sensitive data in S3
- Compliance and security reviews

## What I Learned

Through this lab I learned that permissions in AWS are denied by default and only granted when a policy explicitly allows an action. Assigning policies to groups instead of individual users makes access easier to manage, especially when people change roles. I also saw how the same user can be allowed in one service and denied in another, which shows the principle of least privilege working in practice. Another detail was that opening a console page does not require permission, but listing or changing resources does.

## Assessment

| Metric | Result |
|---|---|
| Score | 83% |
| Correct Answers | 5/6 |
| Attempt | 1 |
| Average Time | 1m 34s/question |

---

## Solutions Architect Associate Notes

### Design principle: least privilege

Grant only the permissions required for each role, and nothing more. In this lab, the support groups got read-only policies and only the admin group could stop instances. This is a core pillar of the **Security** area of the AWS Well-Architected Framework.

### IAM key facts

- IAM is a **global** service (not tied to a Region)
- New users have **no permissions** by default (implicit deny)
- Prefer **groups** to assign permissions to users
- Groups cannot be nested and cannot be used as a principal in a policy
- Use **roles** with temporary credentials for applications, AWS services, and cross-account access
- Protect the **root user**: enable MFA and avoid using it for daily tasks
- Enable **MFA** for privileged users

### Policy types

| Policy type | Purpose |
|---|---|
| Identity-based | Attached to users, groups, or roles |
| Resource-based | Attached to a resource (e.g. S3 bucket policy) |
| Permissions boundary | Sets the maximum permissions an identity can have |
| Service Control Policies (SCPs) | Set the maximum permissions for accounts in AWS Organizations |
| Session policies | Limit permissions during a temporary session |

### Managed policy vs Inline policy

| Managed policy | Inline policy |
|---|---|
| Reusable, attached to many identities | Embedded in a single user, group, or role |
| AWS managed or customer managed | Always created by you |
| Central updates apply everywhere | Changes apply only to that identity |
| Recommended in most cases | Useful for strict one-to-one cases |

### Policy evaluation logic

1. Everything is **denied by default**
2. An explicit **Allow** grants access
3. An explicit **Deny** always overrides any Allow

### Users vs Roles vs Groups

| Identity | Credentials | Typical use |
|---|---|---|
| User | Long-term | A person who needs direct access |
| Group | None (a collection of users) | Assign the same permissions to many users |
| Role | Temporary (STS) | EC2, Lambda, cross-account, federation |

### Related services to know

- **AWS Organizations and SCPs:** govern permissions across multiple accounts
- **IAM Identity Center:** centralized single sign-on for workforce access
- **IAM Access Analyzer:** finds resources shared outside the account and helps refine permissions
- **AWS STS:** issues temporary credentials