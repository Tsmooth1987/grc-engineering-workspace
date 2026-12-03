# Multi-Account AWS Architecture Lab - Hands-On Practice

## 🎯 **Lab Objective:**
Set up AWS Organizations, create organizational units (OUs), implement Service Control Policies (SCPs), configure cross-account access, and establish centralized logging for enterprise-level GRC engineering.

## 📋 **Prerequisites:**
- AWS account with AdministratorAccess
- Completion of Days 1-30 practice
- Understanding of basic AWS services (IAM, S3, EC2)

---

## 📖 **Step 1: Create AWS Organization**

**Step 1.1:** Go to AWS Console → AWS Organizations

**Step 1.2:** Click "Create organization"

**Step 1.3:** Organization created with:
- Management account: TerenceGRC1 (ID: 291846646255)
- Root OU established
- No member accounts initially

**Result:** AWS Organization created successfully! ✅

---

## 📖 **Step 2: Create Organizational Units**

**Step 2.1:** Click "Organizational units" in left sidebar

**Step 2.2:** Click "Create OU"

**Step 2.3:** OU name: `Security & Compliance`

**Step 2.4:** Parent: Root

**Step 2.5:** Click "Create OU"

**Step 2.6:** Repeat for `Production Workloads` OU

**Result:** Two OUs created successfully! ✅

---

## 📖 **Step 3: Enable Service Control Policies**

**Step 3.1:** Click "Policies" → "Service control policies"

**Step 3.2:** Click "Disable service control policies" to enable

**Step 3.3:** Click "Enable SCPs"

**Step 3.4:** Review default SCPs:
- DenyLeaveAndCloseAccount (customer managed)
- FullAWSAccess (AWS managed)

**Result:** SCPs enabled successfully! ✅

---

## 📖 **Step 4: Create Custom SCP**

**Step 4.1:** Click "Create policy"

**Step 4.2:** Policy name: `DenySpecificRegions`

**Step 4.3:** Description: `Deny access to regions other than us-east-1 and us-west-2`

**Step 4.4:** Content (JSON):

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

**Step 4.5:** Click "Create policy"

**Result:** Custom SCP created successfully! ✅

---

## 📖 **Step 5: Attach SCP to OU**

**Step 5.1:** Click on "DenySpecificRegions" policy

**Step 5.2:** Click "Targets" or "Attach"

**Step 5.3:** Select "Production Workloads" OU

**Step 5.4:** Click "Attach policy"

**Result:** SCP attached to Production Workloads OU successfully! ✅

**Impact:** Any account under Production Workloads OU will be restricted to us-east-1 and us-west-2 regions only.

---

## 📖 **Step 6: Create Cross-Account IAM Role**

**Step 6.1:** Go to IAM console → Roles

**Step 6.2:** Click "Create role"

**Step 6.3:** Trusted entity: AWS account → Another AWS account

**Step 6.4:** Account ID: 291846646255 (current account for testing)

**Step 6.5:** Click "Next"

**Step 6.6:** Role name: `CrossAccountSecurityRole`

**Step 6.7:** Description: `Role for cross-account security access`

**Step 6.8:** Click "Create role"

**Result:** Cross-account role created successfully! ✅

---

## 📖 **Step 7: Set Up Centralized CloudTrail**

**Step 7.1:** Go to CloudTrail console → Trails

**Step 7.2:** Click "Create trail"

**Step 7.3:** Trail name: `OrganizationTrail`

**Step 7.4:** Storage location: Create new S3 bucket
- Bucket name: `grc-organization-trail-logs-291846646255`

**Step 7.5:** Skip KMS encryption (optional for this lab)

**Step 7.6:** Enable log file validation (recommended)

**Step 7.7:** Click "Create trail"

**Result:** CloudTrail trail created successfully! ✅

---

## 🎯 **Lab Complete!**

**What You Learned:**
- ✅ Created AWS Organization for centralized governance
- ✅ Created organizational units (OUs) for account organization
- ✅ Enabled Service Control Policies (SCPs)
- ✅ Created custom SCP for region restrictions
- ✅ Attached SCP to OU for governance
- ✅ Created cross-account IAM role
- ✅ Set up centralized CloudTrail logging

**Skills Gained:**
- AWS Organizations management
- OU structure design
- SCP creation and attachment
- Cross-account access patterns
- Centralized logging architecture
- Multi-account governance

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

**Current Organization State:**
```
Root
├── TerenceGRC1 (Management Account)
├── Security & Compliance (OU)
└── Production Workloads (OU) - SCP: DenySpecificRegions

SCPs Enabled: Yes
CloudTrail: OrganizationTrail (centralized logging)
Cross-Account Role: CrossAccountSecurityRole
```

---

**Time needed:** 2-3 hours
**Difficulty:** Advanced
**Skills:** AWS Organizations, SCPs, multi-account architecture, IAM roles, CloudTrail
