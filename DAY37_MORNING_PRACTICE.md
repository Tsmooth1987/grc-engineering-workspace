# Day 37 Morning Practice - CloudTrail Logging and Analysis Part 1

## 🎯 **Objective:**
Learn CloudTrail for API activity logging, log analysis with CloudWatch, integration with Security Hub and GuardDuty, and automated alerting on suspicious activity. This is Part 1 of a 2-day topic (Days 37-38).

## 📋 **Prerequisites:**
- AWS account with appropriate permissions
- Basic understanding of AWS services
- Completion of Day 36 (IaC)
- CloudTrail enabled (from Day 31-32 multi-account setup)

---

## 📖 **Part 1: CloudTrail Fundamentals (45 minutes)**

### Task 1: Understand CloudTrail

**What is CloudTrail?**
- AWS service for API activity logging
- Records AWS API calls
- Provides audit trail
- Enables security analysis
- Supports compliance requirements

**CloudTrail Benefits:**
- Complete audit trail of AWS API calls
- Security incident investigation
- Compliance evidence collection
- Operational troubleshooting
- Cost analysis and optimization

**CloudTrail Components:**
- **Trails:** Configuration for logging
- **Events:** API call records
- **Log files:** Stored in S3
- **Log delivery:** Automatic to S3
- **Log validation:** Integrity verification

### Task 2: Review Existing CloudTrail

**Step 1:** Go to CloudTrail console

**Step 2:** Click "Trails" in the left sidebar

**Step 3:** Review existing trails:
- OrganizationTrail (from Day 31-32)
- Trail status
- S3 bucket location
- Log file validation
- Multi-region settings

**Step 4:** Document trail configuration

**Action:** Review and document existing CloudTrail setup

---

## 📖 **Part 2: CloudTrail Event Types (30 minutes)**

### Task 3: Understand Event Types

**CloudTrail Event Types:**
- **Management Events:** Control plane operations (CreateBucket, DeleteUser)
- **Data Events:** Data plane operations (GetObject, PutObject)
- **Insights Events:** Unusual API activity patterns

**Management Events:**
- Enabled by default
- No additional cost
- Captures control plane operations
- Essential for security auditing

**Data Events:**
- Optional to enable
- Incurs additional cost
- Captures data plane operations
- Important for data access auditing

**Insights Events:**
- ML-powered anomaly detection
- Automatic pattern recognition
- Requires CloudTrail Insights enabled
- Identifies unusual API activity

### Task 4: Enable CloudTrail Insights

**Step 5:** Select OrganizationTrail

**Step 6:** Click "Edit"

**Step 7:** Look for "CloudTrail Insights" section

**Step 8:** Enable Insights for management events

**Step 9:** Save changes

**Action:** Enable CloudTrail Insights

---

## 📖 **Part 3: CloudTrail Log Analysis with CloudWatch (45 minutes)**

### Task 5: Send CloudTrail Logs to CloudWatch Logs

**Step 10:** In CloudTrail console, select OrganizationTrail

**Step 11:** Click "Edit"

**Step 12:** Look for "CloudWatch Logs" section

**Step 13:** Enable CloudWatch Logs log delivery

**Step 14:** Create or select CloudWatch Logs log group
- Log group name: `/aws/cloudtrail/organization-trail`

**Step 15:** Create IAM role for CloudTrail to CloudWatch Logs
- Role name: `CloudTrail-CloudWatch-Logs-Role`
- AWS provides default policy template

**Step 16:** Save changes

**Action:** Configure CloudTrail to send logs to CloudWatch Logs

### Task 6: Analyze Logs in CloudWatch Logs

**Step 17:** Go to CloudWatch console

**Step 18:** Click "Logs" in the left sidebar

**Step 19:** Find log group: `/aws/cloudtrail/organization-trail`

**Step 20:** Click on the log group

**Step 21:** View recent log streams

**Step 22:** Search for specific events:
- IAM user activity
- S3 bucket operations
- Security group changes

**Step 23:** Use CloudWatch Logs Insights for advanced analysis

**Action:** Analyze CloudTrail logs in CloudWatch Logs

---

## 📖 **Part 4: CloudTrail Alarms and Metrics (45 minutes)**

### Task 7: Create CloudWatch Alarms

**Step 24:** In CloudWatch console, click "Alarms"

**Step 25:** Click "Create alarm"

**Step 26:** Select metric:
- Namespace: AWS/CloudTrail
- Metric: Management Events
- Statistic: Sum
- Period: 5 minutes

**Step 27:** Set alarm conditions:
- Threshold: Greater than 100
- Evaluation periods: 1 out of 1

**Step 28:** Configure alarm actions:
- SNS topic for notifications
- Or Lambda function for automated response

**Step 29:** Alarm name: `CloudTrail-High-Activity-Alarm`

**Step 30:** Create alarm

**Action:** Create CloudWatch alarm for suspicious activity

### Task 8: Create Metric Filter for Specific Events

**Step 31:** In CloudWatch Logs, select log group

**Step 32:** Click "Create metric filter"

**Step 33:** Filter pattern for IAM changes:
```text
{ $.eventName = "*User*" && $.eventSource = "iam.amazonaws.com" }
```

**Step 34:** Metric name: `IAMUserChanges`
- Metric value: 1
- Default unit: Count

**Step 35:** Create alarm for this metric filter
- Alarm name: `IAM-User-Changes-Alarm`
- Threshold: Greater than 5 in 5 minutes

**Action:** Create metric filter and alarm for IAM changes

---

## 📖 **Part 5: CloudTrail Integration with Security Hub (30 minutes)**

### Task 9: Security Hub Integration

**Step 36:** Go to Security Hub console

**Step 37:** Click "Integrations" in the left sidebar

**Step 38:** Find CloudTrail integration

**Step 39:** Review CloudTrail findings in Security Hub
- Unauthorized API calls
- IAM policy changes
- Root account usage
- Unusual geographic access

**Step 40:** Document CloudTrail-related findings

**Action:** Review CloudTrail integration with Security Hub

---

## 📖 **Part 6: Log Retention and Archival (20 minutes)**

### Task 10: Configure Log Retention

**Step 41:** In CloudWatch Logs, select log group

**Step 42:** Click "Edit" in retention settings

**Step 43:** Set retention period:
- Compliance requirement: 90 days
- Or longer: 1 year, 5 years, or never expire

**Step 44:** Save changes

**Step 45:** Consider S3 lifecycle policy for CloudTrail logs
- Transition to Glacier after 30 days
- Delete after 7 years

**Action:** Configure log retention policy

---

## 📖 **Part 7: Actual Lab Session - CloudTrail Log Delivery Verification**

### Task 11: Verify CloudTrail Log Delivery

**Date:** December 22, 2026
**Session:** CloudTrail Logging and Analysis Part 1

**Step 46:** Confirmed OrganizationTrail is active and logging
- Trail status: Active
- Log file validation: Enabled
- Multi-region: Enabled
- S3 bucket: Configured for organization-wide logging

**Step 47:** Enabled CloudTrail Insights
- API call rate: Enabled (detects unusual write-only management API volume)
- API error rate: Enabled (detects unusual management API errors)
- Insights provides ML-powered anomaly detection for unusual API activity patterns

**Step 48:** Configured CloudTrail to CloudWatch Logs
- CloudWatch Logs log group: `/aws/cloudtrail/organization-trail`
- IAM role created: `CloudTrail-CloudWatch-Logs-Role`
- AWS provided default policy template for CloudTrail-to-CloudWatch delivery
- Saved CloudTrail configuration successfully

**Step 49:** Verified Log Delivery in CloudWatch Logs
- Located log group: `/aws/cloudtrail/organization-trail`
- Confirmed timestamped log streams were present
- Verified actual CloudTrail JSON events were arriving in CloudWatch Logs

**Step 50:** Analyzed CloudTrail Event Structure
Examined a Security Hub event:
- **eventName:** `AssumeRole` - AWS temporarily assuming a role to perform an action
- **eventSource:** `sts.amazonaws.com` - AWS Security Token Service (manages role assumptions)
- **invokedBy:** `securityhub.amazonaws.com` - Security Hub making the call
- **userIdentity:** `AWSService` - AWS service performing the action
- **eventTime:** `2026-12-22T03:54:29Z`
- **awsRegion:** `eu-north-1`
- **sourceIPAddress:** `securityhub.amazonaws.com`
- **readOnly:** `true` - Read-only management event
- **managementEvent:** `true` - Control plane operation
- **eventCategory:** `Management`

**Interpretation:** This is normal AWS service activity - Security Hub temporarily assuming its service-linked role to perform security checks and compliance assessments. Not suspicious human activity.

**Evidence:**
- CloudWatch Logs log group created and receiving events
- CloudTrail events visible in JSON format with full event details
- Events include key fields: eventName, eventSource, userIdentity, eventTime, awsRegion, sourceIPAddress, readOnly, managementEvent
- Security-related events (Security Hub role assumptions) captured for compliance monitoring

---

## 🧹 **Part 8: Cleanup - Cost Prevention**

### Task 12: Clean Up CloudWatch Logs and IAM Role

**Step 51:** Deleted CloudWatch Logs log group
- Log group: `/aws/cloudtrail/organization-trail`
- Reason: Prevent ongoing CloudWatch Logs costs (~$0.50 per GB ingested + storage fees)
- CloudTrail continues logging to S3 (minimal cost)

**Step 52:** Disabled CloudTrail CloudWatch Logs integration
- Removed CloudWatch Logs configuration from OrganizationTrail
- CloudTrail no longer attempts to send logs to deleted log group

**Step 53:** Deleted IAM role
- Role: `CloudTrail-CloudWatch-Logs-Role`
- Reason: Remove unused IAM resources for security best practices
- No direct cost, but reduces management overhead

**Cost Savings Achieved:**
- CloudWatch Logs: ~$0.50 per GB ingested + storage fees eliminated
- IAM role: No direct cost, but improved security posture
- CloudTrail: Continues logging to S3 (minimal storage cost maintained)

---

## 📖 **Part 9: EventBridge Rules for CloudTrail Monitoring**

### Task 13: Create EventBridge Rule for IAM Security Alerts

**Date:** December 22, 2026
**Session:** CloudTrail Logging and Analysis Part 2

**Rationale:** CloudWatch Alarms require CloudWatch Logs integration (which incurs costs). EventBridge provides a more cost-effective alternative for real-time CloudTrail event monitoring with SNS email alerts.

**Step 54:** Created EventBridge rule `IAM-Changes-Alert`
- Used EventBridge Advanced Builder
- Rule type: Rule with an event pattern
- Event pattern configured to capture critical IAM actions

**Event Pattern:**
```json
{
  "source": ["aws.iam"],
  "detail-type": ["AWS API Call via CloudTrail"],
  "detail": {
    "eventSource": ["iam.amazonaws.com"],
    "eventName": [
      "CreateUser",
      "DeleteUser",
      "AttachRolePolicy",
      "DetachRolePolicy",
      "PutUserPolicy",
      "DeleteUserPolicy",
      "PutRolePolicy",
      "DeleteRolePolicy",
      "AddUserToGroup",
      "RemoveUserFromGroup",
      "CreateAccessKey",
      "DeleteAccessKey",
      "UpdateAccessKey"
    ]
  }
}
```

**Event Pattern Explanation:**
- **source:** `aws.iam` - Captures IAM service events
- **detail-type:** `AWS API Call via CloudTrail` - CloudTrail API call events
- **detail.eventSource:** `iam.amazonaws.com` - IAM API calls
- **detail.eventName:** Specific critical IAM actions only (not read operations)

**Step 55:** Configured SNS target
- Target: SNS topic `GRC Alert` (existing topic from previous labs)
- IAM role automatically created: `Amazon_EventBridge_Invoke_Sns_824060203`
- Permissions: EventBridge automatically configured to send to SNS

**Step 56:** Tested EventBridge rule
- Created test IAM user: `test-user-eventbridge`
- Received email alert for `CreateUser` action
- Deleted test user: `test-user-eventbridge`
- Received email alert for `DeleteUser` action
- Both alerts delivered successfully to `GRC Alert` SNS topic

**Step 57:** Decision: Keep rule active
- EventBridge rule kept active for ongoing security monitoring
- Cost: ~$1.00 per million events (very affordable)
- Benefit: Real-time alerts for critical IAM changes
- Enables rapid response to security incidents

**Evidence:**
- EventBridge rule `IAM-Changes-Alert` created and active
- Event pattern captures critical IAM actions only (not read operations)
- SNS target `GRC Alert` successfully delivers email alerts
- Two email alerts received: CreateUser and DeleteUser
- Rule verified working with real test events

**Key Takeaways:**
- EventBridge provides real-time CloudTrail event monitoring without CloudWatch Logs costs
- Event patterns filter for specific suspicious actions (avoiding alert fatigue)
- SNS delivers email alerts for security notifications
- EventBridge rules are cost-effective (~$1.00 per million events)
- Real-time alerts enable rapid response to security incidents
- Targeting critical actions only (not read operations) reduces false positives

---

## 🎯 **Day 37 Complete!**

**What You Actually Accomplished:**

**Part 1 - CloudTrail Log Delivery Verification:**
- ✅ Reviewed existing CloudTrail setup (OrganizationTrail)
- ✅ Enabled CloudTrail Insights (API call rate + API error rate)
- ✅ Configured CloudTrail to CloudWatch Logs integration
- ✅ Created IAM role for log delivery (`CloudTrail-CloudWatch-Logs-Role`)
- ✅ Verified CloudTrail logs appearing in CloudWatch Logs
- ✅ Analyzed CloudTrail event structure (Security Hub role assumption)
- ✅ Cleaned up CloudWatch Logs and IAM role to prevent ongoing costs

**Part 2 - EventBridge Rules for CloudTrail Monitoring:**
- ✅ Created EventBridge rule `IAM-Changes-Alert`
- ✅ Configured event pattern for critical IAM actions (13 specific actions)
- ✅ Set SNS topic `GRC Alert` as target
- ✅ IAM role automatically created for EventBridge permissions
- ✅ Tested rule with CreateUser - received email alert
- ✅ Tested rule with DeleteUser - received email alert
- ✅ Rule kept active for ongoing security monitoring

**Key Takeaways:**
- CloudTrail provides complete audit trail of AWS API calls
- CloudTrail Insights provides ML-powered anomaly detection for unusual API activity
- CloudWatch Logs enables real-time log analysis and search (but incurs costs)
- CloudTrail events are structured JSON with key fields for security analysis
- AWS service activity (like Security Hub) is normal and distinguishable from human activity
- EventBridge provides cost-effective real-time CloudTrail monitoring with SNS alerts
- Event patterns filter for specific suspicious actions to avoid alert fatigue
- Cleanup is essential to prevent ongoing AWS costs
- Organization-wide CloudTrail provides visibility across all accounts

**Evidence Preserved:**
- CloudTrail OrganizationTrail configuration with Insights enabled
- CloudWatch Logs log group verified to receive events (now cleaned up)
- CloudTrail event analysis showing Security Hub service activity
- IAM role created and deleted for log delivery
- EventBridge rule `IAM-Changes-Alert` created and active
- Event pattern for critical IAM actions documented
- Two email alerts received and verified (CreateUser and DeleteUser)

**Cost Considerations:**
- CloudWatch Logs: Cleaned up to prevent ~$0.50 per GB ingested + storage fees
- EventBridge: Kept active at ~$1.00 per million events (very affordable)
- CloudTrail: Continues logging to S3 (minimal storage cost maintained)

---

## 🚀 **Next Steps (Day 38):**

**Remaining Tasks from Original Plan:**
- Review Security Hub integration with CloudTrail findings
- Configure log retention policy for S3
- Advanced log analysis with CloudWatch Logs Insights
- Long-term log archival strategies
- Automated alerting workflows
- CloudTrail event patterns for other services (S3, EC2, etc.)
- Compliance reporting

**Recommended Next Session:**
- Day 38: Advanced CloudTrail Analysis and Security Hub Integration

---

**CloudTrail logging and EventBridge monitoring complete!** 🎯
