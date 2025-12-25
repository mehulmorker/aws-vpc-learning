# Phase 4: EC2 Networking Reality Check

(Public vs Private Subnets in Action)

## 🎯 Phase Goal

This phase validates VPC networking concepts by launching EC2 instances in **public and private subnets** and observing real connectivity behavior.

After completing this phase, you will:

- Launch EC2 in public and private subnets
- Understand **why SSH works or fails**
- Learn **Public IP vs Elastic IP**
- Understand **ENI (Elastic Network Interface)**
- Debug EC2 networking issues logically

---

## 🧠 Internet-to-EC2 Connectivity Model (Must Remember)

For **internet → EC2 (SSH / HTTP)** access to work, **ALL** of the following must be true:

1. EC2 is in a **public subnet**
2. Subnet route table has:
   ```
   0.0.0.0/0 → Internet Gateway
   ```
3. EC2 has a **Public IP or Elastic IP**
4. Security Group allows inbound traffic
5. NACL allows traffic (default allows)

❌ If any one fails → no connectivity

---

## 🖥️ Hands-On: Launch EC2 in Public Subnet (Console)

### Instance Configuration

- Name: `public-ec2`
- AMI: Amazon Linux
- Instance type: `t2.micro`
- Key pair: Create or select one

### Network Settings

- VPC: `my-custom-vpc`
- Subnet: `public-subnet-1a`
- Auto-assign public IP: **Enabled**
- Security Group:
- Allow SSH (22) from **your IP**

Launch the instance.

---

## ✅ Verify Public EC2 Connectivity

From your local machine:

```bash
ssh -i your-key.pem ec2-user@<PUBLIC_IP>
```

SSH should succeed.

### Why It Works

- Subnet has IGW route
- Instance has public IP
- Security Group allows SSH

---

## 🖥️ Hands-On: Launch EC2 in Private Subnet

Launch another EC2 with:

- Name: `private-ec2`
- VPC: `my-custom-vpc`
- Subnet: `private-subnet-1b`
- Auto-assign public IP: **Disabled**
- Same Security Group (SSH allowed)

Launch instance.

---

## ❌ Expected Behavior: Private EC2 SSH Failure

Attempt SSH:

```bash
ssh -i your-key.pem ec2-user@<PRIVATE_IP>
```

Result: ❌ SSH fails (timeout)

### Why This Is Correct

- No public IP
- No IGW route
- Instance is intentionally isolated

📌 Security Groups do not create connectivity.

---

## 🌍 Elastic IP (EIP)

### What Is an Elastic IP?

- Static public IPv4 address
- Belongs to your AWS account
- Can be attached/detached from EC2

### Problem It Solves

- Public IP does not change on stop/start
- Enables IP whitelisting
- Stable access endpoint

### Hands-On: Allocate & Attach Elastic IP

1. **EC2 → Elastic IPs**
2. **Allocate Elastic IP**
3. **Associate with `public-ec2`**
4. SSH again using the Elastic IP.

---

## 🔌 Elastic Network Interface (ENI)

Every EC2 instance has at least one ENI.

### ENI Contains:

- Private IP
- Public / Elastic IP
- Security Groups
- MAC address

📌 **Important:**

> Networking belongs to ENI, not the EC2 instance.

This explains:

- Multiple network interfaces per EC2
- ENI attach/detach behavior
- Advanced networking patterns

---

## 🧑‍💻 CLI Verification

### Describe EC2 Instances

```bash
aws ec2 describe-instances \
  --query "Reservations[*].Instances[*].{Name:Tags[0].Value,PrivateIP:PrivateIpAddress,PublicIP:PublicIpAddress,Subnet:SubnetId}"
```

### Describe ENIs

```bash
aws ec2 describe-network-interfaces \
  --query "NetworkInterfaces[*].{ENI:NetworkInterfaceId,PrivateIP:PrivateIpAddress,PublicIP:Association.PublicIp}"
```

---

## 🧠 Common Debug Scenarios

| Symptom                 | Likely Cause                    |
| ----------------------- | ------------------------------- |
| SSH timeout             | No IGW route or no public IP    |
| SSH refused             | Security Group misconfiguration |
| Public IP changed       | No Elastic IP                   |
| Private EC2 no internet | No NAT Gateway (next phase)     |

---

## 🎯 Interview-Ready Statements

- "Security Groups do not create connectivity; routing and IP addressing do."
- "Private subnets intentionally block inbound internet traffic."
- "Elastic IP provides a stable public endpoint."
- "All networking properties belong to the ENI."

---

## ✅ Phase 4 Summary Checklist

- [x] Launch EC2 in public subnet
- [x] Verify SSH connectivity
- [x] Launch EC2 in private subnet
- [x] Observe expected isolation
- [x] Understand Elastic IP usage
- [x] Understand ENI ownership of networking
- [x] Debug EC2 connectivity logically
