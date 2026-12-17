 AWS 3-Tier Architecture Python Web Application

A scalable, secure 3-tier web application deployed on AWS in **ap-south-1 (Mumbai)** using a custom VPC across two Availability Zones.

![AWS 3-Tier Architecture](Architecture.jpg)

## Architecture Specifications
- **Region:** `ap-south-1` (Mumbai)
- **VPC CIDR:** `10.0.0.0/16` (`vpc-0d5364775e5b6b765`)
- **Subnets (6 Subnets across 2 Availability Zones):**
  - **Public Web Subnets:** `10.0.0.0/24` (`ap-south-1a`), `10.0.1.0/24` (`ap-south-1b`)
  - **Private App Subnets:** `10.0.2.0/24` (`ap-south-1a`), `10.0.3.0/24` (`ap-south-1b`)
  - **Private DB Subnets:** `10.0.4.0/24` (`ap-south-1a`), `10.0.5.0/24` (`ap-south-1b`) — *Note: AWS RDS requires a DB Subnet Group spanning at least 2 AZs even when deploying a Single-AZ standalone instance.*
- **Load Balancers:**
  - **Public ALB (`web-public-alb`):** Internet-facing, HTTP `:80`, Security Group `public-alb-sg`
  - **Internal ALB (`app-internal-alb`):** Internal, routes `/api/*` to App EC2 port `:5000`, Security Group `internal-alb-sg`
- **Compute Tiers:**
  - **Web Tier:** Nginx Reverse Proxy EC2 instances (`web-sg`) in public subnets
  - **Application Tier:** Python Flask + Gunicorn EC2 instances (`app-sg`, port `:5000`) in private app subnets
- **Database Tier:**
  - **Amazon RDS MySQL (`database-1`):** Standalone **Single-AZ** deployment in `ap-south-1a` (`10.0.4.0/24`), database `feedbackdb`, port `:3306`, Security Group `db-tier-sg` (no public access). *(Deployed as a Single-AZ standalone instance to stay within AWS Free Tier limits.)*

## Repository Structure
- `architecture/` — System architecture diagram (`Architecture.jpg`)
- `application/` — Python Flask backend (`app.py`), dependencies, and `index.html` frontend
- `infrastructure/` — Nginx reverse proxy configuration (`nginx.conf`)
- `database/` — MySQL schema (`schema.sql`)
- `documentation/` — Step-by-step AWS deployment notes
