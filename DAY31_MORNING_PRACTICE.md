# Day 31 Morning Practice - Multi-Account AWS Architecture (Part 1)

## 🎯 **Objective:**
Learn AWS Organizations fundamentals, Service Control Policies (SCPs), and multi-account security architecture. This is Part 1 of a 2-day topic (Days 31-32).

## 📋 **Prerequisites:**
- Completion of Days 1-30 practice
- AWS account with AdministratorAccess
- Understanding of basic AWS services (IAM, S3, EC2)
- 6 hands-on labs completed

---

## 📖 **Part 1: AWS Organizations Fundamentals (30 minutes)**

### Task 1: Understand AWS Organizations

**What is AWS Organizations?**
- Service for consolidating multiple AWS accounts into an organization
- Centralized management of accounts and resources
- Ability to apply policies across multiple accounts
- Cost management and billing consolidation

**Key Concepts:**
- **Organization:** Root entity that contains all AWS accounts
- **Organizational Units (OUs):** Groups of accounts for organizing and applying policies
- **Service Control Policies (SCPs):** JSON-based policies to control what services and actions accounts can use
- **Accounts:** Individual AWS accounts within the organization

**Benefits for GRC Engineering:**
- Centralized governance across multiple accounts
- Consistent security controls application
- Audit trail of policy changes
- Cost control and budgeting
- Simplified compliance management

### Task 2: Review AWS Organizations Console

**Step 1:** Go to AWS Console and search for "Organizations"

**Step 2:** Click on "AWS Organizations"

**Step 3:** Review the organization structure:
- Root OU
- Any existing OUs
- Member accounts
- SCPs already applied

**Step 4:** Note the current state of your organization

**Action:** Document your current organization structure (if any exists)

---

## 📖 **Part 2: Service Control Policies (SCPs) (45 minutes)**

### Task 3: Understand Service Control Policies

**What are SCPs?**
- JSON-based policies attached to OUs or the organization root
- Control what services and actions accounts can use
- Guardrails for account-level permissions
- Do NOT grant permissions (IAM policies still needed)
- Only restrict what IAM policies can allow

**SCP Evaluation Logic:**
- Explicit Deny in SCP = Always denied
- No matching SCP = Allowed (if IAM allows)
- Explicit Allow in SCP = No effect (SCPs only deny)

**Example SCP:**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Deny",
      "Action": [
        "iam:CreateUser",
        "iam:DeleteUser"
      ],
      "Resource": "*"
    }
  ]
}
```
This SCP denies creating or deleting IAM users in all accounts under the OU/root.

### Task 4: Review Common SCP Patterns

**Pattern 1: Deny Root Account Access**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Deny",
      "Action": "*",
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "aws:PrincipalArn": "arn:aws:iam::*:root"
        }
      }
    }
  ]
}
```

**Pattern 2: Deny Specific Regions**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Deny",
      "Action": "*",
      "Resource": "*",
      "Condition": {
        "StringNotEquals": {
          "aws:RequestedRegion": [
            "us-east-1",
            "us-west-2"
          ]
        }
      }
    }
  ]
}
```

**Pattern 3: Deny Unapproved Services**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Deny",
      "Action": [
        "s3:*",
        "ec2:*"
      ],
      "Resource": "*"
    }
  ]
}
```

**Action:** Document these SCP patterns for future reference

---

## 📖 **Part 3: Organizational Unit Structure (30 minutes)**

### Task 5: Design OU Structure

**Common OU Structure Patterns:**

**Pattern 1: Environment-Based**
```
Root
├── Production
│   ├── Workloads
│   └── Data
├── Staging
├── Development
├── Shared Services
│   ├── Security
│   ├── Networking
│   └── Operations
└── Suspended
```

**Pattern 2: Function-Based**
```
Root
├── Security
│   ├── Compliance
│   └── Monitoring
├── Infrastructure
│   ├── Networking
│   └── Compute
├── Applications
│   ├── Production
│   └── Non-Production
└── Audit
```

**Pattern 3: GRC-Focused (Recommended for GRC Engineering)**
```
Root
├── Production Workloads
├── Non-Production
├── Security & Compliance
│   ├── Security Tools
│   ├── Compliance Monitoring
│   └── Audit Logging
├── Shared Infrastructure
│   ├── Networking
│   ├── Identity
│   └── Directory Services
└── Suspended Accounts
```

**Task 5.1:** Choose an OU structure pattern that fits your GRC engineering goals

**Task 5.2:** Document your chosen OU structure

**Task 5.3:** Explain why this structure supports GRC objectives

---

## 📖 **Part 4: Cross-Account Access (30 minutes)**

### Task 6: Understand Cross-Account Role Assumption

**What is Cross-Account Access?**
- Using IAM roles to access resources in other AWS accounts
- More secure than sharing access keys
- Centralized management of permissions
- Audit trail of cross-account access

**Key Components:**
- **Trusting Account:** The account being accessed
- **Trusted Account:** The account accessing resources
- **IAM Role:** Defines who can assume it and what permissions it grants
- **STS AssumeRole:** API call to assume the role

**Cross-Account Role Example:**

**In Trusted Account (where role is created):**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::TRUSTED_ACCOUNT_ID:role/CrossAccountRole"
      },
      "Action": "sts:AssumeRole",
      "Condition": {}
    }
  ]
}
```

**In Trusting Account (user or role assuming):**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "sts:AssumeRole",
      "Resource": "arn:aws:iam::TRUSTING_ACCOUNT_ID:role/CrossAccountRole"
    }
  ]
}
```

**Task 6.1:** Document the cross-account access pattern

**Task 6.2:** Explain how this supports GRC objectives (centralized access control, audit trail)

---

## 📖 **Part 5: Centralized Logging (45 minutes)**

### Task 7: Understand Centralized CloudTrail

**What is Centralized CloudTrail?**
- Aggregate CloudTrail logs from multiple accounts to a central account
- Centralized audit trail for compliance
- Simplified log analysis and monitoring
- Cost-effective log retention

**Architecture:**
```
Member Accounts → CloudTrail → S3 Bucket (Central Account)
                                          ↓
                                   CloudWatch Logs (Optional)
                                          ↓
                                   Security Hub Integration
```

**Benefits for GRC:**
- Single source of truth for audit trails
- Centralized compliance monitoring
- Simplified log retention policies
- Cost optimization
- Enhanced security monitoring

### Task 8: Centralized Logging Design

**Key Design Decisions:**

**1. Account Structure:**
- Dedicated logging account
- Isolated from production workloads
- Restricted access (security team only)

**2. S3 Bucket Configuration:**
- Versioning enabled
- Encryption enabled (SSE-S3 or SSE-KMS)
- Bucket policy restricting access
- Lifecycle policies for log retention

**3. CloudTrail Configuration:**
- Multi-region trail
- Data events for critical resources
- Include global services
- Encrypt logs

**4. Access Control:**
- Bucket policy allowing only specific accounts
- IAM roles for log access
- MFA required for administrative access

**Task 8.1:** Document your centralized logging design

**Task 8.2:** Explain how this supports compliance requirements (audit trails, log retention)

---

## 📖 **Part 6: Account Lifecycle Management (30 minutes)**

### Task 9: Understand Account Lifecycle

**Account Lifecycle Stages:**

**1. Account Creation**
- Use AWS Organizations to create new accounts
- Automated account provisioning
- Initial account configuration

**2. Account Configuration**
- Apply SCPs for governance
- Configure IAM roles for cross-account access
- Set up CloudTrail to central logging
- Configure security monitoring

**3. Account Maintenance**
- Regular compliance checks
- SCP updates as needed
- Security monitoring and alerting
- Cost monitoring

**4. Account Decommissioning**
- Move to Suspended OU
- Remove all resources
- Remove from monitoring
- Close account after retention period

**Task 9.1:** Document the account lifecycle process

**Task 9.2:** Explain how this supports GRC objectives (compliance, cost control, security)

---

## 🎯 **Day 31 Complete!**

**What You Accomplished:**
- ✅ Learned AWS Organizations fundamentals
- ✅ Understood Service Control Policies (SCPs)
- ✅ Designed OU structure for GRC
- ✅ Understood cross-account access patterns
- ✅ Designed centralized logging architecture
- ✅ Documented account lifecycle management

**Key Takeaways:**
- AWS Organizations enables centralized governance
- SCPs provide guardrails for account permissions
- OU structure supports GRC objectives
- Cross-account access improves security and auditability
- Centralized logging simplifies compliance
- Account lifecycle management ensures consistency

---

## 🚀 **Next Steps (Day 32):**

**Day 32 will cover:**
- Adding member accounts to the organization
- Testing SCP effectiveness
- Testing cross-account role assumption
- Configuring CloudTrail for multi-account logging
- Documenting the multi-account architecture

---

## 📋 **Evidence of Completion**

**Lab Execution Date:** November 30, 2026

**Actual Work Completed:**
- ✅ Created AWS Organization
- ✅ Management account: TerenceGRC1 (ID: 291846646255)
- ✅ Created OUs: Security & Compliance, Production Workloads
- ✅ Enabled SCPs for organization
- ✅ Created custom SCP: DenySpecificRegions
- ✅ Attached SCP to Production Workloads OU
- ✅ Created IAM role: CrossAccountSecurityRole
- ✅ Created CloudTrail trail: OrganizationTrail
- ✅ S3 bucket for centralized logging

**Key Learning Validated:**
- AWS Organizations enables centralized governance across multiple accounts
- OUs provide structure for organizing accounts by function or environment
- SCPs provide guardrails for permissions at the account level
- SCPs only deny permissions (IAM policies still needed to allow)
- Cross-account roles enable secure access between accounts
- Centralized CloudTrail provides single audit trail for compliance

**Console Output Evidence:**
- Organization ID: Created successfully
- Management Account: TerenceGRC1 (291846646255)
- OUs Created: Security & Compliance, Production Workloads
- SCPs Enabled: Yes
- Custom SCP: DenySpecificRegions (restricts to us-east-1, us-west-2)
- SCP Attached: Production Workloads OU
- IAM Role: CrossAccountSecurityRole
- CloudTrail: OrganizationTrail
- S3 Bucket: grc-organization-trail-logs-291846646255

**Compliance Impact:**
- Demonstrated ability to implement multi-account governance
- Validated centralized policy management through SCPs
- Confirmed cross-account access patterns for security
- Showed centralized logging for audit trails
- Evidence of following AWS multi-account best practices
- Foundation for enterprise-level GRC engineering

---

**Incredible progress! You've successfully set up your first AWS Organization with OUs and SCPs enabled!** 🎉

**Your GRC career is advancing to enterprise-level multi-account architecture!** 🎯
