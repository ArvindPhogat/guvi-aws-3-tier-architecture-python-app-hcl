# AWS Three-Tier Web Application Architecture

A production-grade, highly available **Three-Tier Web Application** deployed on Amazon Web Services (**Asia Pacific Mumbai — `ap-south-1`**)[cite: 1]. This project decouples the **Presentation (Web)**, **Application (Backend API)**, and **Persistence (Database)** layers across two Availability Zones (**`ap-south-1a`** and **`ap-south-1b`**) inside VPC `vpc-0d5364775e5b6b765` using custom VPC networking, chained Security Groups, dual Application Load Balancers, `systemd`-managed Gunicorn workers, and EC2 Auto Scaling[cite: 1].

## Architecture Overview

```text
                       [ Internet Users ]
                                │
                        HTTP :80 / HTTPS :443
                                ▼
               ┌─────────────────────────────────┐
               │   Internet-Facing Public ALB    │
               │        (web-public-alb)         │
               └────────────────┬────────────────┘
                                │ HTTP :80
                 ┌──────────────┴──────────────┐
                 ▼                             ▼
       ┌───────────────────┐         ┌───────────────────┐
       │ Web EC2 (1a)      │         │ Web EC2 (1b)      │
       │ Nginx Reverse Prx │         │ Nginx Reverse Prx │
       └─────────┬─────────┘         └─────────┬─────────┘
                 └──────────────┬──────────────┘
                                │ HTTP :80 (/api/*)
               ┌────────────────▼────────────────┐
               │      Internal Application LB    │
               │        (app-internal-alb)       │
               └────────────────┬────────────────┘
                                │ TCP :5000
                 ┌──────────────┴──────────────┐
                 ▼                             ▼
       ┌───────────────────┐         ┌───────────────────┐
       │ App EC2 (1a)      │         │ App EC2 (1b)      │
       │  Flask + Gunicorn │         │  Flask + Gunicorn │
       └─────────┬─────────┘         └─────────┬─────────┘
                                │ MySQL TCP :3306
                                ▼
                      ┌───────────────────┐
                      │  Amazon RDS MySQL │
                      │  database-1 (1a)  │
                      │   (feedbackdb)    │
                      └───────────────────┘
```

## Key Architectural Highlights

* **Multi-AZ Compute & Load Balancing:** Web and Application tiers are distributed across `ap-south-1a` and `ap-south-1b` behind Public (`web-public-alb`) and Internal (`app-internal-alb`) ALBs to eliminate single points of failure.
* **Defense-in-Depth Security:** Tier-to-tier Security Group chaining (`app-sg` $\rightarrow$ `db-tier-sg`) ensures neither the Flask application (`:5000`) nor MySQL (`:3306`) is exposed to the public internet.
* **Bastion-Less Administration:** EC2 instances use IAM roles with `AmazonSSMManagedInstanceCore` for encrypted shell access via AWS Systems Manager Session Manager without opening port `22`.
* **Process Resilience:** Flask runs behind **Gunicorn** managed as a `systemd` service (`flaskapp.service`) for automatic startup on boot and crash recovery.
* **Horizontal Elasticity:** Launch Templates and Auto Scaling Groups (ASGs) scale Web and App tiers dynamically across `ap-south-1a` and `ap-south-1b` using a `60%` average CPU utilization target-tracking policy[cite: 1].

## Network & IPv4 CIDR Design

* **Region:** Asia Pacific (Mumbai) — `ap-south-1`
* **VPC ID / Name:** `vpc-0d5364775e5b6b765` (`project-wbs` — `10.0.0.0/16`, 65,536 total IPv4 addresses)
* **Internet Gateway:** `igw-project-wbs` (`igw-0e203da2598bc59e9`)
* **NAT Gateway:** Deployed in `public-web-1a` (`ap-south-1a`) with Elastic IP for private subnet outbound internet access[cite: 1]

| Subnet Name | Tier | Availability Zone | IPv4 CIDR | Usable IPs | Route Table |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `public-web-1a` | Web / Public ALB | `ap-south-1a` | `10.0.0.0/24` | 251 | `rt-public-web` (`0.0.0.0/0` → IGW) |
| `public-web-1b` | Web / Public ALB | `ap-south-1b` | `10.0.1.0/24` | 251 | `rt-public-web` (`0.0.0.0/0` → IGW) |
| `private-app-1a` | Application / Internal ALB | `ap-south-1a` | `10.0.2.0/24` | 251 | `rt-private-app` (`0.0.0.0/0` → NAT) |
| `private-app-1b` | Application / Internal ALB | `ap-south-1b` | `10.0.3.0/24` | 251 | `rt-private-app` (`0.0.0.0/0` → NAT) |
| `private-db-1a` | DB Subnet Group | `ap-south-1a` | `10.0.4.0/24` | 251 | `rt-private-db` (Local VPC only) |
| `private-db-1b` | DB Subnet Group | `ap-south-1b` | `10.0.5.0/24` | 251 | `rt-private-db` (Local VPC only) |

## Security Group Chaining

| Security Group Name | Attached Resource | Inbound Rule | Allowed Source |
| :--- | :--- | :--- | :--- |
| `public-alb-sg` | `web-public-alb` | HTTP `80`, HTTPS `443` | `0.0.0.0/0` |
| `web-sg` | Web EC2 (`Web-Tier-1a` & `Web-Tier-1b`) | HTTP `80` | `public-alb-sg` |
| `internal-alb-sg` | `app-internal-alb` | HTTP `80` | `web-sg` |
| `app-sg` (`sg-0574e54a3e4c5e927`) | App EC2 (`app-server-1a` & `app-server-1b`) | Custom TCP `5000` | `internal-alb-sg` |
| `db-tier-sg` (`sg-03af8aa7e08ad0d0f`) | Amazon RDS (`database-1`) | MySQL `3306` | `app-sg` |

## Repository Structure

```text
aws-3-tier-architecture-python-app/
├── README.md
├── architecture/
│   ├── aws-architecture.png
│   └── network-design.png
├── documentation/
│   ├── 01-networking.md
│   ├── 02-security-groups.md
│   ├── 03-web-tier.md
│   ├── 04-application-tier.md
│   ├── 05-database-tier.md
│   ├── 06-public-alb.md
│   ├── 07-internal-alb.md
│   ├── 08-nginx-proxy.md
│   ├── 09-database-integration.md
│   └── 10-validation.md
├── screenshots/
│   ├── vpc/
│   ├── ec2/
│   ├── rds/
│   ├── load-balancer-ASG/
│   └── application/
├── application/
│   ├── app.py
│   └── index.html
├── infrastructure/
│   └── nginx.conf
├── scripts/
└── extras/
    ├── App.md
    ├── DB.md
    └── proxy.md
```

## Step-by-Step Implementation Guides

Detailed configuration commands, verification checklists, and architecture notes for each phase are organized in the `documentation/` directory:
1. [01. VPC & Core Networking Architecture](https://github.com/Arijit-Seal/aws-3-tier-architecture-python-app/blob/main/documentation/01-networking.md) — VPC `vpc-0d5364775e5b6b765` (`10.0.0.0/16`), six `/24` subnets across `ap-south-1a` and `ap-south-1b`, `igw-project-wbs`, NAT Gateway, and route tables.
2. [02. Security Groups & Access Control](https://github.com/Arijit-Seal/aws-3-tier-architecture-python-app/blob/main/documentation/02-security-groups.md) — Tier-to-tier Security Group chaining (`app-sg` $\rightarrow$ `db-tier-sg`) and bastion-less IAM/SSM administration.
3. [03. Web Tier Deployment (EC2 & Nginx)](https://github.com/Arijit-Seal/aws-3-tier-architecture-python-app/blob/main/documentation/03-web-tier.md) — Public EC2 provisioning (`Web-Tier-1a` at `10.0.0.226`, `Web-Tier-1b`) and static frontend hosting.
4. [04. Application Tier Deployment (Flask & Gunicorn)](https://github.com/Arijit-Seal/aws-3-tier-architecture-python-app/blob/main/documentation/04-application-tier.md) — Private Amazon Linux 2023 EC2 setup (`app-server-1a` at `10.0.2.16`), `~/flask-app/venv`, and `systemd` `flaskapp.service` configuration.
5. [05. Database Tier Deployment (Amazon RDS MySQL)](https://github.com/Arijit-Seal/aws-3-tier-architecture-python-app/blob/main/documentation/05-database-tier.md) — DB Subnet Group, Single-AZ RDS `database-1` (`db.t3.micro`) in `ap-south-1a`, and `feedbackdb.feedback` schema setup.
6. [06. Internet-Facing Public ALB](https://github.com/Arijit-Seal/aws-3-tier-architecture-python-app/blob/main/documentation/06-public-alb.md) — Public ALB (`web-public-alb-863240223.ap-south-1.elb.amazonaws.com`) and Web Target Group (`web-tg`).
7. [07. Internal Application Load Balancer](https://github.com/Arijit-Seal/aws-3-tier-architecture-python-app/blob/main/documentation/07-internal-alb.md) — Private Internal ALB (`app-internal-alb`) and Application Target Group (`app-internal-alb` on port `5000`).
8. [08. Nginx Reverse Proxy Configuration](https://github.com/Arijit-Seal/aws-3-tier-architecture-python-app/blob/main/documentation/08-nginx-proxy.md) — Routing `/api/submit` from Nginx to the Internal ALB DNS (`-> /submit`).
9. [09. Flask & RDS Database Integration](https://github.com/Arijit-Seal/aws-3-tier-architecture-python-app/blob/main/documentation/09-database-integration.md) — Environment variable configuration and end-to-end SQL persistence verification.
10. [10. End-to-End Validation, Failover & Auto Scaling](https://github.com/Arijit-Seal/aws-3-tier-architecture-python-app/blob/main/documentation/10-validation.md) — Multi-AZ failover testing, EC2 Auto Scaling Groups, and safe resource cleanup order.

## Quick Deployment Summary

### 1. Database Initialization (`database-1` in `ap-south-1a`)
Connect from private Application EC2 (`10.0.2.16`) via MySQL client (`database-1.c5a8ww2q69rn.ap-south-1.rds.amazonaws.com`) and initialize `feedbackdb`:
```sql
CREATE DATABASE IF NOT EXISTS feedbackdb;
USE feedbackdb;
CREATE TABLE IF NOT EXISTS feedback (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(100),
  email VARCHAR(100),
  feedback TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

id	name	email	feedback	created_at
1	arvind	adphogat@gmail.com	test	2026-12-15 16:08:12
2	Arvind Phogat	adphogat@gmail.com	End-to-end 3-tier ALB to RDS test	2026-12-15 16:12:45
<img width="468" height="107" alt="image" src="https://github.com/user-attachments/assets/ab406552-372f-41d1-a6e0-e4b702d16c28" />


### 2. Application Tier (`app-server-1a` & `app-server-1b` — Amazon Linux 2023)
```bash
sudo dnf update -y && sudo dnf install python3 python3-pip mariadb105 -y
mkdir -p ~/flask-app && cd ~/flask-app && python3 -m venv venv && source venv/bin/activate
pip install Flask PyMySQL gunicorn
# Configure /etc/systemd/system/flaskapp.service to run Gunicorn on 0.0.0.0:5000
sudo systemctl enable --now flaskapp
```

### 3. Web Tier (`Web-Tier-1a` & `Web-Tier-1b`)
```bash
sudo dnf update -y && sudo dnf install nginx git -y
sudo cp index.html /usr/share/nginx/html/
# Update proxy_pass in /etc/nginx/nginx.conf with app-internal-alb DNS
sudo nginx -t && sudo systemctl restart nginx
```

## Resource Cleanup Order (`ap-south-1`)

To prevent ongoing AWS billing charges after testing, tear down resources in reverse dependency order:
1. Auto Scaling Groups (`web-tier-asg`, `app-tier-asg`) & Launch Templates
2. Load Balancers (`web-public-alb`, `app-internal-alb`) & Target Groups (`web-tg`, `app-internal-alb`)
3. EC2 Instances & Amazon RDS instance (`database-1` + DB Subnet Group)
4. NAT Gateway & Elastic IP
5. Internet Gateway (`igw-project-wbs`), Route Tables, Security Groups, Subnets, and VPC (`vpc-0d5364775e5b6b765`)
