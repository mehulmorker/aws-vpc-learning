# Phase 2: Subnets & Availability Zones (Public vs Private Design)

## 🎯 Phase Goal

This phase focuses on designing and creating **subnets** inside a VPC using correct **CIDR planning** and **Availability Zone (AZ)** isolation.

After completing this phase, you will:

- Understand **Availability Zones** deeply
- Design **public and private subnets**
- Create subnets using **AWS Console and CLI**
- Understand what actually makes a subnet public or private
- Avoid common subnet design mistakes

---

## 🧠 Availability Zones (AZs)

### What Is an AZ?

- A **Region** is a geographical area (e.g., `ap-south-1`)
- An **Availability Zone** is an isolated data center inside a region
- AZs are designed for **fault isolation**

📌 **Golden Rule**

> A subnet can belong to **only one Availability Zone**

High availability is achieved by:

- Creating **multiple subnets across multiple AZs**
- Deploying resources across those subnets

---

## 🧩 Subnet Planning (Before Creation)

VPC CIDR: `10.0.0.0/16`

Planned subnets:

| Subnet Name       | Type    | AZ          | CIDR        |
| ----------------- | ------- | ----------- | ----------- |
| public-subnet-1a  | Public  | ap-south-1a | 10.0.1.0/24 |
| private-subnet-1b | Private | ap-south-1b | 10.0.2.0/24 |

### Why `/24`?

- 256 total IPs
- 251 usable IPs (AWS reserves 5)
- Clean separation
- Industry standard
- Scales well inside `/16`

---

## 🖥️ Hands-On: Create Subnets Using AWS Console

### Create Public Subnet

1. AWS Console → **VPC → Subnets**
2. Click **Create subnet**

**Configuration**

- VPC: `my-custom-vpc`
- Subnet name: `public-subnet-1a`
- AZ: `ap-south-1a`
- CIDR: `10.0.1.0/24`

Click **Create subnet**

---

### Create Private Subnet

Repeat subnet creation with:

- Subnet name: `private-subnet-1b`
- AZ: `ap-south-1b`
- CIDR: `10.0.2.0/24`

Click **Create subnet**

---

## 🌐 Auto-Assign Public IPv4 (Important Setting)

### What Is Auto-Assign Public IP?

- Automatically assigns a **public IP** to EC2 launched in the subnet

### Important Clarification

❌ Auto-assign public IP does **NOT** make a subnet public  
✅ A subnet is public **only if its route table has**:

```
0.0.0.0/0 → Internet Gateway
```

### Best Practice

| Subnet Type | Auto-Assign Public IP |
| ----------- | --------------------- |
| Public      | Enabled               |
| Private     | Disabled              |

---

### Enable Auto-Assign Public IP (Console)

1. Select `public-subnet-1a`
2. Actions → **Edit subnet settings**
3. Enable **Auto-assign public IPv4**
4. Save

---

## 🧑‍💻 Hands-On: Create Subnets Using AWS CLI

### Create Public Subnet

```bash
aws ec2 create-subnet \
  --vpc-id vpc-XXXX \
  --cidr-block 10.0.1.0/24 \
  --availability-zone ap-south-1a \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=public-subnet-1a}]'
```

### Enable Auto-Assign Public IP (CLI)

```bash
aws ec2 modify-subnet-attribute \
  --subnet-id subnet-XXXX \
  --map-public-ip-on-launch
```

### Create Private Subnet

```bash
aws ec2 create-subnet \
  --vpc-id vpc-XXXX \
  --cidr-block 10.0.2.0/24 \
  --availability-zone ap-south-1b \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=private-subnet-1b}]'
```

---

## 🔍 Verify Subnets Using CLI

```bash
aws ec2 describe-subnets \
  --filters Name=vpc-id,Values=vpc-XXXX \
  --query "Subnets[*].{Name:Tags[0].Value,CIDR:CidrBlock,AZ:AvailabilityZone}"
```

---

## ⚠️ Critical Design Insights (Must Remember)

- Subnets are not inherently public or private
- Route tables determine subnet behavior
- Auto-assign public IP ≠ internet access
- NAT Gateway is for private subnet outbound access
- AZ isolation enables fault tolerance

---

## ⚠️ Common Mistakes

- ❌ Assuming subnet name defines behavior
- ❌ Forgetting AZ restriction
- ❌ Enabling public IPs in private subnets
- ❌ Poor CIDR planning

---

## 🎯 Interview-Ready Statements

- "A subnet is public only if it has a route to an Internet Gateway."
- "Auto-assign public IP does not provide internet access."
- "High availability is achieved using multiple subnets across AZs."
- "/24 is the most common subnet size in AWS."

---

## ✅ Phase 2 Summary Checklist

- [x] Understand Availability Zones
- [x] Plan subnet CIDR ranges
- [x] Create public & private subnets
- [x] Configure auto-assign public IP correctly
- [x] Verify subnet creation via CLI
- [x] Understand what makes a subnet public
