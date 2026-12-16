# 06. Internet-Facing Public Application Load Balancer

## Overview
The **Public Application Load Balancer (`web-public-alb`)** serves as the single internet-facing entry point into the architecture. It distributes incoming HTTP requests evenly across healthy Nginx web servers in **ap-south-1a** and **ap-south-1b** inside VPC `vpc-0d5364775e5b6b765` (`10.0.0.0/16`).

## 1. Web Target Group Configuration

| Parameter | Value |
| :--- | :--- |
| **Target Group Name** | `web-tg` |
| **Target Type** | Instances |
| **Protocol / Port** | `HTTP : 80` |
| **VPC** | `project-wbs` (`vpc-0d5364775e5b6b765`) |
| **Health Check Protocol / Path** | `HTTP` — `/` |
| **Healthy Threshold** | `2` consecutive successes |
| **Registered Targets** | `Web-Tier-1a` (`ap-south-1a`), `Web-Tier-1b` (`ap-south-1b`) |

## 2. Public ALB Configuration

| Parameter | Value |
| :--- | :--- |
| **Load Balancer Name** | `web-public-alb` |
| **DNS Name** | `web-public-alb-863240223.ap-south-1.elb.amazonaws.com` |
| **Scheme** | **Internet-facing** |
| **IP Address Type** | `IPv4` |
| **VPC** | `project-wbs` (`vpc-0d5364775e5b6b765`) |
| **Subnets / AZs** | `public-web-1a` (`10.0.0.0/24`, `ap-south-1a`)<br>`public-web-1b` (`10.0.1.0/24`, `ap-south-1b`) |
| **Security Group** | `public-alb-sg` (Inbound TCP `80` from `0.0.0.0/0`) |
| **Listener Rule** | `HTTP : 80` → Forward to `web-tg` |

## 3. Verification Steps
1. Navigate to **EC2 → Target Groups → `web-tg`** and confirm registered Web EC2 instances show **Healthy**.
2. Copy the DNS name of `web-public-alb` (`web-public-alb-863240223.ap-south-1.elb.amazonaws.com`).
3. Open `http://web-public-alb-863240223.ap-south-1.elb.amazonaws.com/` in a web browser and confirm the HTML feedback form loads properly.

## 4. Verification Checklist
- [x] `web-tg` reports Healthy targets across `ap-south-1a` and `ap-south-1b`.
- [x] `web-public-alb` state is **Active** and **Internet-facing** inside `vpc-0d5364775e5b6b765`.
- [x] Browser renders the frontend feedback form via `http://web-public-alb-863240223.ap-south-1.elb.amazonaws.com/`.

## 5. Evidence Screenshots
*Place captured screenshots inside `screenshots/load-balancer/` and link them below:*
- **Public ALB Details & Listeners (`web-public-alb`):** `../screenshots/load-balancer/public-alb.png`
- **Web Target Group Healthy Status (`web-tg`):** `../screenshots
