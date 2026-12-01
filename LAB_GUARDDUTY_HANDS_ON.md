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
