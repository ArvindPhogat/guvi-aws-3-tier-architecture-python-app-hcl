# 03. Web Tier Deployment (EC2 & Nginx)

## Overview
The **Presentation (Web) Tier** serves the static HTML feedback form (`index.html`) to users and acts as an Nginx reverse proxy routing backend API calls (`/api/submit`) to the Internal Application Load Balancer (`app-internal-alb`), which forwards them to the Python Flask backend on port `5000`. Two EC2 instances are deployed across **ap-south-1a** and **ap-south-1b** inside VPC `vpc-0d5364775e5b6b765` (`10.0.0.0/16`) for Multi-AZ high availability.

## 1. Web EC2 Instance Specifications

| Parameter | Web Instance A | Web Instance B |
| :--- | :--- | :--- |
| **Instance Name** | `Web-Tier-1a` | `Web-Tier-1b` |
| **Availability Zone** | `ap-south-1a` | `ap-south-1b` |
| **Subnet** | `public-web-1a` (`10.0.0.0/24`) | `public-web-1b` (`10.0.1.0/24`) |
| **Sample Private IP** | `10.0.0.226` | `10.0.1.x` |
| **Instance Type** | `t2.micro` / `t3.micro` | `t2.micro` / `t3.micro` |
| **Auto-Assign Public IP** | Enabled | Enabled |
| **Security Group** | `web-sg` (allows HTTP TCP `80` from `public-alb-sg`) | `web-sg` (allows HTTP TCP `80` from `public-alb-sg`) |
| **Target Group** | `web-tg` (HTTP `80` behind `web-public-alb`) | `web-tg` (HTTP `80` behind `web-public-alb`) |
| **IAM Instance Profile** | SSM Managed Role (`AmazonSSMManagedInstanceCore`) | SSM Managed Role (`AmazonSSMManagedInstanceCore`) |

## 2. Nginx Installation & Frontend Deployment

Connect to each Web EC2 instance via **AWS Systems Manager Session Manager** (bastion-less access without opening port `22`) and run the following commands:

```bash
# 1. Update packages and install Nginx + Git
sudo apt update && sudo apt install nginx git -y

# 2. Verify Nginx service is active
sudo systemctl enable --now nginx
sudo systemctl status nginx

# 3. Deploy the frontend feedback form to Nginx web root
sudo cp index.html /usr/share/nginx/html/

# 4. Configure /etc/nginx/nginx.conf to serve '/' and proxy '/api/' to app-internal-alb
# 5. Validate syntax, restart Nginx, and verify locally
sudo nginx -t && sudo systemctl restart nginx
curl -I http://localhost
```

## 3. Verification Checklist
- [x] `Web-Tier-1a` (`10.0.0.226`) launched in `ap-south-1a` (`public-web-1a`, `10.0.0.0/24`) and `Web-Tier-1b` launched in `ap-south-1b` (`public-web-1b`, `10.0.1.0/24`).
- [x] `web-sg` restricts inbound HTTP (`80`) to `public-alb-sg`, with `web-public-alb` (`http://web-public-alb-863240223.ap-south-1.elb.amazonaws.com/`) forwarding HTTP `80` to `web-tg`.
- [x] Nginx installed, enabled on boot, serving `index.html` at `/` and proxying `/api/submit` to `app-internal-alb`.
- [x] `sudo nginx -t` passes and `curl -I http://localhost` returns `HTTP/1.1 200 OK`.

## 4. Evidence Screenshots
*Place captured screenshots inside `screenshots/` and link them below:*
- **Web EC2 Instances Running:** `../screenshots/ec2/web-instances.png`
- **Public ALB & Target Group (`web-tg`):** `../screenshots/load-balancer/web-public-alb.png`
- **Nginx Config & Browser Verification:** `../screenshots/application/nginx-status.png`
