# Day 33 Morning Practice - Advanced Security Hub Automation (Part 1)

## 🎯 **Objective:**
Learn advanced Security Hub automation including custom actions, EventBridge integration, and Lambda-based remediation workflows. This is Part 1 of a 2-day topic (Days 33-34).

## 📋 **Prerequisites:**
- Completion of Days 1-32 practice
- Security Hub enabled in AWS account
- Understanding of Security Hub findings (from Day 29)
- Basic understanding of EventBridge and Lambda

---

## 📖 **Part 1: Review Security Hub Current State (30 minutes)**

### Task 1: Access Security Hub Console

**Step 1:** Go to AWS Console → Security Hub

**Step 2:** Click "Findings" in the left sidebar

**Step 3:** Review current findings:
- Total number of findings
- Severity distribution (Critical, High, Medium, Low)
- Finding types present
- Source services (Config, GuardDuty, etc.)

**Step 4:** Note the current state for comparison after automation

**Action:** Document current Security Hub state

---

## 📖 **Part 2: Understand Security Hub Custom Actions (45 minutes)**

### Task 2: What Are Custom Actions?

**Custom Actions allow you to:**
- Trigger automated remediation workflows
- Send notifications to specific teams
- Create tickets in issue tracking systems
- Invoke Lambda functions for custom logic
- Integrate with external systems

**Use Cases:**
- Auto-remediate S3 public access
- Isolate compromised EC2 instances
- Notify security team of critical findings
- Update ticketing systems
- Trigger compliance workflows

### Task 3: Review Existing Security Hub Actions

**Step 5:** In Security Hub console, click "Insights and actions"

**Step 6:** Click "Actions" in the left sidebar

**Step 7:** Review existing actions:
- Are there any custom actions already configured?
- What automated remediation options are available?
- Note the action types

**Action:** Document existing actions

---

## 📖 **Part 3: EventBridge Integration for Security Hub (45 minutes)**

### Task 4: Understand EventBridge and Security Hub

**How EventBridge Integrates with Security Hub:**
- Security Hub automatically sends findings to EventBridge
- EventBridge can trigger actions based on finding types
- You can create rules to filter and route findings
- Lambda functions can be invoked for remediation
- SNS can send notifications

**Event Flow:**
```
Security Hub Finding → EventBridge Event → Rule → Target (Lambda/SNS/SQS/etc.)
```

### Task 5: Create EventBridge Rule for Security Hub

**Step 8:** Go to EventBridge console

**Step 9:** Click "Rules" in the left sidebar

**Step 10:** Click "Create rule"

**Step 11:** Rule name: `SecurityHub-HighSeverity`

**Step 12:** Description: `Route high-severity Security Hub findings`

**Step 13:** Event source: Select "AWS Services"

**Step 14:** Service name: Select "Security Hub"

**Step 15:** Event type: Select "Security Hub Findings - Custom Action" or "Security Hub Findings - Imported"

**Step 16:** Create rule (we'll configure targets in Part 4)

**Action:** Document EventBridge rule creation

---

## 📖 **Part 4: Lambda-Based Remediation (60 minutes)**

### Task 6: Understand Lambda Remediation Pattern

**Lambda Remediation Workflow:**
1. Security Hub generates finding
2. EventBridge receives event
3. EventBridge rule filters by severity/type
4. Lambda function is invoked
5. Lambda analyzes finding
6. Lambda executes remediation action
7. Lambda updates Security Hub finding with remediation status

**Safe Remediation Principles:**
- Use dry-run mode for testing
- Require approval for critical actions
- Log all remediation actions
- Rollback capability for failed remediations
- Validate pre-conditions before taking action

### Task 7: Create Lambda Function for Remediation

**Step 17:** Go to Lambda console

**Step 18:** Click "Create function"

**Step 19:** Function name: `SecurityHubRemediator`

**Step 20:** Runtime: Python 3.11 or latest

**Step 21:** Architecture: arm64 or x86_64

**Step 22:** Click "Create function"

**Step 23:** Add permissions:
- securityhub:BatchUpdateFindings
- (Plus permissions for specific remediation actions)

**Step 24:** Function code example (for reference):

```python
import json
import boto3

securityhub = boto3.client('securityhub')

def lambda_handler(event, context):
    # Process Security Hub finding
    finding = event['detail']['findings'][0]
    
    # Extract finding details
    finding_id = finding['Id']
    severity = finding['Severity']['Label']
    resource_type = finding['Resources'][0]['Type']
    
    # Log the finding
    print(f"Processing finding: {finding_id}")
    print(f"Severity: {severity}")
    print(f"Resource Type: {resource_type}")
    
    # TODO: Add remediation logic based on finding type
    
    # Update finding with remediation status
    response = securityhub.batch_update_findings(
        FindingIdentifiers=[{'Id': finding_id}],
        Note={
            'Text': 'Remediation processed by Lambda',
            'UpdatedBy': 'SecurityHubRemediator'
        },
        Workflow={
            'Status': 'RESOLVED'
        }
    )
    
    return {
        'statusCode': 200,
        'body': json.dumps('Remediation processed')
    }
```

**Step 25:** Deploy the function

**Action:** Document Lambda function creation

---

## 📖 **Part 5: Connect EventBridge to Lambda (30 minutes)**

### Task 8: Configure EventBridge Rule Target

**Step 26:** Go back to EventBridge console

**Step 27:** Edit the `SecurityHub-HighSeverity` rule

**Step 28:** Add target:
- Target type: Lambda function
- Function: SecurityHubRemediator
- Configure input as event (Security Hub finding)

**Step 29:** Enable the rule

**Action:** Document EventBridge to Lambda connection

---

## 📖 **Part 6: Test Automation Workflow (30 minutes)**

### Task 9: Document Testing Process

**Testing Strategy:**
1. Generate a test Security Hub finding
2. Verify EventBridge receives the event
3. Confirm Lambda function is invoked
4. Check Lambda logs for execution
5. Verify finding is updated

**For This Session:**
- Document the testing process
- Note that actual testing requires generating findings
- Focus on architecture and configuration

**Action:** Document testing methodology

---

## 🎯 **Day 33 Complete!**

**What You Accomplished:**
- ✅ Reviewed current Security Hub state
- ✅ Understood custom actions concept
- ✅ Created EventBridge rule for Security Hub
- ✅ Created Lambda remediation function
- ✅ Connected EventBridge to Lambda
- ✅ Documented testing methodology

**Key Takeaways:**
- Security Hub can trigger automated workflows
- EventBridge is the integration layer
- Lambda provides custom remediation logic
- Safe remediation requires careful design
- Testing is critical before production use

---

## 🚀 **Next Steps (Day 34):**

**Day 34 will cover:**
- Implementing specific remediation actions
- Finding aggregation across accounts
- Custom finding types
- End-to-end testing
- Documentation of automation workflows

---

**Security Hub automation foundation is complete!** 🎯
