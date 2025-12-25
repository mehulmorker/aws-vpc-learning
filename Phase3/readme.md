# Phase 3: Internet Gateway & Route Tables

(Making a Subnet Truly Public)

## 🎯 Phase Goal

This phase explains **how internet connectivity actually works inside a VPC**.

After completing this phase, you will:

- Understand the role of **Internet Gateway (IGW)**
- Understand **Route Tables** and traffic flow
- Make a subnet **truly public**
- Clearly identify why internet access works or fails
- Perform all steps using **AWS Console and AWS CLI**

---

## 🌐 Internet Gateway (IGW)

### What Is an Internet Gateway?

An **Internet Gateway** is a managed AWS component that:

- Enables **VPC → Internet** traffic
- Enables **Internet → VPC** traffic
- Performs **1:1 NAT** for instances with public IPv4 addresses

### Key Characteristics

- One IGW per VPC
- Must be **attached to a VPC**
- Stateless and horizontally scalable
- Without an IGW, internet access is impossible (even with public IPs)

📌 Important:

> IGW alone does nothing unless traffic is routed to it.

---

## 🛣️ Route Tables (The Traffic Control Plane)

A **Route Table** defines how traffic is directed.

Each route contains:

- **Destination CIDR**
- **Target** (local, IGW, NAT Gateway, VPC peering, etc.)

### Default Route Table (Main Route Table)

Every VPC has a **main route table** with:

```
10.0.0.0/16 → local
```

This allows **internal VPC communication only**.

---

## 🧠 What Makes a Subnet Public?

❌ Not subnet name  
❌ Not auto-assign public IP

✅ A subnet is public **only if**:

```
Route table → 0.0.0.0/0 → Internet Gateway
```

📌 Route table association defines subnet behavior.

---

## 🖥️ Hands-On: Create Internet Gateway (Console)

### Steps

1. AWS Console → **VPC → Internet Gateways**
2. Click **Create internet gateway**
3. Name: `my-igw`
4. Create

### Attach IGW to VPC

1. Select `my-igw`
2. Actions → **Attach to VPC**
3. Choose `my-custom-vpc`
4. Attach

✅ The VPC is now capable of internet connectivity.

---

## 🖥️ Hands-On: Create Public Route Table (Console)

### Step 1: Create Route Table

1. VPC → **Route Tables**
2. Click **Create route table**
3. Name: `public-rt`
4. VPC: `my-custom-vpc`
5. Create

---

### Step 2: Add Internet Route

1. Select `public-rt`
2. Routes → **Edit routes**
3. Add route:

   - Destination: `0.0.0.0/0`
   - Target: Internet Gateway (`my-igw`)

4. Save routes

---

### Step 3: Associate Route Table with Public Subnet

1. Select `public-rt`
2. Subnet associations → **Edit associations**
3. Select `public-subnet-1a`
4. Save

✅ `public-subnet-1a` is now a **true public subnet**.

---

## 🔒 What About the Private Subnet?

Private subnet behavior:

- ❌ No IGW route
- ❌ No direct internet access
- ✅ Fully isolated

📌 Private subnets access the internet later via **NAT Gateway**.

---

## 🧑‍💻 Hands-On: Internet Gateway (AWS CLI)

### Create IGW

```bash
aws ec2 create-internet-gateway \
  --tag-specifications 'ResourceType=internet-gateway,Tags=[{Key=Name,Value=my-igw}]'
```

### Attach IGW to VPC

```bash
aws ec2 attach-internet-gateway \
  --internet-gateway-id igw-XXXX \
  --vpc-id vpc-XXXX
```

---

## 🧑‍💻 Hands-On: Route Table (AWS CLI)

### Create Route Table

```bash
aws ec2 create-route-table \
  --vpc-id vpc-XXXX \
  --tag-specifications 'ResourceType=route-table,Tags=[{Key=Name,Value=public-rt}]'
```

### Add Internet Route

```bash
aws ec2 create-route \
  --route-table-id rtb-XXXX \
  --destination-cidr-block 0.0.0.0/0 \
  --gateway-id igw-XXXX
```

### Associate Route Table with Subnet

```bash
aws ec2 associate-route-table \
  --route-table-id rtb-XXXX \
  --subnet-id subnet-XXXX
```

---

## 🔍 Verification (CLI)

```bash
aws ec2 describe-route-tables \
  --filters Name=vpc-id,Values=vpc-XXXX \
  --query "RouteTables[*].{Name:Tags[0].Value,Routes:Routes[*].DestinationCidrBlock}"
```

Expected:

- `public-rt` contains `0.0.0.0/0`
- Main route table contains only `local`

---

## ⚠️ Common Mistakes

- ❌ Creating IGW but not adding route
- ❌ Adding route but not associating subnet
- ❌ Assuming auto-assign public IP is enough
- ❌ Modifying main route table blindly

---

## 🎯 Interview-Ready Statements

- "Internet Gateway enables internet access, but route tables control traffic."
- "A subnet becomes public only when its route table routes traffic to an IGW."
- "A route table can be associated with multiple subnets, but a subnet can only have one route table."

---

## ✅ Phase 3 Summary Checklist

- [x] Understand Internet Gateway behavior
- [x] Create and attach IGW
- [x] Create custom route table
- [x] Add internet route
- [x] Associate route table with subnet
- [x] Verify configuration via CLI
- [x] Clearly identify public vs private subnet behavior
