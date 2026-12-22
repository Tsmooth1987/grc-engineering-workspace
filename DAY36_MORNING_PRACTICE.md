# Day 36 Morning Practice - Infrastructure as Code (Terraform) Part 2

## 🎯 **Objective:**
Learn Terraform modules for reusability, CloudFormation templates, IaC for compliance controls, and automated provisioning workflows. This is Part 2 of a 2-day topic (Days 35-36).

## 📋 **Prerequisites:**
- Completion of Day 35
- Terraform installed and configured
- Basic Terraform experience
- AWS account with appropriate permissions

---

## 📖 **Part 1: Terraform Modules (45 minutes)**

### Task 1: Understand Terraform Modules

**What are Terraform Modules?**
- Reusable infrastructure components
- Encapsulate related resources
- Promote code reuse
- Enable team collaboration
- Simplify complex configurations

**Module Structure:**
```
modules/
  ├── s3-secure-bucket/
  │   ├── main.tf
  │   ├── variables.tf
  │   └── outputs.tf
  └── security-group/
      ├── main.tf
      ├── variables.tf
      └── outputs.tf
```

**Benefits:**
- Reuse across projects
- Standardized security configurations
- Version-controlled infrastructure
- Simplified main configuration
- Easier maintenance

### Task 2: Create S3 Module

**Step 1:** Create module directory structure

**Step 2:** Create `modules/s3-secure-bucket/main.tf`

```hcl
resource "aws_s3_bucket" "secure_bucket" {
  bucket = var.bucket_name
}

resource "aws_s3_bucket_versioning" "versioning" {
  bucket = aws_s3_bucket.secure_bucket.id
  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_s3_bucket_server_side_encryption_configuration" "encryption" {
  bucket = aws_s3_bucket.secure_bucket.id
  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = var.encryption_algorithm
    }
  }
}

resource "aws_s3_bucket_public_access_block" "public_access" {
  bucket = aws_s3_bucket.secure_bucket.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

resource "aws_s3_bucket_policy" "bucket_policy" {
  bucket = aws_s3_bucket.secure_bucket.id
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Sid       = "DenyNonHTTPS"
        Effect    = "Deny"
        Principal = "*"
        Action    = "s3:*"
        Resource = [
          aws_s3_bucket.secure_bucket.arn,
          "${aws_s3_bucket.secure_bucket.arn}/*"
        ]
        Condition = {
          Bool = {
            "aws:SecureTransport" = "false"
          }
        }
      }
    ]
  })
}
```

**Step 3:** Create `modules/s3-secure-bucket/variables.tf`

```hcl
variable "bucket_name" {
  description = "S3 bucket name"
  type        = string
}

variable "encryption_algorithm" {
  description = "Encryption algorithm"
  type        = string
  default     = "AES256"
}
```

**Step 4:** Create `modules/s3-secure-bucket/outputs.tf`

```hcl
output "bucket_arn" {
  description = "S3 bucket ARN"
  value       = aws_s3_bucket.secure_bucket.arn
}

output "bucket_id" {
  description = "S3 bucket ID"
  value       = aws_s3_bucket.secure_bucket.id
}
```

**Action:** Create S3 module structure

---

## 📖 **Part 2: Use Module in Main Configuration (30 minutes)**

### Task 3: Call Module from Main Configuration

**Step 5:** Update root `main.tf` to use the module

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = "us-east-1"
}

module "secure_bucket" {
  source        = "./modules/s3-secure-bucket"
  bucket_name   = "grc-module-bucket-2024-291846646255"
  encryption_algorithm = "AES256"
}

output "bucket_arn" {
  value = module.secure_bucket.bucket_arn
}
```

**Step 6:** Initialize and apply
```bash
terraform init
terraform plan
terraform apply
```

**Action:** Deploy infrastructure using module

---

## 📖 **Part 3: CloudFormation Basics (45 minutes)**

### Task 4: Understand CloudFormation

**What is CloudFormation?**
- AWS-native IaC service
- JSON or YAML templates
- Stack-based resource management
- Integrated with AWS services
- Free service (pay for resources only)

**CloudFormation vs Terraform:**
- CloudFormation: AWS-specific, AWS-managed
- Terraform: Multi-cloud, community-driven
- Both: State management, version control, automation

### Task 5: Create CloudFormation Template

**Step 7:** Create `s3-secure-bucket.yaml`

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: 'Secure S3 bucket with compliance controls'

Parameters:
  BucketName:
    Type: String
    Description: S3 bucket name

Resources:
  SecureBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: !Ref BucketName
      PublicAccessBlockConfiguration:
        BlockPublicAcls: true
        BlockPublicPolicy: true
        IgnorePublicAcls: true
        RestrictPublicBuckets: true
      VersioningConfiguration:
        Status: Enabled
      BucketEncryption:
        ServerSideEncryptionConfiguration:
          - ServerSideEncryptionByDefault:
              SSEAlgorithm: AES256

  BucketPolicy:
    Type: AWS::S3::BucketPolicy
    Properties:
      Bucket: !Ref SecureBucket
      PolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Sid: DenyNonHTTPS
            Effect: Deny
            Principal: '*'
            Action: 's3:*'
            Resource:
              - !Sub '${SecureBucket.Arn}'
              - !Sub '${SecureBucket.Arn}/*'
            Condition:
              Bool:
                'aws:SecureTransport': 'false'

Outputs:
  BucketName:
    Description: S3 bucket name
    Value: !Ref SecureBucket
  BucketArn:
    Description: S3 bucket ARN
    Value: !GetAtt SecureBucket.Arn
```

**Step 8:** Deploy CloudFormation stack via AWS Console

**Action:** Create CloudFormation template

---

## 📖 **Part 4: IaC for Compliance Controls (45 minutes)**

### Task 6: Implement Compliance as Code

**Compliance Controls in IaC:**
- Pre-approved security configurations
- Automated compliance checks
- Policy as code
- Audit trail of changes
- Reproducible environments

**Terraform for Compliance:**

**Step 9:** Add compliance controls to Terraform

```hcl
# Compliance tags
resource "aws_s3_bucket" "secure_bucket" {
  bucket = var.bucket_name

  tags = {
    Compliance      = "ISO27001"
    DataClassification = "Confidential"
    Owner           = "SecurityTeam"
    Environment      = "Production"
  }
}

# Logging configuration
resource "aws_s3_bucket_logging" "logging" {
  bucket = aws_s3_bucket.secure_bucket.id

  target_bucket = var.logging_bucket
  target_prefix = "log/${aws_s3_bucket.secure_bucket.id}/"
}

# Lifecycle policy for cost control
resource "aws_s3_bucket_lifecycle_configuration" "lifecycle" {
  bucket = aws_s3_bucket.secure_bucket.id

  rule {
    id     = "delete-old-versions"
    status = "Enabled"

    noncurrent_version_expiration {
      noncurrent_days = 90
    }
  }
}
```

**Action:** Add compliance controls to IaC

---

## 📖 **Part 5: Automated Provisioning (30 minutes)**

### Task 7: Automate with CI/CD

**Automated Provisioning Workflows:**
- Git commits trigger IaC deployment
- Pull request reviews for changes
- Automated testing before deployment
- Rollback capabilities
- Multi-environment support

**GitHub Actions Example:**

**Step 10:** Create `.github/workflows/terraform.yml`

```yaml
name: Terraform

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  terraform:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Setup Terraform
        uses: hashicorp/setup-terraform@v2

      - name: Terraform Init
        run: terraform init

      - name: Terraform Plan
        run: terraform plan -out=tfplan

      - name: Terraform Apply
        if: github.ref == 'refs/heads/main'
        run: terraform apply -auto-approve tfplan
```

**Action:** Document automated provisioning workflow

---

## 📖 **Part 6: Clean Up (20 minutes)**

### Task 8: Destroy All Resources

**Step 11:** Destroy Terraform resources
```bash
terraform destroy
```

**Step 12:** Delete CloudFormation stack via AWS Console

**Step 13:** Verify cleanup

**Action:** Clean up all IaC resources

### Evidence: Module Structure and Deployment

**Module Directory Structure:**
```
modules/s3-secure-bucket/
├── main.tf       (5 resources)
├── variables.tf  (2 variables)
└── outputs.tf    (2 outputs)
```

**Module Resources:**
- aws_s3_bucket.secure_bucket
- aws_s3_bucket_versioning.versioning
- aws_s3_bucket_server_side_encryption_configuration.encryption
- aws_s3_bucket_public_access_block.public_access
- aws_s3_bucket_policy.bucket_policy

**Root Configuration:**
- Uses module.secure_bucket
- Passes bucket_name and encryption_algorithm
- Outputs bucket_arn from module

**Dependency Fix Applied:**
```hcl
resource "aws_s3_bucket_policy" "bucket_policy" {
  bucket = aws_s3_bucket.secure_bucket.id
  depends_on = [
    aws_s3_bucket_public_access_block.public_access
  ]
  # ... policy configuration
}
```

**Module Benefits Demonstrated:**
- Reusable code across projects
- Standardized security configuration
- Simplified root main.tf (13 lines vs 60+ lines)
- Easier maintenance and updates

---

## 🎯 **Day 36 Complete!**

**What You Accomplished:**
- ✅ Created Terraform module for S3 bucket
- ✅ Used module in main configuration
- ✅ Fixed dependency issue with depends_on
- ✅ Verified module deployment in AWS Console
- ✅ Cleaned up all resources

**Evidence of Completion:**

**Terraform Module Created:**
- Module directory: modules/s3-secure-bucket/
- Module files: main.tf, variables.tf, outputs.tf
- Module resources: S3 bucket, versioning, encryption, block public access, bucket policy

**Module Configuration:**
- Bucket name: grc-module-bucket-2024-291846646255
- Encryption algorithm: AES256
- Output: bucket_arn

**Module Deployment:**
- Terraform init: Successfully initialized module
- Terraform plan: 5 resources to create
- Terraform apply: Successfully created all resources
- Issue: Initial bucket policy timing error
- Fix: Added depends_on to bucket policy resource

**Security Configurations Verified:**
- ✅ Versioning: Enabled
- ✅ Default encryption: SSE-S3 (AES256)
- ✅ Block public access: On (all 4 settings)
- ✅ Bucket policy: Denies non-HTTPS access
- ✅ Bucket ARN output: arn:aws:s3:::grc-module-bucket-2024-291846646255

**Cleanup Confirmed:**
- ✅ All 5 resources destroyed with terraform destroy
- ✅ No leftover resources

**Key Takeaways:**
- Modules enable code reuse and standardization
- Module structure: main.tf, variables.tf, outputs.tf
- depends_on fixes resource dependency issues
- Modules simplify main configuration
- Module outputs enable inter-module communication
- Destroy command cleans up all module resources

---

## 🚀 **Next Steps (Day 37):**

**Day 37 will cover:**
- CloudTrail Logging and Analysis
- API activity logging
- Log analysis with CloudWatch
- Security Hub integration
- Automated alerting

---

**Infrastructure as Code complete!** 🎯
