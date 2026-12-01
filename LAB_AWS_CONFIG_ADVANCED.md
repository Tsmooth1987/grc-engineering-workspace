# AWS Config Advanced Lab

## Objective
Learn advanced AWS Config features including:
- Viewing Config rule evaluation results
- Understanding Config rule compliance
- Remediation with AWS Systems Manager Automation
- Config aggregates across multiple accounts/regions

## Prerequisites
- AWS account with Config enabled
- Config rules already deployed (from previous work)
- Understanding of basic AWS Config concepts

## Lab Steps

### Step 1: View Config Rule Compliance

1. Go to AWS Console → AWS Config
2. Click "Rules" in the left sidebar
3. Review the list of active rules
4. Click on a rule to see evaluation results
5. Note which resources are compliant vs non-compliant

### Step 2: Review Findings in Security Hub

1. Go to AWS Console → Security Hub
2. Click "Findings" in the left sidebar
3. Filter by "Config" as the source
4. Review findings related to Config rules
5. Note severity levels and remediation steps

### Step 3: Explore Config Aggregators (Optional)

1. Go to AWS Config → "Aggregators"
2. View how Config can aggregate across accounts/regions
3. Understand multi-account compliance reporting

### Step 4: Document Learning

1. Record which Config rules are active
2. Note compliance status of resources
3. Document how Config integrates with Security Hub
4. Understand the remediation workflow

## Cleanup
No resources to clean up - Config rules are already deployed from previous work

## Key Learning Points
- Config rules evaluate resource configurations
- Compliance status is automatically tracked
- Findings flow to Security Hub
- Config supports multi-account aggregation
- Remediation can be automated with Systems Manager

## Alignment with AJ Yawn's GRC Engineering
- Compliance as code
- Automated evidence collection
- Continuous compliance monitoring
- Scalable multi-account architecture
