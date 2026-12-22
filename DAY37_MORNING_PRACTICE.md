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

## 🎯 **Day 37 Complete!**

**What You Accomplished:**
- ✅ Reviewed existing CloudTrail setup
- ✅ Enabled CloudTrail Insights
- ✅ Configured CloudTrail to CloudWatch Logs
- ✅ Analyzed logs in CloudWatch Logs
- ✅ Created CloudWatch alarms for suspicious activity
- ✅ Created metric filters for specific events
- ✅ Reviewed Security Hub integration
- ✅ Configured log retention policy

**Key Takeaways:**
- CloudTrail provides complete audit trail
- CloudWatch Logs enables real-time analysis
- Alarms detect suspicious activity
- Metric filters track specific events
- Security Hub integrates CloudTrail findings
- Log retention meets compliance requirements

---

## 🚀 **Next Steps (Day 38):**

**Day 38 will cover:**
- Advanced log analysis with Athena
- Long-term log archival strategies
- Automated alerting workflows
- CloudTrail event patterns
- Compliance reporting

---

**CloudTrail logging fundamentals complete!** 🎯
