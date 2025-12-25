# Phase 6: Security Groups vs NACLs

(Deep Dive with Extensive Hands-On Labs)

## 🎯 Phase Goal

This phase builds **real, practical understanding** of AWS VPC security by intentionally **breaking and fixing traffic**.

After completing this phase, you will:

- Understand **Security Groups vs Network ACLs** deeply
- Prove **stateful vs stateless behavior**
- Understand **rule order & ephemeral ports**
- Debug real-world VPC security issues confidently
- Apply **production-grade security patterns**

💰 Cost: **₹0 (Free Tier safe)**

---

## 🧠 AWS VPC Security Model (Big Picture)

Traffic flow inside a VPC:

```
Internet
↓
Network ACL (Subnet-level, Stateless)
↓
Security Group (Instance-level, Stateful)
↓
EC2 / ALB / RDS
```

📌 **Both layers must allow traffic** for it to succeed.

---

## 🔐 Security Groups (SG)

### What Is a Security Group?

- Instance / ENI-level firewall
- **Stateful**
- Supports **ALLOW rules only**
- Return traffic is **automatically allowed**

### Key Characteristics

- Evaluated **after NACL**
- Best for day-to-day access control
- Supports **SG → SG references** (best practice)

---

## 🧱 Network ACLs (NACL)

### What Is a Network ACL?

- Subnet-level firewall
- **Stateless**
- Supports **ALLOW and DENY**
- Inbound and outbound rules both required
- Rules evaluated **in numeric order (lowest wins)**

### Default NACL Behavior

Default NACL includes:

- Inbound: `ALLOW ALL`
- Outbound: `ALLOW ALL`

📌 This hides the stateless nature of NACLs — which is why custom labs are required.

---

## 🔄 Stateful vs Stateless (Critical Difference)

| Feature        | Security Group | NACL                       |
| -------------- | -------------- | -------------------------- |
| Scope          | Instance / ENI | Subnet                     |
| Type           | Stateful       | Stateless                  |
| Rules          | Allow only     | Allow + Deny               |
| Return traffic | Automatic      | Must be explicitly allowed |
| Rule order     | Not applicable | Mandatory                  |

---

# 🧪 PHASE 6 HANDS-ON LABS

_(Built from clean VPC — no EC2 existed initially)_

---

## 🧱 Lab Architecture

```
Internet
|
[Bastion EC2] (Public Subnet)
|
| SSH (22)
|
[Private EC2] (Private Subnet)
```

---

## 🧪 LAB 0: Prerequisites

You must already have:

- Custom VPC (`10.0.0.0/16`)
- Public subnet with IGW route
- Private subnet without IGW route
- Default NACL attached

---

## 🧪 LAB 1: Create Security Groups

### 1️⃣ Bastion Security Group (`sg-bastion`)

Inbound:
| Type | Port | Source |
|----|----|----|
| SSH | 22 | Your public IP |

Outbound:

- Allow all

---

### 2️⃣ Private EC2 Security Group (`sg-private-ec2`)

Inbound:
| Type | Port | Source |
|----|----|----|
| SSH | 22 | `sg-bastion` |

Outbound:

- Allow all

📌 **Best practice:** SG → SG reference (not IP-based rules)

---

## 🧪 LAB 2: Launch EC2 Instances

### Bastion EC2 (Public)

- Subnet: Public
- Auto-assign public IP: Enabled
- SG: `sg-bastion`
- Type: `t2.micro`

### Private EC2

- Subnet: Private
- Auto-assign public IP: Disabled
- SG: `sg-private-ec2`
- Same key pair as bastion

---

## 🧪 LAB 3: Baseline Connectivity Test

From your laptop:

```bash
ssh -i key.pem ec2-user@<BASTION_PUBLIC_IP>
```

From bastion:

```bash
ssh -i key.pem ec2-user@<PRIVATE_EC2_PRIVATE_IP>
```

✅ SSH works → baseline confirmed

🧪 LAB 4: Security Group = Stateful
Break SSH
Remove SSH inbound rule from sg-private-ec2

Test:

```bash
ssh ec2-user@<PRIVATE_EC2_PRIVATE_IP>
```

❌ SSH fails

### Fix SSH

Add back:

| Type | Port | Source     |
| ---- | ---- | ---------- |
| SSH  | 22   | sg-bastion |

✅ SSH works again

📌 Lesson: Security Groups are stateful and instance-level

🧪 LAB 5: NACL Rule Order (Break Traffic)
Add DENY Rule (Default NACL)
Inbound rule above ALLOW:

| Rule | Type | Port | Source      | Action |
| ---- | ---- | ---- | ----------- | ------ |
| 90   | SSH  | 22   | 10.0.0.0/16 | DENY   |

Test SSH:

```bash
ssh ec2-user@<PRIVATE_EC2_PRIVATE_IP>
```

❌ SSH fails

📌 Lesson: NACL is evaluated before Security Group

### Fix

Remove DENY rule or add ALLOW with lower rule number.

✅ SSH restored

🧪 LAB 6 (FIX LAB): Prove NACL is Stateless (Ephemeral Ports)
Why This Lab Exists
Default NACL allows all traffic, hiding stateless behavior.
We must use a custom NACL.

Step 1️⃣ Create Custom NACL
Name: nacl-lab

VPC: my-custom-vpc

New NACL = DENY ALL by default

Step 2️⃣ Associate with Private Subnet
Associate nacl-lab with private-subnet

🚨 SSH will break — expected

Step 3️⃣ Add Inbound Rule ONLY
Inbound:

| Rule | Type | Port | Source      | Action |
| ---- | ---- | ---- | ----------- | ------ |
| 100  | SSH  | 22   | 10.0.0.0/16 | ALLOW  |

Outbound: No rules added

Test SSH:

```bash
ssh ec2-user@<PRIVATE_EC2_PRIVATE_IP>
```

❌ SSH fails

📌 **Why?**  
Return traffic is blocked.

### Step 4️⃣ FIX: Allow Ephemeral Ports

Outbound rule:

| Rule | Type       | Port       | Destination | Action |
| ---- | ---------- | ---------- | ----------- | ------ |
| 100  | Custom TCP | 1024–65535 | 0.0.0.0/0   | ALLOW  |

Test again:

```bash
ssh ec2-user@<PRIVATE_EC2_PRIVATE_IP>
```

✅ SSH works

📌 **Lesson:**  
NACLs are stateless — inbound and outbound rules are both mandatory.

---

## 🧹 Cleanup (MANDATORY)

- Re-associate default NACL with private subnet
- Delete `nacl-lab`

💰 Cost remains ₹0

---

## 🧠 Engineer Debug Order (Memorize)

When traffic fails:

1. Route tables
2. NACL (inbound + outbound + rule order)
3. Security Groups
4. IP / port / protocol

---

## 🎯 Interview-Ready Statements

- "Security Groups are stateful; NACLs are stateless."
- "Default NACL hides stateless behavior."
- "Return traffic uses ephemeral ports (1024–65535)."
- "NACLs are evaluated before Security Groups."
- "SG → SG reference is a best practice."

---

## ✅ Phase 6 Summary Checklist

- [x] Created SGs correctly
- [x] Proved SG stateful behavior
- [x] Proved NACL rule order impact
- [x] Proved NACL stateless behavior
- [x] Understood ephemeral ports
- [x] Cleaned up safely
