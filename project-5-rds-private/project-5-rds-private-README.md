# Project 5 – Private RDS MySQL Behind a Layered Security Group Chain

![AWS](https://img.shields.io/badge/AWS-RDS%20%7C%20EC2%20%7C%20VPC%20%7C%20SSM-orange) ![Status](https://img.shields.io/badge/status-complete-brightgreen)

## Overview
I deployed an **Amazon RDS MySQL** database in **private subnets** with no public access, and proved that only my web tier can reach it. I connected from a private EC2 instance using **Session Manager** (no SSH, no bastion, no NAT Gateway) and pulled the database password from **Parameter Store** instead of hard-coding it.

**Goal:** Build the data tier the way it is done in production: private, least privilege, no secrets in code, and verified by testing rather than assumed.

---

## Architecture

```
Internet
   │  80/443
   ▼
[ alb-sg ]  Application Load Balancer (public subnets)
   │  80 from alb-sg
   ▼
[ web-sg ]  EC2 web / test instance (private subnet)
   │  3306 from web-sg                    │  443 to VPC endpoints
   ▼                                      ▼
[ portfolio-db-sg ]  RDS MySQL      [ ssm-endpoint-sg ]  SSM interface endpoints
   (private subnets, no public IP)        (ssm, ssmmessages, ec2messages)

Private route table ──► S3 Gateway Endpoint (package repos, free)
```

| Security Group | Inbound Rule | Purpose |
|---|---|---|
| `alb-sg` | 80/443 from `0.0.0.0/0` | Public entry point |
| `web-sg` | 80 from `alb-sg` | Only the ALB can reach web servers |
| `portfolio-db-sg` | 3306 from `web-sg` | Only web-tier instances can reach the DB |
| `ssm-endpoint-sg` | 443 from `web-sg` | Lets private instances talk to Session Manager |

> **Why reference security groups instead of IPs?** Any instance launched into `web-sg` (for example a new instance from my Auto Scaling Group) can reach the database automatically. No rule changes, no hard-coded IPs.

---

## AWS Services Used
- **Amazon RDS (MySQL)**: free tier template, private, no public access
- **Amazon EC2**: Amazon Linux 2023 test instance in a private subnet
- **Amazon VPC**: private subnets, custom private route table, security group chaining
- **VPC Endpoints**: SSM interface endpoints and an S3 gateway endpoint
- **AWS Systems Manager**: Session Manager for shell access and Parameter Store for the DB password
- **AWS IAM**: `ec2-ssm-role` with `AmazonSSMManagedInstanceCore` plus `ssm:GetParameter`

---

## Build Steps (Summary)
1. Created a **DB subnet group** using the private subnets of `aws-portfolio-vpc`.
2. Launched **RDS MySQL** with the free tier template, *Public access = No*, attached to `portfolio-db-sg`.
3. Stored the master password in **Parameter Store** as a `SecureString`.
4. Added `portfolio-db-sg` inbound **MySQL/Aurora 3306 from `web-sg`**.
5. Created SSM interface endpoints (ssm, ssmmessages, ec2messages) with private DNS enabled.
6. Launched a test EC2 instance in a **private subnet** in `web-sg` with the `ec2-ssm-role` instance profile.
7. Connected with **Session Manager**, installed the MariaDB client, and connected to RDS.
8. Ran a **lockdown test** to prove the security group rule is what allows access.
9. Took a **manual snapshot**, then cleaned up billable resources.

---

## Connecting to the Database

Install the client (MariaDB's client works with MySQL):
```bash
sudo dnf install -y mariadb105
```

Connect, pulling the password from Parameter Store at runtime:
```bash
mysql -h <rds-endpoint> -u admin -p"$(aws ssm get-parameter \
  --name "<your-parameter-name>" \
  --with-decryption \
  --query Parameter.Value \
  --output text \
  --region <region>)"
```

> ⚠️ **Security note:** This keeps the password out of my scripts and repo, but it still appears on the command line (visible in the process list). For production I would let `-p` prompt for it, use a MySQL option file with locked-down permissions, or use **IAM database authentication** / **Secrets Manager** with rotation.

Test SQL:
```sql
CREATE DATABASE portfolio;
USE portfolio;
CREATE TABLE visitors (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(50), visited_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP);
INSERT INTO visitors (name) VALUES ('Quell');
SELECT * FROM visitors;
```

---

## Lockdown Test (Proving Least Privilege)

| Step | Action | Result |
|---|---|---|
| 1 | Connected with the 3306 rule in place | ✅ Connected and queried data |
| 2 | Removed the 3306 inbound rule from `portfolio-db-sg` | ⏳ Connection **timed out** |
| 3 | Restored the rule | ✅ Reached the database again |

**Reading the errors:**
- **Timeout = network layer.** A security group doesn't reject traffic, it **silently drops** it. The client waits for a reply that never comes, so the problem is a security group, NACL, route, or endpoint.
- **Access denied = database layer.** MySQL had to receive the request to reject it, so the network path works. The problem is the username or password.
- **"Can't connect to local MySQL server through socket" = command problem.** No `-h` host was passed (an empty variable), so the client looked for a database on the instance itself.

---

## Troubleshooting Log

| # | Issue | Root Cause | Fix |
|---|---|---|---|
| 1 | Cost estimate showed ~$200/month | Production template selected | Switched to the **Free tier** template |
| 2 | DB security group allowed my home IP | Wrong source for a private database | Changed the source to **`web-sg`** |
| 3 | Test EC2 in the wrong AZ with a public IP; Session Manager wouldn't connect | Public IP is useless in a private subnet with no IGW route; SSM had no path | Rebuilt the instance in the correct private subnet; added SSM interface endpoints |
| 4 | `dnf install` timed out reaching the Amazon Linux repos in S3 | The VPC had a **separate custom private route table** (not the main one). The S3 gateway endpoint route lived on it, but my private subnets weren't associated with it, so they fell back to the main route table | Found the route table holding the `pl-… → vpce-…` route and **associated the private subnets** with it |
| 5 | `mysql: command not found` | The package installs the client as `mariadb` | Used `mariadb` / confirmed with `rpm -ql mariadb105` |
| 6 | Socket error | `-h` endpoint missing (new Session Manager shell, empty variable) | Re-set the endpoint variable and checked it with `echo` |
| 7 | Access denied after restoring the rule | Login issue, not network | Used the Parameter Store command and checked the master username |

---

## Key Concepts I Learned

**Security groups are stateful.**
My EC2 instance *starts* the connection, so it needs outbound permission. `web-sg`'s default outbound "allow all" covers that. The database's **reply** comes back automatically, so `portfolio-db-sg` needs **no outbound rule**. (Network ACLs are stateless and would need ephemeral ports 1024–65535.)

**Who checks what.**
The EC2 instance (wearing `web-sg`) starts the connection. `portfolio-db-sg` checks it on the way in and allows it because the source is `web-sg`.

**Gateway endpoints work through route tables.**
An S3 gateway endpoint adds a prefix-list route to *specific* route tables. A subnet only uses it if it is associated with one of those tables. Subnets with no explicit association use the **main** route table. Interface endpoints (like SSM) are ENIs with private IPs, so they work through DNS and security groups instead.

**Manual SG chaining vs. the RDS "Connect to EC2" shortcut.**
The RDS console can wire up an existing instance by creating extra auto-named groups (`ec2-rds-x` / `rds-ec2-x`). I built the chain myself because it covers every instance in `web-sg` (including future ASG instances), is easier to explain, and maps cleanly to Terraform.

---

## Cost & Cleanup
- RDS free tier template; **manual snapshot kept** for later (watch snapshot storage beyond the free tier allowance)
- **Deleted:** RDS instance, test EC2 instance, the 3 SSM interface endpoints (billed hourly)
- **Kept (free):** S3 gateway endpoint, route table associations, security groups, IAM role, Parameter Store entry, DB subnet group

---

## Next Steps
- Rebuild this tier in **Terraform** (Day 11)
- Move the password to **Secrets Manager** with automatic rotation
- Try **IAM database authentication** to remove passwords entirely
- Enable **Multi-AZ** and test failover using the cluster endpoint
- Connect the ALB/ASG web tier to the database for a full three-tier app
