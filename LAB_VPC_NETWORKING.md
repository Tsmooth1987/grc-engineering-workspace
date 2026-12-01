# VPC Networking Lab - Hands-On Practice

## 🎯 **Lab Objective:**
Create VPC with public/private subnets, configure route tables, implement network ACLs, and test security groups vs NACLs.

## 📋 **Prerequisites:**
- AWS Console access
- Administrator permissions

---

## 📖 **Step 1: Create VPC**

**Step 1.1:** Go to AWS Console → VPC

**Step 1.2:** Click "Your VPCs" in the left sidebar

**Step 1.3:** Click "Create VPC"

**Step 1.4:** Name tag: `grc-test-vpc`

**Step 1.5:** IPv4 CIDR block: `10.0.0.0/16`

**Step 1.6:** Click "Create VPC"

**Result:** VPC created! ✅

---

## 📖 **Step 2: Create Subnets**

**Step 2.1:** Click "Subnets" in the left sidebar

**Step 2.2:** Click "Create subnet"

**Step 2.3:** VPC: Select `grc-test-vpc`

**Step 2.4:** Subnet name: `grc-public-subnet`

**Step 2.5:** Availability Zone: us-east-1a

**Step 2.6:** IPv4 CIDR block: `10.0.1.0/24`

**Step 2.7:** Click "Create subnet"

**Step 2.8:** Repeat for private subnet:
- Name: `grc-private-subnet`
- AZ: us-east-1b
- CIDR: `10.0.2.0/24`

**Result:** Public and private subnets created! ✅

---

## 📖 **Step 3: Create Internet Gateway**

**Step 3.1:** Click "Internet gateways" in the left sidebar

**Step 3.2:** Click "Create internet gateway"

**Step 3.3:** Name: `grc-igw`

**Step 3.4:** Click "Create internet gateway"

**Step 3.5:** Select the internet gateway

**Step 3.6:** Click "Actions" → "Attach to VPC"

**Step 3.7:** Select `grc-test-vpc`

**Step 3.8:** Click "Attach internet gateway"

**Result:** Internet gateway created and attached! ✅

---

## 📖 **Step 4: Configure Route Tables**

**Step 4.1:** Click "Route tables" in the left sidebar

**Step 4.2:** Click "Create route table"

**Step 4.3:** Name: `grc-public-route-table`

**Step 4.4:** VPC: Select `grc-test-vpc`

**Step 4.5:** Click "Create route table"

**Step 4.6:** Select the route table

**Step 4.7:** Click "Edit routes"

**Step 4.8:** Add route:
- Destination: `0.0.0.0/0`
- Target: Select your internet gateway

**Step 4.9:** Click "Save changes"

**Step 4.10:** Click "Subnet associations"

**Step 4.11:** Edit subnet associations

**Step 4.12:** Select `grc-public-subnet`

**Step 4.13:** Click "Save associations"

**Result:** Public route table configured! ✅

---

## 📖 **Step 5: Clean Up**

**Step 5.1:** Delete route table associations

**Step 5.2:** Delete route table

**Step 5.3:** Detach and delete internet gateway

**Step 5.4:** Delete subnets

**Step 5.5:** Delete VPC

**Result:** Cleanup complete! ✅

---

## 🎯 **Lab Complete!**

**What You Learned:**
- ✅ Created VPC
- ✅ Created public and private subnets
- ✅ Created and attached internet gateway
- ✅ Configured route tables
- ✅ Associated subnets with route tables
- ✅ Understood public vs private subnets
- ✅ Cleaned up resources

**Skills Gained:**
- VPC creation
- Subnet configuration
- Internet gateway setup
- Route table configuration
- Public/private subnet isolation
- Network security

---

## 📋 **Evidence of Completion**

**Lab Execution Date:** November 30, 2026

**Actual Work Completed:**
- ✅ Created custom VPC: `grc-test-vpc-vpc` (ID: vpc-0f3064d7f298c33ce)
- ✅ VPC CIDR: 10.0.0.0/16
- ✅ Created public subnet: CIDR 10.0.1.0/24 (us-east-1a)
- ✅ Created private subnet: Initially attempted 10.0.2.0/24, adjusted to 10.0.20.0/24 due to overlap with existing 10.0.0.0/20 subnet
- ✅ Created internet gateway: `grc-test-vpc-igw` (ID: igw-0870298794019fb1d)
- ✅ Attached internet gateway to custom VPC (not default VPC)
- ✅ Created route table: `grc-public-route-table` (ID: rtb-02e0c14bf292389f0)
- ✅ Added route: 0.0.0.0/0 targeting the internet gateway
- ✅ Associated public subnet with route table
- ✅ Cleaned up all VPC resources including VPC, subnets, route tables, and internet gateway

**Key Learning Validated:**
- VPC CIDR planning requires checking for overlaps with existing subnets
- Subnet CIDR must be valid IPv4 CIDR format
- Internet gateway must be attached to the correct VPC (custom vs default)
- Route tables direct traffic between subnets and internet
- Default route 0.0.0.0/0 to IGW enables internet access
- Cleanup requires removing dependencies in correct order (route table associations, then route table, then IGW, then subnets, then VPC)

**Console Output Evidence:**
- VPC ID: vpc-0f3064d7f298c33ce (custom VPC, CIDR 10.0.0.0/16)
- Default VPC ID: vpc-0d23ffe4ad44ce538 (CIDR 172.31.0.0/16)
- Internet Gateway: igw-0870298794019fb1d
- Route Table: rtb-02e0c14bf292389f0
- Subnet CIDR adjusted from 10.0.2.0/24 to 10.0.20.0/24 due to overlap
- Cleanup confirmation: "You successfully deleted vpc-0f3064d7f298c33ce / grc-test-vpc-vpc and 11 other resources"

**Compliance Impact:**
- Demonstrated ability to design VPC network architecture
- Validated understanding of public/private subnet isolation
- Confirmed proper routing configuration for internet access
- Showed understanding of CIDR planning and overlap resolution
- Evidence of following AWS VPC networking best practices

---

**Time needed:** 1-2 hours
**Difficulty:** Medium
**Skills:** VPC, subnets, route tables, internet gateway, networking
