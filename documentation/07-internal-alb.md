# 07. Internal Application Load Balancer

## Overview
The **Internal Application Load Balancer (`app-internal-alb`)** decouples the Web Tier from the Application Tier. Deployed exclusively inside the private application subnets across **ap-south-1a** and **ap-south-1b** inside VPC `vpc-0d5364775e5b6b765` (`10.0.0.0/16`), it receives proxied API requests (`/api/*`) from Nginx on port `80` and load-balances them across private Flask/Gunicorn instances on port `5000`.

## 1. Application Target Group Configuration

| Parameter | Value |
| :--- | :--- |
| **Target Group Name** | `app-internal-alb` |
| **Target Type** | Instances |
| **Protocol / Port** | `HTTP : 5000` |
| **VPC** | `project-wbs` (`vpc-0d5364775e5b6b765`) |
| **Health Check Protocol / Path** | `HTTP` — `/` |
| **Healthy Threshold** | `2` consecutive successes |
| **Registered Targets** | `app-server-1a` (`ap-south-1a`, `10.0.2.16`), `app-server-1b` (`ap-south-1b`) |

## 2. Internal ALB Configuration

| Parameter | Value |
| :--- | :--- |
| **Load Balancer Name** | `app-internal-alb` |
| **Scheme** | **Internal** |
| **IP Address Type** | `IPv4` |
| **VPC** | `project-wbs` (`vpc-0d5364775e5b6b765`) |
| **Subnets / AZs** | `private-app-1a` (`10.0.2.0/24`, `ap-south-1a`)<br>`private-app-1b` (`10.0.3.0/24`, `ap-south-1b`) |
| **Security Group** | `internal-alb-sg` (Inbound TCP `80` from `web-sg`) |
| **Listener Rule** | `HTTP : 80` → Forward to `app-internal-alb` Target Group (Port `5000`) |

## 3. Tier-to-Tier Connectivity Test

From a **Web EC2 instance** (`Web-Tier-1a`, `10.0.0.226`), verify that the Internal ALB routes requests to the private Flask tier:

```bash
curl -i [http://internal-app-internal-alb-xxxxxxxx.ap-south-1.elb.amazonaws.com/](http://internal-app-internal-alb-xxxxxxxx.ap-south-1.elb.amazonaws.com/)
```

## 4. Verification Checklist
- [x] `app-internal-alb` target group reports Healthy targets on port `5000` across `ap-south-1a` and `ap-south-1b`.
- [x] `app-internal-alb` scheme is **Internal** inside `vpc-0d5364775e5b6b765` (no public IPv4 address).
- [x] `curl` from Web EC2 (`10.0.0.226`) to Internal ALB DNS succeeds with `HTTP 200 OK` (`{"status": "Flask is running"}`).

## 5. Evidence Screenshots
*Place captured screenshots inside `screenshots/load-balancer/` and link them below:*
- **Internal ALB Details & Listeners (`app-internal-alb`):** `../screenshots/load-balancer/internal-alb.png`
- **Application Target Group Healthy Status (`app-internal-alb`):** `../screenshots/load-balancer/app-tg-health.png`
