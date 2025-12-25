# Phase 8: VPC Endpoints

(Private S3 Access Without NAT or Internet Gateway)

## 🎯 Phase Goal

This phase demonstrates how a **private EC2 instance** can access **Amazon S3**:

- Without Internet Gateway
- Without NAT Gateway
- Without public IP
- Using **AWS private backbone only**

By the end of this phase, you will understand:

- Why VPC Endpoints exist
- Gateway vs Interface endpoints
- How S3 Gateway Endpoint actually works
- Why IAM + networking are separate concerns
- How SSM enables access to private EC2
- How to debug real-world failures

💰 **Cost**

- S3 Gateway Endpoint: **Free**
- SSM Interface Endpoints: **Paid (must clean up)**
- EC2: Free tier (if stopped/deleted)

---

## 🧠 The Problem VPC Endpoints Solve

Private subnets:

- ❌ Cannot access internet
- ❌ Cannot reach S3 via public endpoint
- ❌ NAT Gateway is expensive

But real applications **must** access:

- S3
- DynamoDB
- AWS internal services

👉 Routing S3 traffic via the internet is **bad design**.

---

## 🧩 What Is a VPC Endpoint?

A **VPC Endpoint** allows private connectivity between your VPC and AWS services using the AWS backbone.

No:

- Internet Gateway
- NAT Gateway
- Public IP

---

## 🧪 Types of VPC Endpoints (Must Know)

### 1️⃣ Gateway Endpoint

Used for:

- **S3**
- **DynamoDB**

Characteristics:

- Route-table based
- No ENI
- No security group
- Free
- Works via prefix lists

---

### 2️⃣ Interface Endpoint

Used for:

- SSM
- EC2 API
- CloudWatch
- Many AWS services

Characteristics:

- Creates ENI in subnet
- Requires security group
- Uses HTTPS (443)
- **Paid**

---

## 🏗️ Final Architecture

Private EC2
|
| (AWS backbone only)
|
S3 Gateway Endpoint
|
Amazon S3 (Private Bucket)

```

And for access:
```

Laptop → AWS Console → SSM Session Manager → Private EC2

````

---

## 🟩 STEP 1: Create a Private S3 Bucket

**S3 → Create bucket**

| Field | Value |
|---|---|
| Bucket name | `phase8-vpc-endpoint-lab-<unique>` |
| Region | Same as VPC |
| Object ownership | ACLs disabled |
| Block public access | ✅ Block all |
| Encryption | SSE-S3 |

📌 Blocking public access **does NOT block VPC endpoint access**.

---

## 🟩 STEP 2: Baseline Test (Should Fail)

From private EC2:
```bash
aws s3 ls
````

❌ Expected failure

This confirms:

- No internet
- No endpoint yet

---

## 🟩 STEP 3: Create S3 Gateway Endpoint

**VPC → Endpoints → Create endpoint**

| Field            | Value                       |
| ---------------- | --------------------------- |
| Service category | AWS services                |
| Service          | `com.amazonaws.<region>.s3` |
| Endpoint type    | Gateway                     |
| VPC              | Your VPC                    |

### Route Table Selection (Critical)

Select the route table associated with the private subnet

Create endpoint.

---

## 🟩 STEP 4: Verify Route Table Update

Open the private subnet's route table.

You should see:

```
Destination: pl-xxxxxxxx (S3 prefix list)
Target: vpce-xxxxxxxx
```

📌 This route proves S3 traffic is private.

---

## 🟩 STEP 5: Enable Access to Private EC2 Using SSM

### Why SSM Is Required

- EC2 is private
- No SSH
- No public IP

SSM requires:

- IAM permission
- Network connectivity

---

## 🟩 STEP 6: Create IAM Role for SSM

**IAM → Roles → Create role**

| Field          | Value                        |
| -------------- | ---------------------------- |
| Trusted entity | EC2                          |
| Permissions    | AmazonSSMManagedInstanceCore |
| Role name      | `ec2-ssm-role`               |

Attach role to EC2:

- **EC2 → Actions → Modify IAM role**

---

## 🟩 STEP 7: Create SSM Interface Endpoints

Create three Interface Endpoints:

- `com.amazonaws.<region>.ssm`
- `com.amazonaws.<region>.ec2messages`
- `com.amazonaws.<region>.ssmmessages`

### Common settings:

- VPC: your VPC
- Subnet: private subnet
- Security group:
  - Inbound: HTTPS (443) from VPC CIDR
  - Outbound: allow all

📌 These endpoints allow SSM to work without internet.

---

## 🟩 STEP 8: Connect via Session Manager

**EC2 → Instances → Select EC2 → Connect → Session Manager**

If successful:

- You get a shell
- No SSH keys
- No inbound ports

---

## 🟩 STEP 9: Fix IAM Authorization for S3

Initial error:

```
AccessDenied: s3:ListAllMyBuckets
```

This means:

- Networking works
- IAM permissions missing

### Fix (Lab-friendly)

Attach policy to `ec2-ssm-role`:

```
AmazonS3ReadOnlyAccess
```

Wait ~30 seconds.

---

## 🟩 STEP 10: Final Verification

From private EC2:

```bash
aws s3 ls
```

✅ Works

Upload test:

```bash
echo "hello from vpc endpoint" > test.txt
aws s3 cp test.txt s3://<bucket-name>/
```

✅ Works

❌ `curl google.com` still fails

📌 Confirms private S3 access without internet

---

## 🧠 Key Learnings (Very Important)

- VPC Endpoints control network reachability
- IAM controls authorization
- Both are mandatory
- S3 Gateway Endpoints work via route tables
- Blocking public access does not affect endpoint access
- SSM needs IAM + network path (internet OR endpoints)

---

## 🚫 Common Mistakes

| Mistake                                      | Result                |
| -------------------------------------------- | --------------------- |
| Using Interface Endpoint for S3              | Paid + wrong          |
| Not selecting route table                    | Endpoint does nothing |
| Expecting security group on Gateway endpoint | Not applicable        |
| Forgetting IAM permission                    | AccessDenied          |
| Expecting SSM to work without endpoints      | Agent offline         |

---

## 🧹 Cleanup (IMPORTANT – Prevent Cost)

### Must Delete

- EC2 instances
- SSM Interface Endpoints (paid)

### Optional

- S3 bucket
- S3 Gateway Endpoint (free)
- VPC (if resetting)

---

## 🎯 Interview-Ready Statements

- "S3 Gateway Endpoint provides private access without NAT or IGW."
- "Gateway endpoints modify route tables, not ENIs."
- "SSM requires IAM permission and network connectivity."
- "Blocking public access on S3 does not block VPC endpoint access."
- "VPC endpoints reduce cost and attack surface."
