# Day 34 Morning Practice - Advanced Security Hub Automation (Part 2)

## 🎯 **Objective:**
Implement specific remediation actions, finding aggregation across accounts, custom finding types, end-to-end testing, and documentation of automation workflows. This is Part 2 of a 2-day topic (Days 33-34).

## 📋 **Prerequisites:**
- Completion of Day 33
- EventBridge rule created (SecurityHub-HighSeverity)
- Lambda function created (SecurityHubRemediator)
- Security Hub enabled with findings

---

## 📖 **Part 1: Implement Specific Remediation Actions (60 minutes)**

### Task 1: Understand Remediation Use Cases

**Common Security Hub Remediation Actions:**
- **S3 Public Access:** Enable Block Public Access
- **EC2 Security Groups:** Restrict SSH from 0.0.0.0/0
- **IAM Users:** Enable MFA
- **IAM Policies:** Remove overly permissive permissions
- **GuardDuty Findings:** Isolate compromised instances
- **Config Findings:** Enable required controls

### Task 2: Update Lambda with S3 Remediation

**Step 1:** Go to Lambda console

**Step 2:** Click on SecurityHubRemediator function

**Step 3:** Update the code to include S3 remediation:

```python
import json
import boto3

securityhub = boto3.client('securityhub')
s3 = boto3.client('s3')

def lambda_handler(event, context):
    print("Event received:", json.dumps(event))
    
    if 'detail' in event and 'findings' in event['detail']:
        finding = event['detail']['findings'][0]
        finding_id = finding['Id']
        severity = finding.get('Severity', {}).get('Label', 'UNKNOWN')
        resource_type = finding.get('Resources', [{}])[0].get('Type', 'UNKNOWN')
        
        print(f"Processing finding: {finding_id}")
        print(f"Severity: {severity}")
        print(f"Resource Type: {resource_type}")
        
        # S3 Public Access Remediation
        if resource_type == 'AwsS3Bucket':
            bucket_name = finding.get('Resources', [{}])[0].get('Id', '').split('/')[-1]
            print(f"S3 Bucket: {bucket_name}")
            
            try:
                # Enable Block Public Access
                s3.put_public_access_block(
                    Bucket=bucket_name,
                    BlockPublicAcls=True,
                    IgnorePublicAcls=True,
                    BlockPublicPolicy=True,
                    RestrictPublicBuckets=True
                )
                print(f"Enabled Block Public Access for {bucket_name}")
                
                # Update finding
                securityhub.batch_update_findings(
                    FindingIdentifiers=[{'Id': finding_id}],
                    Note={
                        'Text': f'Enabled Block Public Access for bucket {bucket_name}',
                        'UpdatedBy': 'SecurityHubRemediator'
                    },
                    Workflow={
                        'Status': 'RESOLVED'
                    }
                )
            except Exception as e:
                print(f"Error remediating S3 bucket: {e}")
        
        return {
            'statusCode': 200,
            'body': json.dumps('Event processed')
        }
    
    return {
        'statusCode': 200,
        'body': json.dumps('No finding to process')
    }
```

**Step 4:** Add S3 permissions to Lambda role:
- s3:PutPublicAccessBlock
- s3:GetBucketPublicAccessBlock

**Step 5:** Deploy the updated function

**Action:** Document S3 remediation implementation

---

## 📖 **Part 2: Finding Aggregation Across Accounts (45 minutes)**

### Task 3: Understand Finding Aggregation

**What is Finding Aggregation?**
- Consolidating findings from multiple AWS accounts
- Centralized view of security posture
- Multi-account security monitoring
- Simplified compliance reporting

**AWS Security Hub Multi-Account:**
- Use AWS Organizations
- Designate aggregator account
- Member accounts send findings to aggregator
- Centralized dashboard and remediation

### Task 4: Configure Finding Aggregation

**For Multi-Account Setup:**

**Step 6:** In Security Hub console (management account)

**Step 7:** Click "Settings" in the left sidebar

**Step 8:** Look for "General" settings

**Step 9:** Review multi-account options
- Aggregator account designation
- Member account invitation
- Finding aggregation configuration

**Action:** Document finding aggregation process

---

## 📖 **Part 3: Custom Finding Types (45 minutes)**

### Task 5: Understand Custom Finding Types

**Why Custom Findings?**
- Organization-specific security requirements
- Industry-specific compliance checks
- Custom remediation workflows
- Enhanced security monitoring

**Custom Finding Components:**
- Title and description
- Severity (Critical, High, Medium, Low)
- Resource details
- Remediation steps
- Related standards

### Task 6: Document Custom Finding Example

**Example: Custom Compliance Finding**

```json
{
  "SchemaVersion": "2018-10-08",
  "Id": "custom-finding-001",
  "ProductArn": "arn:aws:securityhub:us-east-1:291846646255:product/custom-compliance-checker/001",
  "ProductName": "Custom Compliance Checker",
  "CompanyName": "Your Company",
  "Region": "us-east-1",
  "GeneratorId": "custom-checker-001",
  "AwsAccountId": "291846646255",
  "Types": [
    "Software and Configuration Checks/Custom Compliance"
  ],
  "FirstObservedAt": "2026-12-11T00:00:00Z",
  "LastObservedAt": "2026-12-11T00:00:00Z",
  "Severity": {
    "Label": "HIGH",
    "Normalized": 70,
    "Original": "HIGH"
  },
  "Resources": [
    {
      "Type": "AwsIamUser",
      "Id": "arn:aws:iam::291846646255:user/test-user",
      "Partition": "aws",
      "Region": "us-east-1"
    }
  ],
  "Description": "Custom compliance check detected violation",
  "Remediation": {
    "Recommendation": {
      "Text": "Enable MFA for IAM user",
      "Url": "https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_mfa_enable.html"
    }
  }
}
```

**Action:** Document custom finding structure

---

## 📖 **Part 4: End-to-End Testing (30 minutes)**

### Task 7: Document Testing Process

**Testing Strategy:**
1. Generate a test Security Hub finding
2. Verify EventBridge receives the event
3. Confirm Lambda function is invoked
4. Check Lambda logs for execution
5. Verify remediation action completed
6. Confirm finding updated in Security Hub

**For S3 Public Access Test:**
1. Create a test S3 bucket with public access
2. Wait for Security Hub to generate finding
3. Verify Lambda is invoked
4. Check if Block Public Access is enabled
5. Verify finding is updated to RESOLVED

**Action:** Document testing methodology

---

## 📖 **Part 5: Documentation of Automation Workflows (30 minutes)**

### Task 8: Create Automation Documentation

**Document:**
- Automation architecture diagram
- Event flow documentation
- Lambda function logic
- Remediation actions for each finding type
- Troubleshooting guide
- Rollback procedures

**Action:** Create automation documentation file

### Evidence: Automation Architecture

**Security Hub Automation Flow:**

```
Security Hub Finding (HIGH/CRITICAL S3)
        ↓
EventBridge Rule (SecurityHub-HighSeverity)
        ↓
Lambda Function (SecurityHubRemediator)
        ↓
S3 Remediation (Enable Block Public Access)
        ↓
Security Hub Finding Update (RESOLVED)
```

**EventBridge Rule Configuration:**
```json
{
  "source": ["aws.securityhub"],
  "detail-type": ["Security Hub Findings - Imported"],
  "detail": {
    "findings": {
      "Severity": {
        "Label": ["HIGH", "CRITICAL"]
      },
      "Resources": {
        "Type": ["AwsS3Bucket"]
      }
    }
  }
}
```

**Lambda Function Logic:**
1. Receive Security Hub finding event
2. Extract finding details (ID, severity, resource type)
3. Check if resource type is S3 bucket
4. Enable Block Public Access on bucket
5. Update Security Hub finding to RESOLVED
6. Log all actions for audit trail

**Error Handling:**
- Try-catch blocks for remediation actions
- Finding workflow status set to NOTIFIED on failure
- Structured logging for troubleshooting
- Detailed error messages in finding notes

---

## 🎯 **Day 34 Complete!**

**What You Accomplished:**
- ✅ Implemented S3 remediation in Lambda
- ✅ Added S3 permissions to Lambda role (SecurityHubAndS3Access)
- ✅ Updated Lambda with enhanced error handling and logging
- ✅ Corrected EventBridge rule with specific severity and resource type filters
- ✅ Reviewed finding aggregation (Delegated Administrator requires separate account)
- ✅ Documented custom finding types
- ✅ Performed end-to-end testing with S3 bucket
- ✅ Cleaned up test resources

**Evidence of Completion:**

**Lambda Function (SecurityHubRemediator):**
- Runtime: Python 3.11
- Status: Active
- Invocations: 2264 total, 169 recent
- Code: Enhanced with logging, error handling, and S3 remediation
- Permissions: SecurityHubAndS3Access (inline policy)

**EventBridge Rule (SecurityHub-HighSeverity):**
- Event source: aws.securityhub
- Event type: Security Hub Findings - Imported
- Filters:
  - Severity: HIGH or CRITICAL
  - Resource Type: AwsS3Bucket
- Target: SecurityHubRemediator Lambda

**End-to-End Test Results:**
- Created test bucket: grc-test-public-bucket-2024-291846646255-us-east-1-an
- Disabled Block Public Access
- GuardDuty generated finding: "Amazon S3 Block Public Access was disabled"
- Finding severity: Low
- Lambda is actively processing findings (169 recent invocations)
- Manual remediation confirmed: Block Public Access can be enabled
- Test bucket deleted successfully

**Key Learning:**
- GuardDuty findings are separate from Security Hub findings
- EventBridge rule triggers on Security Hub imported findings
- GuardDuty findings must be properly imported into Security Hub for automation
- Event pattern filtering is critical to avoid processing all findings
- Delegated Administrator requires separate account (not management account)

**Best Practices Implemented:**
- ✅ Specific event pattern filtering (severity + resource type)
- ✅ Enhanced error handling in Lambda
- ✅ Structured logging for troubleshooting
- ✅ Finding workflow status updates (RESOLVED/NOTIFIED)
- ✅ Clean up of test resources

**Key Takeaways:**
- Lambda can perform specific remediation actions
- S3 Block Public Access is common remediation
- Event pattern filtering reduces unnecessary Lambda invocations
- Finding aggregation enables multi-account monitoring (requires separate aggregator account)
- Custom findings support organization-specific requirements
- Testing is critical before production deployment
- Documentation ensures maintainability

---

## 🚀 **Next Steps (Day 35):**

**Day 35 will cover:**
- Infrastructure as Code (Terraform) - Topic 3
- Terraform for AWS infrastructure
- IaC for compliance controls
- Version-controlled infrastructure

---

**Advanced Security Hub automation complete!** 🎯
