# Phase 1: Creating Your First Custom VPC (Console + CLI)

## 🎯 Phase Goal

This phase introduces the foundation of AWS networking by creating a **Custom VPC**.
After completing this phase, you will:

- Understand **Default VPC vs Custom VPC**
- Create a **production-ready custom VPC**
- Configure **DNS settings correctly**
- Verify everything using **AWS CLI**

---

## 🧠 What Is a VPC?

A **Virtual Private Cloud (VPC)** is a logically isolated private network inside AWS where you launch resources such as EC2, RDS, ECS, etc.

Think of a VPC as:

> Your own private data center inside AWS.

---

## 🔍 Default VPC vs Custom VPC

### Default VPC (Auto-Created by AWS)

Characteristics:

- CIDR: `172.31.0.0/16`
- Subnets created in **every AZ**
- Internet Gateway attached by default
- Auto-assign public IP enabled
- Works out-of-the-box

### Why Default VPC Is NOT Recommended

- No control over CIDR planning
- Not secure by design
- Bad practice for production
- Interview red flag

📌 **Industry Rule**

> Always use **Custom VPC** for real projects.

---

## 🏗️ Hands-On: Create a Custom VPC (AWS Console)

### Step-by-Step

1. Go to **AWS Console → VPC**
2. Click **Create VPC**
3. Select **VPC only**

### Configuration

- **Name**: `my-custom-vpc`
- **IPv4 CIDR**: `10.0.0.0/16`
- **Tenancy**: Default

Click **Create VPC**

✅ You now have a **blank, isolated private network**.

---

## ⚙️ Enable DNS Settings (CRITICAL STEP)

By default, DNS settings may not be enabled.

### Steps

1. Select your VPC → **Actions**
2. Click **Edit VPC settings**
3. Enable:
   - ✅ DNS resolution
   - ✅ DNS hostnames

📌 Why this matters:

- EC2 instances need DNS names
- Required for ALB, ECS, EKS
- Missing this causes silent failures later

---

## 🧑‍💻 Hands-On: Verify VPC Using AWS CLI

Run:

```bash
aws ec2 describe-vpcs \
  --filters Name=tag:Name,Values=my-custom-vpc
```

You should see:

- CIDR: `10.0.0.0/16`
- State: `available`

---

### 🔍 View All VPCs (Default vs Custom)

```bash
aws ec2 describe-vpcs \
  --query "Vpcs[*].{CIDR:CidrBlock,IsDefault:IsDefault}"
```

This helps you:

- Identify default VPC
- Confirm your custom VPC exists

---

## 🧠 Key Design Decisions (Engineer Mindset)

- `/16` CIDR allows future subnet expansion
- No subnets created yet (intentional)
- No internet access yet (secure by default)
- Everything is explicitly controlled

📌 **This is how real production VPCs are designed.**

---

## ⚠️ Common Beginner Mistakes

- ❌ Using default VPC in production
- ❌ Forgetting to enable DNS hostnames
- ❌ Choosing random CIDR blocks
- ❌ Creating subnets without planning

---

## 🎯 Interview-Ready Statements

- "A custom VPC gives full control over CIDR, routing, and security."
- "Default VPC is suitable only for quick testing."
- "DNS hostnames are required for most AWS managed services."

---

## ✅ Phase 1 Summary Checklist

- [x] Understand what a VPC is
- [x] Know default vs custom VPC differences
- [x] Created a custom VPC
- [x] Enabled DNS resolution & hostnames
- [x] Verified VPC via AWS CLI
