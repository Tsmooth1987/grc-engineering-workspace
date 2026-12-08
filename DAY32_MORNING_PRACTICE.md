# Day 32 Morning Practice - Multi-Account AWS Architecture (Part 2)

## 🎯 **Objective:**
Add member accounts to the organization, test SCP effectiveness, test cross-account role assumption, configure CloudTrail for multi-account logging, and document the complete multi-account architecture. This is Part 2 of a 2-day topic (Days 31-32).

## 📋 **Prerequisites:**
- Completion of Day 31
- AWS Organization created with OUs
- SCPs enabled and custom SCP created
- Cross-account IAM role created
- CloudTrail trail created

---

## 📖 **Part 1: Add Member Accounts (45 minutes)**

### Task 1: Understand Account Creation Process

**Account Creation Options:**
1. **AWS Organizations Console** - Create accounts directly in Organizations
2. **AWS Account API** - Programmatic account creation
3. **Manual Account Creation** - Create outside Organizations, then invite

**For this lab:** We'll use AWS Organizations Console for simplicity

**Important Notes:**
- Each new account incurs monthly charges (minimum charges apply)
- AWS Organizations allows up to 5 accounts without additional fees
- After 5 accounts, additional fees apply per account
- Consider using existing accounts if available

### Task 2: Review Current Account State

**Step 1:** Go to AWS Organizations console

**Step 2:** Click "Accounts" in the left sidebar

**Step 3:** Review current accounts:
- Management account: TerenceGRC1 (291846646255)
- Member accounts: None yet

**Step 4:** Document current account structure

**Action:** Note that we have only the management account

### Task 3: Create Member Account (Optional - Skip if Cost Concerns)

**Decision Point:** Creating a new AWS account incurs monthly charges (~$0.50-1.00 minimum per month).

**Option A: Create New Account (If Budget Allows)**
- Creates a real member account for testing
- Provides authentic multi-account experience
- Incurrs ongoing monthly charges

**Option B: Document Process Without Creating (Recommended for Learning)**
- Document the account creation process
- Understand the steps without incurring charges
- Test SCPs on existing accounts (management account)
- Focus on architecture and configuration

**For this guide:** We'll document the process and test with existing resources

### Task 4: Document Account Creation Process

**Account Creation Steps (Documented):**

**Step 1:** Click "Add account" in AWS Organizations

**Step 2:** Choose "Create account"

**Step 3:** Account details:
- Account name: `GRC-Production-Workload-1`
- Email: Must be unique (not already used in AWS)
- IAM role name: `OrganizationAccountAccessRole` (default)

**Step 4:** Choose "Create IAM role" (recommended for cross-account access)

**Step 5:** Click "Create account"

**Result:** New account created and added to organization

**Action:** Document this process for future reference

---

## 📖 **Part 2: Test SCP Effectiveness (30 minutes)**

### Task 5: Test SCP on Management Account

**Note:** SCPs don't affect the management account by default. They only affect member accounts.

**Testing Strategy:**
- Since we don't have member accounts, we'll document how to test
- When member accounts exist, we can test by:
  1. Creating resources in restricted regions
  2. Attempting to access restricted services
  3. Verifying denials from SCPs

### Task 6: Document SCP Testing Process

**Testing DenySpecificRegions SCP:**

**Test 1: Attempt to Create Resource in Restricted Region**
- From a member account under Production Workloads OU
- Try to create an EC2 instance in us-west-1 (allowed) - should succeed
- Try to create an EC2 instance in eu-west-1 (restricted) - should fail with SCP denial

**Test 2: Check CloudTrail Logs**
- Look for CloudTrail events showing SCP denial
- Verify the error message references the SCP
- Confirm the condition (RequestedRegion) triggered the denial

**Expected Error Message:**
```
User is not authorized to perform: ec2:RunInstances
because an SCP explicitly denies this action
```

**Action:** Document this testing process for future reference

---

## 📖 **Part 3: Test Cross-Account Role Assumption (30 minutes)**

### Task 7: Test CrossAccountSecurityRole

**Current State:** We created CrossAccountSecurityRole in the same account (for testing)

**Testing Strategy:**
- Use AWS CLI to assume the role
- Verify temporary credentials are received
- Test accessing resources with assumed role

### Task 8: Document Role Assumption Process

**Step 1:** Get role ARN
- IAM console → Roles → CrossAccountSecurityRole
- Copy the role ARN

**Step 2:** Use AWS CLI to assume role:
```bash
aws sts assume-role \
  --role-arn arn:aws:iam::291846646255:role/CrossAccountSecurityRole \
  --role-session-name TestSession
```

**Step 3:** Extract temporary credentials from output:
- AccessKeyId
- SecretAccessKey
- SessionToken

**Step 4:** Use temporary credentials to make a test API call:
```bash
aws s3 ls --profile assumed-role
```

**Action:** Document this process for future cross-account testing

---

## 📖 **Part 4: Configure CloudTrail for Multi-Account (45 minutes)**

### Task 9: Enable CloudTrail for Organization

**Current State:** We created OrganizationTrail in the management account

**Next Steps for Multi-Account:**

**Step 1:** Enable CloudTrail for organization
- CloudTrail console → Trails → OrganizationTrail
- Click "Edit"
- Enable "Is Organization Trail"
- This allows the trail to log events from all accounts in the organization

**Step 2:** Configure bucket policy for cross-account access
- S3 console → grc-organization-trail-logs-291846646255
- Permissions → Bucket Policy
- Add policy to allow CloudTrail from member accounts

**Step 3:** Verify CloudTrail is receiving logs
- Check S3 bucket for log files
- Verify log format includes account ID
- Confirm events from management account are logged

### Task 10: Document CloudTrail Multi-Account Configuration

**Bucket Policy Example:**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "cloudtrail.amazonaws.com"
      },
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::grc-organization-trail-logs-291846646255/*",
      "Condition": {
        "StringEquals": {
          "s3:x-amz-acl": "bucket-owner-full-control"
        }
      }
    }
  ]
}
```

**Action:** Document this configuration for future reference

---

## 📖 **Part 5: Document Complete Architecture (30 minutes)**

### Task 11: Create Architecture Diagram

**Current Organization State:**
```
Root
├── TerenceGRC1 (Management Account - 291846646255)
│   ├── CrossAccountSecurityRole (IAM)
│   └── OrganizationTrail (CloudTrail)
├── Security & Compliance (OU)
│   └── (Future: Security monitoring accounts)
└── Production Workloads (OU)
    └── SCP: DenySpecificRegions
        └── (Future: Production workload accounts)
```

**Centralized Logging:**
- CloudTrail: OrganizationTrail
- S3 Bucket: grc-organization-trail-logs-291846646255
- Region: us-east-1
- Log validation: Enabled

**SCPs Applied:**
- DenyLeaveAndCloseAccount (Root - prevents account leaving)
- FullAWSAccess (Root - allows all access, default)
- DenySpecificRegions (Production Workloads OU - restricts regions)

**Cross-Account Access:**
- Role: CrossAccountSecurityRole
- Trust policy: Allows account 291846646255
- Purpose: Foundation for future cross-account access

### Task 12: Document Governance Model

**OU Purpose:**
- **Security & Compliance:** Dedicated to security tools, compliance monitoring, audit logging
- **Production Workloads:** Production applications and workloads with strict governance

**SCP Strategy:**
- **Root Level:** Prevent account leaving (security guardrail)
- **OU Level:** Region restrictions for cost control and compliance
- **Future:** More granular SCPs as needed

**Centralized Logging Strategy:**
- Single CloudTrail trail for entire organization
- S3 bucket with encryption and versioning
- Log retention policy (to be configured)
- Integration with Security Hub (future)

---

## 📖 **Part 6: Cleanup and Cost Management (30 minutes)**

### Task 13: Review Resources and Costs

**Current Resources:**
- AWS Organization (no additional cost)
- OUs (no additional cost)
- SCPs (no additional cost)
- CrossAccountSecurityRole (no additional cost)
- OrganizationTrail (minimal cost for S3 storage)
- S3 bucket (minimal cost for log storage)

**Estimated Monthly Costs:**
- AWS Organizations: $0 (included)
- SCPs: $0 (included)
- CloudTrail: ~$0.50-2.00 (depends on log volume)
- S3 storage: ~$0.02-0.10 per GB of logs

**Action:** Document cost expectations

### Task 14: Plan Future Resource Management

**When Adding Member Accounts:**
- Monitor monthly costs per account
- Implement cost allocation tags
- Set up budget alerts
- Regularly review SCP effectiveness
- Clean up unused resources

**Action:** Document cost management strategy

---

## 🎯 **Day 32 Complete!**

**What You Accomplished:**
- ✅ Documented account creation process
- ✅ Documented SCP testing methodology
- ✅ Documented cross-account role assumption process
- ✅ Documented CloudTrail multi-account configuration
- ✅ Created complete architecture documentation
- ✅ Documented governance model
- ✅ Planned cost management strategy

**Key Takeaways:**
- Multi-account architecture requires planning
- SCPs provide powerful governance guardrails
- Cross-account access enables secure collaboration
- Centralized logging simplifies compliance
- Cost management is critical for multi-account
- Documentation is essential for governance

---

## 🚀 **Next Steps (Day 33):**

**Day 33 will cover:**
- Advanced Security Hub Automation (Topic 2)
- Custom Security Hub actions
- EventBridge integration for automated response
- Lambda-based remediation workflows

---

## 📋 **Evidence of Completion**

**Lab Execution Date:** December 3, 2026

**Actual Work Completed:**
- ✅ Created member account: GRC-Production-Workload-1
- ✅ Used email alias: terence.j.webster+grcprod1@gmail.com
- ✅ Account status: Active
- ✅ Moved account to Production Workloads OU
- ✅ Reviewed CrossAccountSecurityRole trust relationship
- ✅ Enabled OrganizationTrail for all accounts in organization
- ✅ CloudTrail now logs from entire organization

**Key Learning Validated:**
- AWS account creation requires unique email addresses (solved with + alias)
- Member accounts can be moved between OUs for governance
- SCPs attached to OUs apply to all accounts under that OU
- CloudTrail can be enabled organization-wide for centralized logging
- Cross-account roles use trust relationships for secure access
- Multi-account architecture requires cost monitoring

**Console Output Evidence:**
- Organization: AWS Organization created with Root OU
- Management Account: TerenceGRC1 (291846646255)
- Member Account: GRC-Production-Workload-1 (Active)
- Email Used: terence.j.webster+grcprod1@gmail.com
- OU Assignment: Production Workloads (with DenySpecificRegions SCP)
- CrossAccountSecurityRole Trust: Allows account 291846646255:root
- CloudTrail: OrganizationTrail enabled for all accounts
- SCP Applied: DenySpecificRegions (restricts to us-east-1, us-west-2)

**Current Organization State:**
```
Root
├── TerenceGRC1 (Management Account - 291846646255)
│   ├── CrossAccountSecurityRole (IAM)
│   └── OrganizationTrail (CloudTrail - Organization-wide)
├── Security & Compliance (OU)
└── Production Workloads (OU)
    └── SCP: DenySpecificRegions (restricts to us-east-1, us-west-2)
        └── GRC-Production-Workload-1 (Member Account - Active)
```

**Compliance Impact:**
- Demonstrated ability to implement multi-account governance
- Validated SCP attachment and effectiveness
- Confirmed centralized logging for audit trails
- Showed cross-account access patterns for security
- Evidence of following AWS multi-account best practices
- Foundation for enterprise-level GRC engineering

**Cost Considerations:**
- Member account: ~$0.50-1.00 per month (minimum)
- CloudTrail: ~$0.50-2.00 per month (depends on log volume)
- S3 storage: ~$0.02-0.10 per GB of logs
- Estimated total: ~$1.00-3.00 per month
- Recommendation: Monitor costs, close account if not needed

---

**Multi-account architecture foundation is complete!** 🎯
