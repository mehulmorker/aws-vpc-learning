# Phase 9: Bastion Host vs SSM Session Manager

(Designing Access to Private EC2 Instances)

## 🎯 Phase Goal

This phase focuses on **decision-making**, not configuration.

By the end of this phase, you should be able to:

- Explain **how private EC2 instances are accessed**
- Compare **Bastion Host vs SSM Session Manager**
- Justify **which approach to use and why**
- Answer **interview questions confidently**
- Avoid overengineering or insecure designs

---

## 🧠 The Core Problem

Private EC2 instances:

- ❌ Do not have public IPs
- ❌ Are not directly reachable from the internet
- ❌ Should not expose SSH (port 22)

Yet engineers still need to:

- Debug issues
- Deploy applications
- Perform maintenance

So the question is:

> **How do you access a private EC2 securely?**

---

## 🧪 Option 1: Bastion Host (Jump Box)

### Architecture

```
Laptop
|
| SSH (22)
v
Bastion EC2 (Public Subnet)
|
| SSH (Private IP)
v
Private EC2

```

---

### How It Works

- A **bastion EC2** is launched in a **public subnet**
- Bastion has a **public IP**
- Private EC2 allows SSH **only from the bastion**
- Engineers SSH twice (hop-based access)

---

### Pros

- Simple and easy to understand
- Works in any environment
- No special AWS features required

---

### Cons

- SSH key management
- Bastion is an attack surface
- Requires patching and monitoring
- Risk of misconfigured security groups
- Poor auditability

---

### When Bastion Is Acceptable

- Small teams
- Temporary labs
- Legacy environments
- Non-AWS or hybrid systems

---

## 🧪 Option 2: SSM Session Manager (Modern & Recommended)

### Architecture

```
Laptop
|
| AWS Console / CLI
v
AWS Systems Manager
|
| AWS Backbone (Outbound only)
v
Private EC2
```

---

### How It Works

- EC2 runs **SSM Agent**
- EC2 has an **IAM role**
- EC2 initiates outbound connection to SSM
- No inbound ports are required

---

### Pros

- No SSH keys
- No inbound rules
- IAM-based access control
- Built-in audit logging
- Works fully in private subnets
- AWS-recommended approach

---

### Cons

- Requires IAM understanding
- Requires SSM endpoints if no internet
- Slight initial setup complexity

---

### When SSM Is the Right Choice

- Production systems
- Regulated or compliance-heavy environments
- Zero-trust architectures
- Modern AWS-native setups

---

## ⚖️ Bastion vs SSM (Comparison)

| Aspect             | Bastion Host | SSM Session Manager |
| ------------------ | ------------ | ------------------- |
| Public IP required | Yes          | No                  |
| Inbound SSH (22)   | Yes          | No                  |
| SSH key management | Yes          | No                  |
| IAM-based access   | No           | Yes                 |
| Audit logging      | Manual       | Built-in            |
| Attack surface     | Larger       | Minimal             |
| Operational effort | Medium       | Low                 |
| AWS recommendation | Legacy       | **Preferred**       |

---

## 💰 Cost Considerations

### Bastion Host

- EC2 instance cost
- Data transfer
- Maintenance overhead

### SSM Session Manager

- Session Manager: **Free**
- Interface Endpoints: **Paid** (if no internet)
- Lower operational overhead

📌 In most enterprises:

> Security and compliance benefits outweigh endpoint costs.

---

## 🧠 Key Design Insight

> **Bastion relies on network-based trust.**  
> **SSM relies on identity-based trust.**

Modern cloud architectures move toward **identity-first access**.

---

## 🎯 Interview-Ready Statements

- “Private EC2 instances are accessed using SSM Session Manager or a bastion host.”
- “SSM is preferred because it eliminates inbound ports and SSH keys.”
- “SSM requires IAM permissions and either internet access or VPC interface endpoints.”
- “Bastion hosts are still used in legacy or temporary setups.”

---

## ✅ Phase 9 Summary

- You understand **all valid private EC2 access methods**
- You know **when and why to choose each**
- You can justify designs clearly in interviews
- You avoided unnecessary configuration complexity

---
