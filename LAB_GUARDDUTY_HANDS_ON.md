# GuardDuty Hands-On Lab

## Objective
Learn Amazon GuardDuty threat detection features including:
- Viewing GuardDuty findings
- Understanding finding types and severity
- Exploring threat intelligence
- Testing threat detection (optional simulation)

## Prerequisites
- AWS account with GuardDuty enabled
- Basic understanding of AWS security services
- GuardDuty integration guide already reviewed (from previous work)

## Lab Steps

### Step 1: Access GuardDuty Console

1. Go to AWS Console → GuardDuty
2. Review the GuardDuty dashboard
3. Note the overall security posture
4. Check if GuardDuty is enabled

### Step 2: Review Findings

1. Click "Findings" in the left sidebar
2. Review the list of findings
3. Filter by severity (High, Medium, Low)
4. Click on a finding to see details
5. Note the finding type and remediation steps

### Step 3: Understand Finding Types

GuardDuty findings include:
- CryptoCurrency (crypto mining)
- Backdoor (system compromise)
- Behavior (suspicious API activity)
- IAM (credential issues)
- Network (unusual traffic)
- PenTest (penetration testing)
- Policy (policy violations)
- Trojan (malware)

### Step 4: Explore Threat Intelligence

1. Review GuardDuty's threat intelligence feeds
2. Understand how GuardDuty uses machine learning
3. Note the integration with Security Hub

### Step 5: Review GuardDuty Settings

1. Click "Settings" in the left sidebar
2. Review protected resources (S3, EKS, RDS, Lambda)
3. Check sampling configuration
4. Note filter settings

## Cleanup
No resources to clean up - GuardDuty is a managed service

## Key Learning Points
- GuardDuty provides continuous threat detection
- Findings are automatically analyzed and prioritized
- Threat intelligence from AWS and third-party sources
- Machine learning detects anomalous behavior
- Integration with Security Hub for centralized findings
- Can auto-remediate findings via EventBridge

## Alignment with AJ Yawn's GRC Engineering
- Automated threat detection
- Continuous security monitoring
- Evidence-based security findings
- Scalable threat intelligence
- Remediation automation

---

## 📋 **Evidence of Completion**

**Lab Execution Date:** November 30, 2026

**Actual Work Completed:**
- ✅ Accessed Amazon GuardDuty console
- ✅ Reviewed GuardDuty dashboard and security posture
- ✅ Reviewed active GuardDuty findings (3 findings)
- ✅ Examined finding details: Root credentials usage
- ✅ Finding details:
  - Resource type: AccessKey
  - Access key ID: ASIAUH43KNHXWGWIJOY2
  - User type: Root
  - User name: Root
  - Finding type: Root credentials used (DescribeOrganization API)
  - Severity: Low
  - Source IP: 172.13.180.149
  - Timeline: First seen 3 months ago, last seen 10 minutes ago
- ✅ Reviewed GuardDuty settings
- ✅ Confirmed AI-powered investigation enabled
- ✅ Reviewed Detector ID: 98ce7fac727160e00f1870b309f72699
- ✅ Reviewed service role configuration
- ✅ Reviewed findings export options (EventBridge, S3)
- ✅ Reviewed sample findings capability
- ✅ Reviewed suspend/disable options

**Key Learning Validated:**
- GuardDuty provides continuous threat detection for AWS accounts
- Findings are automatically generated and prioritized by severity
- Root credential usage is flagged for security awareness
- AI-powered investigation helps analyze findings automatically
- Findings are automatically sent to EventBridge for automation
- Can export findings to S3 for long-term storage and evidence
- Sample findings available for testing and understanding finding types
- GuardDuty can be suspended or disabled if needed

**Console Output Evidence:**
- Detector ID: 98ce7fac727160e00f1870b309f72699
- Active Findings: 3
- Finding Example: "The API DescribeOrganization was invoked using root credentials from IP address 172.13.180.149"
- Severity: Low
- AI-powered investigation: Enabled
- Findings export: EventBridge (every 6 hours), S3 (not configured)
- Service role: AWSServiceRoleForAmazonGuardDuty

**Compliance Impact:**
- Demonstrated ability to review and understand threat detection findings
- Validated continuous security monitoring in the AWS account
- Confirmed AI-powered threat analysis capabilities
- Showed understanding of findings export for evidence collection
- Evidence of automated threat detection and security monitoring
