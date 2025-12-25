# Phase 5: NAT Gateway

(Private Subnet → Internet Access | Outbound Only)

## 🎯 Phase Goal

This phase explains how **private subnets access the internet securely** using a **NAT Gateway**, without exposing resources to inbound traffic.

After completing this phase, you will:

- Understand **why NAT Gateway exists**
- Clearly differentiate **Internet Gateway vs NAT Gateway**
- Enable **outbound-only internet access** for private subnets
- Configure routing correctly
- Understand **pricing implications**
- Perform **safe cleanup** to avoid unexpected costs

---

## 🧠 The Problem NAT Gateway Solves

Current state:

- Public subnet → internet access works
- Private subnet → no internet access

But private instances often need to:

- Download OS updates
- Pull Docker images
- Access external APIs
- Send logs/metrics outside AWS

❌ We do NOT want:

- Public IPs on private EC2
- Inbound internet access

👉 **NAT Gateway solves this exact problem.**

---

## 🌐 What Is a NAT Gateway?

A **NAT (Network Address Translation) Gateway**:

- Allows **private subnet → internet** traffic
- Blocks **internet → private subnet** traffic
- Performs **many-to-one NAT**
- Is fully **managed and scalable**

### Key Rules

- NAT Gateway **must be in a public subnet**
- NAT Gateway **requires an Elastic IP**
- Private subnet routes `0.0.0.0/0` → NAT Gateway
- NAT Gateway is **AZ-specific**

---

## 🔄 Internet Gateway vs NAT Gateway

| Feature          | Internet Gateway   | NAT Gateway        |
| ---------------- | ------------------ | ------------------ |
| Direction        | Inbound + Outbound | Outbound only      |
| Used by          | Public subnets     | Private subnets    |
| Public IP on EC2 | Required           | Not required       |
| Exposure         | Internet-facing    | Internet-protected |

📌 Interview line:

> “Public subnets use Internet Gateway, private subnets use NAT Gateway.”

---

## 🖥️ Hands-On (Short & Controlled): Create NAT Gateway

> ⚠️ **NAT Gateway is NOT free-tier eligible.**  
> This hands-on should last **10–15 minutes only**, followed by cleanup.

---

### Step 1: Allocate Elastic IP

**EC2 → Elastic IPs → Allocate Elastic IP**

- Domain: VPC
- Name: `nat-eip`

📌 This EIP represents the **outbound internet identity** of private subnets.

---

### Step 2: Create NAT Gateway

**VPC → NAT Gateways → Create NAT Gateway**

**Configuration**

- Name: `my-nat-gw`
- Subnet: `public-subnet-1a`
- Elastic IP: `nat-eip`

⏳ Wait until status becomes **Available**.

---

## 🛣️ Route Private Subnet Traffic via NAT

### Step 3: Create Private Route Table

**VPC → Route Tables → Create**

- Name: `private-rt`
- VPC: `my-custom-vpc`

### Step 4: Add NAT Route

- Destination: `0.0.0.0/0`
- Target: NAT Gateway (`my-nat-gw`)

---

### Step 5: Associate with Private Subnet

- Route table: `private-rt`
- Subnet association: `private-subnet-1b`

✅ Private subnet now has **outbound internet access**.

---

## ✅ Testing (Expected Behavior)

SSH flow (Bastion pattern):

```
Your PC → public-ec2 → private-ec2
```

From `private-ec2`, test:

```bash
curl https://aws.amazon.com
```

or

```bash
ping -c 2 google.com
```

### Expected Results

- ✅ Outbound internet access works
- ❌ Inbound internet access still blocked

This is correct and secure behavior.

---

## 💰 Pricing (VERY IMPORTANT)

### NAT Gateway Cost (Not Free Tier)

NAT Gateway pricing includes:

- Hourly charge (as long as NAT exists)
- Data processing charge (per GB)

📌 **Even if:**

- No EC2 traffic
- NAT is idle
  👉 **You are still charged hourly**

### Typical Short Test Cost

10–15 minutes: ₹5–₹15 (approx)  
(varies by region)

### Elastic IP Cost

- ✅ Free when attached
- ❌ Charged if allocated but unattached

---

## 🧹 Mandatory Cleanup (DO THIS IMMEDIATELY)

⚠️ **Skipping cleanup = ongoing charges**

### Delete Resources in THIS ORDER

**1️⃣ Delete NAT Gateway**

- VPC → NAT Gateways → `my-nat-gw` → Delete
- Wait until status = `Deleted`

**2️⃣ Delete Private Route Table**

- Disassociate `private-subnet-1b`
- Delete `private-rt`

**3️⃣ Release Elastic IP**

- EC2 → Elastic IPs → `nat-eip` → Release

---

## 🧠 Engineer-Level Insights

- NAT Gateway is AZ-specific
- Production HA pattern:
  - One NAT Gateway per AZ
  - Private subnets route to NAT in same AZ
- NAT Gateway is preferred over NAT Instance in production
- NAT Gateway is never free-tier eligible

---

## ⚠️ Common Mistakes

- ❌ Creating NAT Gateway and forgetting to delete it
- ❌ Leaving Elastic IP unattached
- ❌ Placing NAT Gateway in private subnet
- ❌ Routing private subnet directly to IGW

---

## 🎯 Interview-Ready Statements

- "NAT Gateway provides outbound-only internet access for private subnets."
- "Private subnets should never have direct IGW routes."
- "NAT Gateway is AZ-specific and not free-tier eligible."
- "Security Groups don't create connectivity; routing does."

---

## ✅ Phase 5 Summary Checklist

- [x] Understand NAT Gateway purpose
- [x] Differentiate IGW vs NAT
- [x] Enable outbound internet for private subnet
- [x] Understand pricing impact
- [x] Perform safe cleanup
- [x] Follow bastion host access pattern
