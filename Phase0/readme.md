# Phase 0: Networking Foundations (AWS VPC Prerequisite)

## 🎯 Phase Goal

This phase builds core networking fundamentals required to understand AWS VPC deeply.
After completing this phase, you will understand:

- IP addressing and CIDR notation
- Subnetting concepts
- Public vs Private networking
- Routing basics
- Firewall models (Stateful vs Stateless)

> ⚠️ AWS VPC is 90% networking. Skipping this phase leads to confusion later.

---

## 🌐 What Is a Network? (Mental Model)

A network is a logical system that allows machines to communicate.

### Real-World Analogy

| AWS Concept      | Real World        |
| ---------------- | ----------------- |
| VPC              | Private campus    |
| Subnet           | Building          |
| Route Table      | Direction board   |
| Internet Gateway | Main gate         |
| NAT Gateway      | Reception desk    |
| Security Group   | Door lock         |
| NACL             | Building security |

---

## 📌 IP Address Basics (IPv4)

An IPv4 address: `192.168.1.10`

- 4 octets (0–255)
- Each device gets a **unique IP**
- AWS VPC uses **private IP ranges only**

### Private IP Ranges

- `10.0.0.0 – 10.255.255.255`
- `172.16.0.0 – 172.31.255.255`
- `192.168.0.0 – 192.168.255.255`

---

## 🔵 Public IP vs 🟢 Private IP

### Private IP

- Used inside private networks
- Not reachable from the internet
- Example: `10.0.1.25`

### Public IP

- Internet reachable
- Assigned by AWS / ISP
- Example: `3.109.45.22`

📌 Rule:

```
Internet → Public IP → (IGW / NAT) → Private IP
```

---

## 🧠 CIDR Notation (MOST IMPORTANT)

CIDR defines **IP range size**.

Example: `10.0.0.0/16`

- `/16` = first 16 bits fixed
- Remaining bits used for hosts

### Common CIDR Blocks in AWS

| CIDR | Total IPs | Usage                  |
| ---- | --------- | ---------------------- |
| /16  | 65,536    | VPC                    |
| /24  | 256       | Subnet                 |
| /28  | 16        | Minimum allowed by AWS |

📌 AWS Limits:

- ❌ Smaller than `/28` not allowed
- ❌ Larger than `/16` not allowed for VPC

---

## 🧩 Subnetting Basics

Subnetting divides a large network into smaller networks.

Example:

```
VPC: 10.0.0.0/16

Subnets:
- `10.0.1.0/24` → Public
- `10.0.2.0/24` → Private
- `10.0.3.0/24` → Database
```

### Important Rules

- One subnet belongs to **one AZ only**
- Subnets cannot span AZs
- AWS reserves **5 IPs per subnet**

Usable IPs in `/24`:

```
256 - 5 = 251 usable IPs
```

---

## 🛣️ Routing Fundamentals

A **route table** decides where traffic goes.

### Example Route Table

| Destination | Target           |
| ----------- | ---------------- |
| 10.0.0.0/16 | local            |
| 0.0.0.0/0   | Internet Gateway |

### Meaning

- `local` → internal VPC traffic
- `0.0.0.0/0` → anywhere (internet)

📌 Public subnet = route to **Internet Gateway**

---

## 🔐 Firewalls in AWS

### Security Groups (Stateful)

- Instance-level
- Allow rules only
- If inbound allowed → outbound automatically allowed

### NACLs (Stateless)

- Subnet-level
- Allow + Deny rules
- Inbound & outbound rules required

| Feature | Security Group | NACL      |
| ------- | -------------- | --------- |
| Scope   | Instance       | Subnet    |
| Type    | Stateful       | Stateless |
| Default | Deny inbound   | Allow all |

---

## 🌍 Public vs Private Subnet (CRITICAL DISTINCTION)

### ❌ What does NOT make a subnet public

- Auto-assign public IP ❌
- Subnet name ❌

### ✅ What makes a subnet public

```
Route table → 0.0.0.0/0 → Internet Gateway
```

📌 Auto-assign public IP only gives EC2 a public IP.
It does **not** provide internet access by itself.

---

## 🧠 Why `/24` Is Commonly Used for Subnets

Reasons:

1. Enough IPs (251 usable)
2. Clean separation of layers
3. Easy troubleshooting
4. Scales well within `/16` VPC
5. Industry standard & interview-safe

📌 Rule of thumb:

```
/16 → VPC
/24 → Subnets
```

---

## ✅ Phase 0 Summary Checklist

- [x] Understand IP addressing
- [x] Understand CIDR notation
- [x] Know public vs private IP
- [x] Understand subnetting
- [x] Know routing fundamentals
- [x] Understand AWS firewall models
- [x] Clear on what makes a subnet public

---

## 🎯 Interview-Ready Statements

- “A subnet is public only if it has a route to an Internet Gateway.”
- “Auto-assign public IP does not make a subnet public.”
- “High availability is achieved using multiple subnets across AZs.”

---

## 🚀 Next Phase

**Phase 1: Creating a Custom VPC (Console + CLI)**

---
