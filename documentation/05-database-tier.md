# 05. Database Tier Deployment (Amazon RDS MySQL)

## Overview
The **Persistence (Data) Tier** uses **Amazon RDS for MySQL** deployed inside isolated private database subnets (`10.0.4.0/24` and `10.0.5.0/24`) inside VPC `vpc-0d5364775e5b6b765` (`10.0.0.0/16`) with zero internet routing. For cost-efficient operation, the database is deployed as a **Single-AZ DB instance (`database-1`)** hosted in **ap-south-1a**, backed by a Multi-AZ DB Subnet Group.

## 1. DB Subnet Group Configuration

| Parameter | Value |
| :--- | :--- |
| **DB Subnet Group Name** | `project-wbs-db-subnet-group` (Private DB Subnet Group) |
| **VPC** | `project-wbs` (`vpc-0d5364775e5b6b765`, `10.0.0.0/16`) |
| **Availability Zones** | `ap-south-1a`, `ap-south-1b` |
| **Included Subnets** | `private-db-1a` (`10.0.4.0/24`, `subnet-0907c03544c4b23b9`)<br>`private-db-1b` (`10.0.5.0/24`, `subnet-059ac9e53ba3d4aed`) |

## 2. RDS Instance Specifications

| Parameter | Value |
| :--- | :--- |
| **DB Instance Identifier** | `database-1` |
| **Endpoint** | `database-1.c5a8ww2q69rn.ap-south-1.rds.amazonaws.com` |
| **Engine** | MySQL Community |
| **Instance Class** | `db.t3.micro` |
| **Deployment Option** | **Single-AZ DB instance** |
| **Hosted Availability Zone** | `ap-south-1a` (`private-db-1a`) |
| **Port** | `3306` |
| **Public Access** | **No** (Private VPC access only) |
| **VPC Security Group** | `db-tier-sg` (`sg-03af8aa7e08ad0d0f` — Inbound TCP `3306` from `app-sg` `sg-0574e54a3e4c5e927`) |
| **Initial Database Name** | `feedbackdb` |

## 3. Schema Initialization & Verification Queries

Connect to Amazon RDS from your private Application EC2 instance (`app-server-1a`, `10.0.2.16`) using the MySQL CLI:

```bash
mysql -h database-1.c5a8ww2q69rn.ap-south-1.rds.amazonaws.com -P 3306 -u admin -p
```

Execute the SQL statements to create `feedbackdb`, initialize the `feedback` table, and verify stored records:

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

-- Verify database tables, schema, and stored feedback entries
SHOW TABLES;
DESCRIBE feedback;
SELECT id, name, email, feedback, created_at FROM feedback ORDER BY id DESC;
```

## 4. Verification Checklist
- [x] Private DB Subnet Group spans `ap-south-1a` (`10.0.4.0/24`) and `ap-south-1b` (`10.0.5.0/24`) inside `vpc-0d5364775e5b6b765`.
- [x] RDS instance `database-1` (`db.t3.micro`) status is **Available** in `ap-south-1a` (`database-1.c5a8ww2q69rn.ap-south-1.rds.amazonaws.com:3306`).
- [x] **Publicly accessible** is set to **No**, and `db-tier-sg` (`sg-03af8aa7e08ad0d0f`) restricts TCP `3306` ingress exclusively to `app-sg` (`sg-0574e54a3e4c5e927`).
- [x] Private App EC2 (`10.0.2.16`) connects to `database-1` on port `3306` and verifies `feedbackdb.feedback` persistence.

## 5. Evidence Screenshots
*Place captured screenshots inside `screenshots/rds/` and link them below:*
- **RDS Summary & Private Connectivity (`database-1` Available):** `../screenshots/rds/rds-summary.png`
- **RDS Security Group Rules (`db-tier-sg` Inbound from `app-sg`):** `../screenshots/rds/rds-security-group.png`
- **MySQL CLI Schema & Stored Records Output:** `../screenshots/rds/mysql-schema.png`
