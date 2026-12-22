# Day 35 Morning Practice - Infrastructure as Code (Terraform) Part 1

## 🎯 **Objective:**
Learn Terraform fundamentals for AWS infrastructure, implement IaC for security resources, and understand version-controlled infrastructure. This is Part 1 of a 2-day topic (Days 35-36).

## 📋 **Prerequisites:**
- AWS account with appropriate permissions
- Terraform installed (or use AWS CloudShell)
- Basic understanding of AWS services
- Git configured for version control

---

## 📖 **Part 1: Terraform Fundamentals (45 minutes)**

### Task 1: Understand Terraform and IaC

**What is Terraform?**
- Infrastructure as Code (IaC) tool by HashiCorp
- Declarative language (HCL - HashiCorp Configuration Language)
- Manages infrastructure across cloud providers
- State management for tracking resources
- Plan and apply workflow for safe changes

**Why IaC for GRC?**
- Consistent infrastructure deployment
- Version-controlled security configurations
- Automated compliance checks
- Audit trail of infrastructure changes
- Reproducible environments
- Reduced human error

**Terraform Core Concepts:**
- **Provider:** AWS, Azure, GCP, etc.
- **Resource:** AWS S3 bucket, EC2 instance, etc.
- **Module:** Reusable infrastructure components
- **State:** Current infrastructure state file
- **Plan:** Preview of changes before applying
- **Apply:** Execute infrastructure changes

### Task 2: Set Up Terraform Environment

**Step 1:** Check if Terraform is installed

**Option A: Use AWS CloudShell (Recommended for beginners)**
- Go to AWS Console
- Click CloudShell icon (bottom right)
- Terraform is pre-installed in CloudShell

**Option B: Install Terraform locally**
- Download from https://developer.hashicorp.com/terraform/downloads
- Add to PATH
- Verify with: `terraform version`

**Step 2:** Create a Terraform project directory

**Step 3:** Create a `main.tf` file for your first Terraform configuration

**Action:** Verify Terraform installation and create project directory

---

## 📖 **Part 2: Terraform for Security Resources (60 minutes)**

### Task 3: Create S3 Bucket with Terraform

**Step 4:** Create a Terraform configuration for a secure S3 bucket

```hcl
# main.tf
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

# S3 Bucket with security best practices
resource "aws_s3_bucket" "secure_bucket" {
  bucket = "grc-secure-bucket-terraform-2024-291846646255"
}

# Enable versioning
resource "aws_s3_bucket_versioning" "versioning" {
  bucket = aws_s3_bucket.secure_bucket.id
  versioning_configuration {
    status = "Enabled"
  }
}

# Enable server-side encryption
resource "aws_s3_bucket_server_side_encryption_configuration" "encryption" {
  bucket = aws_s3_bucket.secure_bucket.id

  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "AES256"
    }
  }
}

# Block public access
resource "aws_s3_bucket_public_access_block" "public_access" {
  bucket = aws_s3_bucket.secure_bucket.id

  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

# Bucket policy for private access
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

**Step 5:** Initialize Terraform
```bash
terraform init
```

**Step 6:** Review the plan
```bash
terraform plan
```

**Step 7:** Apply the configuration
```bash
terraform apply
```

**Step 8:** Type `yes` to confirm

**Action:** Create secure S3 bucket with Terraform

---

## 📖 **Part 3: Terraform for Security Groups (45 minutes)**

### Task 4: Create Security Group with Terraform

**Step 9:** Add security group configuration to `main.tf`

```hcl
# Security Group for EC2
resource "aws_security_group" "web_server_sg" {
  name        = "web-server-sg"
  description = "Security group for web server"
  vpc_id      = "vpc-xxxxxxxx"  # Replace with your VPC ID

  # Allow HTTP from specific IP range
  ingress {
    description = "HTTP from specific IP"
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["10.0.0.0/8"]
  }

  # Allow HTTPS from specific IP range
  ingress {
    description = "HTTPS from specific IP"
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["10.0.0.0/8"]
  }

  # Allow SSH from specific IP
  ingress {
    description = "SSH from specific IP"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["YOUR.IP.ADDRESS/32"]  # Replace with your IP
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name = "web-server-sg"
    Environment = "production"
  }
}
```

**Step 10:** Plan and apply
```bash
terraform plan
terraform apply
```

**Action:** Create security group with Terraform

---

## 📖 **Part 4: Terraform State and Variables (30 minutes)**

### Task 5: Understand Terraform State

**What is Terraform State?**
- Tracks current infrastructure
- Stored in `terraform.tfstate` file
- Can be stored remotely (S3 + DynamoDB)
- Enables team collaboration
- Provides audit trail

**Best Practices:**
- Store state remotely (S3 + DynamoDB)
- Enable state locking
- Use workspaces for environments
- Never commit state to Git
- Use `.gitignore` for state files

### Task 6: Use Variables in Terraform

**Step 11:** Create `variables.tf`

```hcl
variable "region" {
  description = "AWS region"
  type        = string
  default     = "us-east-1"
}

variable "bucket_name" {
  description = "S3 bucket name"
  type        = string
}

variable "allowed_ssh_ip" {
  description = "IP address allowed for SSH"
  type        = string
}
```

**Step 12:** Create `terraform.tfvars`

```hcl
region         = "us-east-1"
bucket_name    = "grc-secure-bucket-terraform-2024-291846646255"
allowed_ssh_ip = "YOUR.IP.ADDRESS/32"
```

**Step 13:** Update `main.tf` to use variables

**Action:** Implement variables in Terraform configuration

---

## 📖 **Part 5: Version Control with Git (30 minutes)**

### Task 7: Initialize Git Repository

**Step 14:** Initialize Git
```bash
git init
```

**Step 15:** Create `.gitignore`

```text
# Terraform files
.terraform/
*.tfstate
*.tfstate.*
.terraform.lock.hcl
crash.log
crash.*.log
override.tf
override.tf.json
*_override.tf
*_override.tf.json

# OS files
.DS_Store
Thumbs.db
```

**Step 16:** Commit Terraform configuration
```bash
git add .
git commit -m "Initial Terraform configuration for secure S3 bucket and security group"
```

**Step 17:** Push to GitHub

**Action:** Initialize Git and commit Terraform configuration

---

## 📖 **Part 6: Destroy Infrastructure (20 minutes)**

### Task 8: Clean Up Resources

**Step 18:** Destroy infrastructure
```bash
terraform destroy
```

**Step 19:** Type `yes` to confirm

**Step 20:** Verify resources are deleted in AWS Console

**Action:** Destroy Terraform-managed resources

---

## 🎯 **Day 35 Complete!**

**What You Accomplished:**
- ✅ Understood Terraform fundamentals and IaC
- ✅ Set up Terraform environment in CloudShell
- ✅ Created secure S3 bucket with Terraform
- ✅ Verified security configurations in AWS Console
- ✅ Destroyed infrastructure with Terraform

**Evidence of Completion:**

**Terraform Installation:**
- Platform: AWS CloudShell
- Version: 1.6.0
- AWS Provider: v5.100.0
- Region: us-east-1

**S3 Bucket Created:**
- Bucket name: grc-secure-bucket-terraform-2024-291846646255
- Resources created: 5 (bucket, versioning, encryption, block public access, policy)

**Security Configurations Verified:**
- ✅ Versioning: Enabled
- ✅ Default encryption: SSE-S3 (AES256)
- ✅ Block public access: On (all 4 settings)
- ✅ Bucket policy: Denies non-HTTPS access
- ✅ Policy denies S3:* when aws:SecureTransport is false

**Terraform Commands Used:**
- terraform init - Initialized AWS provider
- terraform plan - Previewed 5 resources to create
- terraform apply - Created all resources
- terraform destroy - Destroyed all 5 resources

**Cleanup Confirmed:**
- ✅ All 5 resources destroyed successfully
- ✅ Bucket deleted from AWS Console
- ✅ No leftover resources

**Key Takeaways:**
- Terraform enables infrastructure as code
- IaC provides consistency and auditability
- State management tracks infrastructure
- Security configurations can be codified
- Plan/apply workflow provides safety
- Destroy command cleans up resources efficiently
- CloudShell provides ready-to-use Terraform environment

---

## 🚀 **Next Steps (Day 36):**

**Day 36 will cover:**
- Terraform modules for reusability
- CloudFormation templates
- IaC for compliance controls
- Automated provisioning workflows

---

**Infrastructure as Code fundamentals complete!** 🎯
