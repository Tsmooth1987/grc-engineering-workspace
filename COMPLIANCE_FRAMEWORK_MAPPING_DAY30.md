# Compliance Framework Mapping - Day 30

## 🎯 **Mapping 6 Hands-On Labs to Compliance Frameworks**

This document maps each hands-on lab to relevant compliance frameworks (ISO 27001, SOC 2, NIST CSF) to demonstrate the compliance impact of practical AWS security work.

---

## 🔐 **IAM Security Lab**

### ISO 27001:2022 Mapping
- **A.9 Access Control**
  - A.9.1 Access control policy
  - A.9.2 Access to networks and network services
  - A.9.3 User access management
  - A.9.4 System and application access control

**Impact:** Demonstrates implementation of least-privilege access controls, user access management, and policy-based access restrictions required by ISO 27001.

### SOC 2 Mapping
- **CC6.1 Logical and Physical Access Controls**
  - CC6.1-1: Logical access control systems and application
  - CC6.1-7: Removal or termination of access

**Impact:** Shows ability to implement logical access controls, manage user access, and ensure least-privilege principles as required by SOC 2.

### NIST CSF Mapping
- **PR.AC (Protect - Access Control)**
  - PR.AC-1: Identity management
  - PR.AC-3: Access Control
  - PR.AC-4: Access Control Lists
  - PR.AC-6: Least Privilege

**Impact:** Validates implementation of identity management, access control, and least-privilege principles as required by NIST CSF.

---

## 🪣 **S3 Security Lab**

### ISO 27001:2022 Mapping
- **A.8 Asset Management**
  - A.8.2 Information classification
  - A.8.3 Information handling

- **A.10 Cryptography**
  - A.10.1 Cryptographic controls

- **A.13 Communications Security**
  - A.13.1 Network security controls
  - A.13.2 Information transfer

**Impact:** Demonstrates encryption controls (data-at-rest), HTTPS enforcement (data-in-transit), and information protection required by ISO 27001.

### SOC 2 Mapping
- **CC6.2 System and Information Integrity**
  - CC6.2-1: Periodic integrity checks
  - CC6.2-2: Virus protection
  - CC6.2-3: Malicious software protection

- **CC6.6 Data Backup and Recovery**
  - CC6.6-1: Data backup and recovery procedures

**Impact:** Shows data protection through encryption, versioning for recovery, and integrity controls as required by SOC 2.

### NIST CSF Mapping
- **DS (Data Security)**
  - DS-1: Data-at-rest protection
  - DS-2: Data-in-transit protection

- **PR.DS (Protect - Data Security)**
  - PR.DS-1: Data-at-rest
  - PR.DS-2: Data-in-transit

**Impact:** Validates data-at-rest encryption (SSE-S3) and data-in-transit protection (HTTPS-only) as required by NIST CSF.

---

## 🖥️ **EC2 Security Lab**

### ISO 27001:2022 Mapping
- **A.13 Communications Security**
  - A.13.1 Network security controls
  - A.13.2 Security of network services

- **A.8 Asset Management**
  - A.8.1 Asset responsibility
  - A.8.2 Information classification

**Impact:** Demonstrates network security controls (security groups), asset management (instance lifecycle), and proper cleanup as required by ISO 27001.

### SOC 2 Mapping
- **CC6.1 Logical and Physical Access Controls**
  - CC6.1-2: Logical access to network devices
  - CC6.1-5: Periodic access reviews

- **CC6.6 System and Information Integrity**
  - CC6.6-2: System configuration

**Impact:** Shows network access controls (security groups), SSH restrictions, and system configuration management as required by SOC 2.

### NIST CSF Mapping
- **PR (Protect)**
  - PR-6: Access Control
  - PR-7: Protective Technology

**Impact:** Validates network security controls, access restrictions, and protective technology implementation as required by NIST CSF.

---

## 🌐 **VPC Networking Lab**

### ISO 27001:2022 Mapping
- **A.13 Communications Security**
  - A.13.1 Network security controls
  - A.13.2 Security of network services
  - A.13.3 Segregation of networks

**Impact:** Demonstrates network security architecture, public/private subnet isolation, and network segmentation as required by ISO 27001.

### SOC 2 Mapping
- **CC6.1 Logical and Physical Access Controls**
  - CC6.1-2: Logical access to network devices
  - CC6.1-4: Access control for system components

- **CC6.3 Network Infrastructure**
  - CC6.3-1: Network segmentation
  - CC6.3-2: Network device management

**Impact:** Shows network segmentation (public/private subnets), routing configuration, and network infrastructure management as required by SOC 2.

### NIST CSF Mapping
- **PR (Protect)**
  - PR-6: Access Control
  - PR-7: Protective Technology

- **PR.AC (Protect - Access Control)**
  - PR.AC-1: Identity management
  - PR.AC-3: Access Control

**Impact:** Validates network segmentation, access control through routing, and protective technology as required by NIST CSF.

---

## ⚙️ **AWS Config Advanced Lab**

### ISO 27001:2022 Mapping
- **A.12 Operations Security**
  - A.12.1 Operational procedures
  - A.12.3 Backup
  - A.12.5 Logging and monitoring

- **A.18 Compliance**
  - A.18.1 Compliance with legal requirements
  - A.18.2 Intellectual property rights

**Impact:** Demonstrates continuous compliance monitoring, automated evidence collection, and audit trail maintenance as required by ISO 27001.

### SOC 2 Mapping
- **CC3.6 Monitoring**
  - CC3.6-1: System monitoring
  - CC3.6-2: Monitoring of critical operations

- **CC6.7 Change Management**
  - CC6.7-1: Change management procedures
  - CC6.7-2: Configuration changes

**Impact:** Shows continuous monitoring, compliance tracking, and configuration change detection as required by SOC 2.

### NIST CSF Mapping
- **DE (Detect)**
  - DE-1: Anomalous activity detection
  - DE-2: Event logging
  - DE-3: Event response

**Impact:** Validates continuous compliance monitoring, automated detection of configuration changes, and evidence collection as required by NIST CSF.

---

## 🛡️ **GuardDuty Hands-On Lab**

### ISO 27001:2022 Mapping
- **A.12 Operations Security**
  - A.12.2 Protection from malware
  - A.12.3 Backup
  - A.12.5 Logging and monitoring

- **A.16 Information Security Incident Management**
  - A.16.1 Management of information security incidents
  - A.16.2 Reporting information security events

**Impact:** Demonstrates threat detection, incident monitoring, and security event management as required by ISO 27001.

### SOC 2 Mapping
- **CC3.6 Monitoring**
  - CC3.6-1: System monitoring
  - CC3.6-3: Malicious activity detection

- **CC6.8 System and Information Integrity**
  - CC6.8-1: Incident response procedures
  - CC6.8-2: Malicious software detection

**Impact:** Shows continuous threat detection, AI-powered analysis, and incident response capabilities as required by SOC 2.

### NIST CSF Mapping
- **DE (Detect)**
  - DE-1: Anomalous activity detection
  - DE-2: Event logging
  - DE-3: Event response

- **DE.CM (Detect - Continuous Monitoring)**
  - DE.CM-1: Network monitoring
  - DE.CM-2: System monitoring

**Impact:** Validates continuous threat detection, AI-powered analysis, and security monitoring as required by NIST CSF.

---

## 📊 **Compliance Framework Summary**

### ISO 27001:2022 Controls Covered
- A.8 Asset Management (2 labs)
- A.9 Access Control (1 lab)
- A.10 Cryptography (1 lab)
- A.12 Operations Security (2 labs)
- A.13 Communications Security (3 labs)
- A.16 Incident Management (1 lab)
- A.18 Compliance (1 lab)

**Total ISO 27001 Controls Addressed:** 11 controls across 7 annexes

### SOC 2 Trust Services Criteria Covered
- CC3.6 Monitoring (2 labs)
- CC6.1 Logical and Physical Access Controls (3 labs)
- CC6.2 System and Information Integrity (1 lab)
- CC6.3 Network Infrastructure (1 lab)
- CC6.6 Data Backup and Recovery (1 lab)
- CC6.7 Change Management (1 lab)
- CC6.8 System and Information Integrity (1 lab)

**Total SOC 2 Criteria Addressed:** 7 criteria

### NIST CSF Functions Covered
- PR (Protect) - 4 labs
- DS (Data Security) - 1 lab
- DE (Detect) - 2 labs

**Total NIST CSF Functions:** 3 functions with multiple sub-categories

---

## 🎯 **Compliance Impact Assessment**

### **Demonstrated Capabilities:**
1. **Access Control Implementation** (IAM, EC2, VPC)
2. **Data Protection** (S3 encryption, HTTPS)
3. **Network Security** (EC2 security groups, VPC isolation)
4. **Continuous Monitoring** (Config, GuardDuty)
5. **Incident Detection** (GuardDuty findings)
6. **Compliance Tracking** (Config rules)
7. **Evidence Collection** (All labs documented)

### **Audit Readiness:**
- ✅ Evidence of implemented controls
- ✅ Documentation of security practices
- ✅ Continuous compliance monitoring
- ✅ Automated evidence collection
- ✅ Incident detection capabilities
- ✅ Proper resource management and cleanup

### **Framework Alignment:**
- ✅ ISO 27001:2022 - 11 controls
- ✅ SOC 2 - 7 criteria
- ✅ NIST CSF - 3 functions

---

## 🚀 **Value Proposition**

**For Auditors:**
- Evidence of implemented security controls
- Documentation of compliance practices
- Continuous monitoring capabilities
- Automated evidence collection

**For Management:**
- Demonstrated compliance across frameworks
- Evidence-based security practices
- Cost-effective automation
- Scalable compliance management

**For Customers:**
- Multi-framework compliance approach
- Continuous security monitoring
- Evidence-based security posture
- Proactive threat detection

---

**Generated:** Day 30 Practice
**Purpose:** Compliance framework mapping for 6 hands-on AWS security labs
