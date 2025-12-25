# Phase 10: VPC Flow Logs

(Observability, Debugging & Traffic Visibility)

## 🎯 Phase Goal

This phase focuses on **seeing and proving network behavior**, instead of guessing.

After completing this phase, you will be able to:

- Enable **VPC Flow Logs**
- Capture traffic at **VPC / Subnet / ENI** level
- Send logs to **CloudWatch Logs**
- Read and interpret **ACCEPT / REJECT** decisions
- Debug real networking issues with evidence
- Know when Flow Logs help — and when they don’t

💰 **Cost**

- CloudWatch Logs ingestion (minimal for labs)
- Safe if cleaned up after testing

---

## 🧠 Why VPC Flow Logs Matter

Without Flow Logs:

> “SG looks correct… route table looks correct… not sure why traffic fails.”

With Flow Logs:

> “Traffic was **REJECTED at subnet level**.”

Flow Logs convert **guesswork into proof**.

---

## 🧩 What Are VPC Flow Logs?

VPC Flow Logs capture **metadata** about IP traffic, including:

- Source IP
- Destination IP
- Source port
- Destination port
- Protocol
- ACCEPT or REJECT
- Network interface ID

❌ No packet payload  
❌ No application-level data

---

## 🧪 Flow Log Levels

Flow Logs can be enabled at:

| Level  | Use Case                                    |
| ------ | ------------------------------------------- |
| VPC    | High-level visibility                       |
| Subnet | Subnet-level debugging                      |
| ENI    | Instance-specific debugging (best for labs) |

📌 **ENI-level logs are the most precise.**

---

## 🏗️ Architecture

```
EC2 Instance
|
| Traffic metadata
v
VPC Flow Logs
|
v
CloudWatch Logs
```

---

## 🟩 STEP 1: Create IAM Role for Flow Logs

Flow Logs require permission to write to CloudWatch.

**IAM → Roles → Create role**

| Field          | Value                    |
| -------------- | ------------------------ |
| Trusted entity | AWS service              |
| Use case       | VPC Flow Logs            |
| Permissions    | CloudWatchLogsFullAccess |
| Role name      | `vpc-flow-logs-role`     |

Create role.

---

## 🟩 STEP 2: Create CloudWatch Log Group

**CloudWatch → Logs → Log groups → Create log group**

| Field     | Value            |
| --------- | ---------------- |
| Name      | `/vpc/flow-logs` |
| Retention | 1 day (lab-safe) |

---

## 🟩 STEP 3: Enable Flow Logs (ENI-Level)

**VPC → Network Interfaces**

1. Select ENI attached to your EC2
2. Actions → **Create flow log**

Fill details:

| Field       | Value                |
| ----------- | -------------------- |
| Filter      | All                  |
| Destination | CloudWatch Logs      |
| Log group   | `/vpc/flow-logs`     |
| IAM role    | `vpc-flow-logs-role` |
| Log format  | Default              |

Create flow log.

⏳ Wait 1–2 minutes for logs to appear.

---

## 🟩 STEP 4: Generate Traffic

From EC2:

```bash
ping 8.8.8.8        # Likely REJECT (no internet)
aws s3 ls           # ACCEPT (via VPC endpoint)
ssh localhost
```

This creates both ACCEPT and REJECT entries.

---

## 🟩 STEP 5: View Flow Logs

**CloudWatch → Logs → Log groups → `/vpc/flow-logs`**

Open the latest log stream.

### Example entries:

```
srcaddr=10.0.1.10 dstaddr=10.1.1.15 srcport=53241 dstport=22 protocol=6 action=ACCEPT
```

```
srcaddr=10.0.1.10 dstaddr=8.8.8.8 dstport=53 protocol=17 action=REJECT
```

---

## 🧠 How to Read Flow Logs (Critical Skill)

### Key fields:

- `srcaddr` → source IP
- `dstaddr` → destination IP
- `dstport` → destination port
- `protocol` → TCP (6), UDP (17)
- `action` → ACCEPT or REJECT

### Interpretation

- ACCEPT → SG and NACL allowed traffic
- REJECT → SG or NACL blocked traffic

📌 Route table issues usually result in no logs, not REJECT.

---

## 🚫 What Flow Logs Cannot Tell You

| Issue                | Flow Logs Help? |
| -------------------- | --------------- |
| Security Group block | ✅ Yes          |
| NACL block           | ✅ Yes          |
| Routing missing      | ❌ No           |
| DNS failure          | ❌ No           |
| IAM permission issue | ❌ No           |

Understanding this boundary is interview critical.

---

## 🎯 Real Debug Scenarios

### SSH Timeout

- Flow Log shows REJECT → SG or NACL issue

### No Flow Logs at All

- Routing problem
- Packet never reached ENI

### Ping Works, SSH Fails

- ICMP allowed
- TCP 22 blocked (visible in logs)

---

## 🧠 One Mental Model (Memorize)

> Flow Logs show who talked to whom — not why the application failed.

---

## 🧹 Cleanup (IMPORTANT)

To avoid unnecessary cost:

- Delete Flow Log
- Delete CloudWatch Log Group
- Delete IAM role (optional)

---

## ✅ Phase 10 Summary

- [x] You enabled VPC Flow Logs correctly
- [x] You captured ACCEPT and REJECT traffic
- [x] You learned evidence-based debugging
- [x] You now know when Flow Logs are useful
- [x] You completed the full VPC learning path
