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

**Time needed:** 1-2 hours
**Difficulty:** Medium
**Skills:** VPC, subnets, route tables, internet gateway, networking
