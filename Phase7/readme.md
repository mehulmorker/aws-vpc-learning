# Phase 7: VPC Peering

(Private Connectivity Between Two VPCs — From Scratch)

## 🎯 Phase Goal

This phase demonstrates how to establish **private, secure connectivity between two VPCs** using **VPC Peering**, without using the public internet.

After completing this phase, you will:

- Build two VPCs from scratch
- Create private EC2 instances in each VPC
- Establish VPC peering
- Configure routing correctly using **default (main) route tables**
- Validate connectivity using private IPs
- Debug real-world failures (ICMP vs SSH)
- Clean up safely to avoid costs

💰 Cost: **₹0 (Free Tier safe)**

---

## 🧠 What Is VPC Peering?

VPC Peering is a **one-to-one private network connection** between two VPCs that:

- Uses AWS internal backbone
- Does not require Internet Gateway or NAT
- Works only with **non-overlapping CIDRs**
- Requires **explicit route table updates on both sides**
- Does **not** support transitive routing

---

## 🏗️ Final Architecture

```
VPC-A (10.0.0.0/16) VPC-B (10.1.0.0/16)

ec2-a (private IP) ───────▶ ec2-b (private IP)
| |
└────── VPC Peering ─────────┘
```

✔ Private IP only
✔ No internet dependency
✔ No public exposure

---

## 🟩 STEP 0: Preconditions

- No default VPC used
- No EC2 instances exist
- No custom route tables exist

Each VPC will use its **default (main) route table**.

---

## 🟩 STEP 1: Create VPC-A

**VPC → Create VPC → VPC only**

| Field | Value         |
| ----- | ------------- |
| Name  | `vpc-a`       |
| CIDR  | `10.0.0.0/16` |

Enable:

- DNS resolution
- DNS hostnames

---

## 🟩 STEP 2: Create Subnet in VPC-A

**VPC → Subnets → Create subnet**

| Field | Value          |
| ----- | -------------- |
| Name  | `vpc-a-subnet` |
| VPC   | `vpc-a`        |
| CIDR  | `10.0.1.0/24`  |

---

## 🟩 STEP 3: Create Security Group for EC2-A

**VPC → Security Groups → Create**

| Field | Value      |
| ----- | ---------- |
| Name  | `sg-vpc-a` |
| VPC   | `vpc-a`    |

Inbound rules:
| Type | Source |
|---|---|
| SSH (22) | `10.1.0.0/16` |
| All ICMP | `10.1.0.0/16` |

Outbound:

- Allow all

---

## 🟩 STEP 4: Launch EC2-A (Private)

**EC2 → Launch instance**

| Field     | Value          |
| --------- | -------------- |
| Name      | `ec2-a`        |
| Subnet    | `vpc-a-subnet` |
| Public IP | ❌ Disabled    |
| SG        | `sg-vpc-a`     |
| Key pair  | `shared-key`   |

---

## 🟩 STEP 5: Create VPC-B

**VPC → Create VPC → VPC only**

| Field | Value         |
| ----- | ------------- |
| Name  | `vpc-b`       |
| CIDR  | `10.1.0.0/16` |

Enable:

- DNS resolution
- DNS hostnames

---

## 🟩 STEP 6: Create Subnet in VPC-B

**VPC → Subnets → Create subnet**

| Field | Value          |
| ----- | -------------- |
| Name  | `vpc-b-subnet` |
| VPC   | `vpc-b`        |
| CIDR  | `10.1.1.0/24`  |

---

## 🟩 STEP 7: Create Security Group for EC2-B

**VPC → Security Groups → Create**

| Field | Value      |
| ----- | ---------- |
| Name  | `sg-vpc-b` |
| VPC   | `vpc-b`    |

Inbound rules:
| Type | Source |
|---|---|
| SSH (22) | `10.0.0.0/16` |
| All ICMP | `10.0.0.0/16` |

Outbound:

- Allow all

---

## 🟩 STEP 8: Launch EC2-B (Private)

| Field     | Value                 |
| --------- | --------------------- |
| Name      | `ec2-b`               |
| Subnet    | `vpc-b-subnet`        |
| Public IP | ❌ Disabled           |
| SG        | `sg-vpc-b`            |
| Key pair  | **Same key as ec2-a** |

⚠️ **Both EC2s must use the same key pair** for SSH.

---

## 🟩 STEP 9: Create VPC Peering Connection

**VPC → Peering Connections → Create**

| Field         | Value            |
| ------------- | ---------------- |
| Name          | `vpc-a-to-vpc-b` |
| Requester VPC | `vpc-a`          |
| Accepter VPC  | `vpc-b`          |
| Account       | Same account     |

---

## 🟩 STEP 10: Accept Peering Connection

**Peering Connections → Actions → Accept request**

Status must be: `Active`

---

## 🟩 STEP 11: Update Route Table (VPC-A)

VPC-A uses **default (main) route table**.

**VPC → Route Tables → filter VPC = vpc-a**

Routes → Edit routes → Add:

| Destination   | Target             |
| ------------- | ------------------ |
| `10.1.0.0/16` | Peering Connection |

---

## 🟩 STEP 12: Update Route Table (VPC-B)

Repeat for VPC-B main route table:

| Destination   | Target             |
| ------------- | ------------------ |
| `10.0.0.0/16` | Peering Connection |

📌 Routes must exist on **both sides**.

---

## 🟩 STEP 13: Test Connectivity

Log into `ec2-a` (via temporary public IP or EC2 Instance Connect Endpoint).

### Test ICMP (network)

```bash
ping 10.1.1.x
```

Expected: `0% packet loss`

### Test SSH (authentication)

```bash
ssh ec2-user@10.1.1.x
```

If prompted, type: `yes`

---

## 🔎 Debug Insight (Real-World)

If ping works but SSH fails:

- Networking is correct
- SSH key mismatch is the cause

SSH requires:

- Same key pair
- Correct username (ec2-user for Amazon Linux)

---

## 🚫 VPC Peering Limitations

- ❌ No overlapping CIDRs
- ❌ No transitive routing
- ❌ Not scalable for many VPCs

📌 Use Transit Gateway for hub-and-spoke designs.

---

## 🎯 Interview-Ready Statements

- "VPC peering requires explicit route table entries on both VPCs."
- "Peering enables private IP communication without IGW or NAT."
- "Ping validates networking; SSH validates authentication."
- "VPC peering does not bypass security groups."

---

## 🧹 Cleanup (Zero Cost)

### Mandatory

- Terminate `ec2-a`
- Terminate `ec2-b`
- Release any Elastic IPs

### Optional

- Delete peering connection
- Remove peering routes
- Delete VPC-B (and VPC-A if resetting)

---

## ✅ Phase 7 Summary Checklist

- [x] Two VPCs created with non-overlapping CIDRs
- [x] Private EC2 in each VPC
- [x] VPC peering active
- [x] Routes added to main route tables
- [x] ICMP + SSH verified
- [x] SSH key issue understood and fixed
- [x] Cleaned up safely
