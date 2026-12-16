# 04. Application Tier Deployment (Private EC2, Flask & Gunicorn)

## Overview
The **Application (Backend) Tier** executes Python Flask REST API business logic (`GET /` health check and `POST /submit`) and communicates with Amazon RDS MySQL (`database-1`). Both instances reside in **private application subnets** (`ap-south-1a` and `ap-south-1b`) inside VPC `vpc-0d5364775e5b6b765` (`10.0.0.0/16`) with no public IP addresses, receiving outbound internet access solely via the NAT Gateway in the public subnet.

## 1. Application EC2 Instance Specifications

| Parameter | Application Instance A | Application Instance B |
| :--- | :--- | :--- |
| **Instance Name** | `app-server-1a` | `app-server-1b` |
| **Availability Zone** | `ap-south-1a` | `ap-south-1b` |
| **Subnet** | `private-app-1a` (`10.0.2.0/24`, `subnet-0ffd85bad817aaae1`) | `private-app-1b` (`10.0.3.0/24`, `subnet-0f70e6b3a0ddaf5c5`) |
| **Private IP Address** | `10.0.2.16` | `10.0.3.x` |
| **AMI** | Amazon Linux 2023 | Amazon Linux 2023 |
| **Instance Type** | `t3.micro` | `t3.micro` |
| **Auto-Assign Public IP** | **Disabled** | **Disabled** |
| **Security Group** | `app-sg` (`sg-0574e54a3e4c5e927`, allows TCP `5000` from `internal-alb-sg`) | `app-sg` (`sg-0574e54a3e4c5e927`, allows TCP `5000` from `internal-alb-sg`) |
| **Target Group** | `app-internal-alb` (HTTP port `5000`) | `app-internal-alb` (HTTP port `5000`) |
| **IAM Instance Profile** | SSM Managed Role (`AmazonSSMManagedInstanceCore`) | SSM Managed Role (`AmazonSSMManagedInstanceCore`) |

## 2. Python Virtual Environment & Dependencies

Connect to each private Application EC2 instance (`10.0.2.16`) using **SSM Session Manager** and configure the Python virtual environment, Flask, PyMySQL, and Gunicorn:

```bash
# 1. Update packages and install Python 3, pip, and MariaDB/MySQL client
sudo dnf update -y
sudo dnf install python3 python3-pip mariadb105 -y

# 2. Create project directory and Python virtual environment
mkdir -p ~/flask-app && cd ~/flask-app
python3 -m venv venv
source venv/bin/activate

# 3. Install required Python packages
pip install Flask PyMySQL gunicorn

# 4. Copy application/app.py into ~/flask-app/app.py and configure DB_CONFIG
#    Host: database-1.c5a8ww2q69rn.ap-south-1.rds.amazonaws.com | DB: feedbackdb
```

## 3. Production Process Management (`systemd` + Gunicorn)

To ensure the Flask application starts automatically on boot and binds to `0.0.0.0:5000` for Internal ALB health checks (`GET /` $\rightarrow$ `200 OK`) and writes (`POST /submit`), configure a `systemd` service unit (`/etc/systemd/system/flaskapp.service`):

```ini
[Unit]
Description=Gunicorn instance to serve Flask Three-Tier Application
After=network.target

[Service]
User=ec2-user
Group=ec2-user
WorkingDirectory=/home/ec2-user/flask-app
Environment="PATH=/home/ec2-user/flask-app/venv/bin"
Environment="DB_HOST=database-1.c5a8ww2q69rn.ap-south-1.rds.amazonaws.com"
Environment="DB_USER=admin"
Environment="DB_PASSWORD=<YOUR_DB_PASSWORD>"
Environment="DB_NAME=feedbackdb"
ExecStart=/home/ec2-user/flask-app/venv/bin/gunicorn --workers 3 --bind 0.0.0.0:5000 app:app
Restart=always

[Install]
WantedBy=multi-user.target
```

Enable and verify the service on your Application EC2 instances:

```bash
sudo systemctl daemon-reload
sudo systemctl enable flaskapp
sudo systemctl start flaskapp
sudo systemctl status flaskapp

# Verify listening socket and local health endpoint on port 5000
ss -tlnp | grep 5000
curl -i [http://127.0.0.1:5000/](http://127.0.0.1:5000/)
```

## 4. Verification Checklist
- [x] Private Application EC2 instance `app-server-1a` (`10.0.2.16`, `i-06c00243d505f6069`) deployed in `private-app-1a` (`10.0.2.0/24`) with **Public IP disabled**.
- [x] Python virtual environment `~/flask-app/venv` configured with `Flask`, `PyMySQL`, and `gunicorn`.
- [x] `flaskapp.service` running under `systemd` and listening on `0.0.0.0:5000`, registered to `app-internal-alb` target group on port `5000`.
- [x] `curl -i http://127.0.0.1:5000/` returns `200 OK` with `{"status": "Flask is running"}` and survives instance reboot.

## 5. Evidence Screenshots
*Place captured screenshots inside `screenshots/ec2/` and link them below:*
- **Private App EC2 Instance (`app-server-1a` Running, 3/3 Checks Passed):** `../screenshots/ec2/app-instances.png`
- **Flask Service Running on `:5000` & Health Check Output:** `../screenshots/ec2/flask-systemd.png`
