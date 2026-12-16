# 08. Nginx Reverse Proxy Configuration

## Overview
To allow browser clients to submit feedback without exposing the private Application Tier or triggering Cross-Origin Resource Sharing (CORS) issues, **Nginx** on the Web EC2 instances (`Web-Tier-1a` and `Web-Tier-1b` in `ap-south-1a` and `ap-south-1b`) is configured as a **reverse proxy**. Static assets are served locally from `/usr/share/nginx/html/`, while API requests (`/api/`) are forwarded upstream to the Internal Application Load Balancer (`app-internal-alb`) with a trailing slash so `/api/submit` maps cleanly to Flask's `/submit` route.

## 1. Proxy Routing Flow

```text
Browser ──► Public ALB (web-public-alb :80) ──► Web EC2 Nginx (:80)
                                                 ├── GET  /           ──► /usr/share/nginx/html/index.html
                                                 └── POST /api/submit ──► Internal ALB (app-internal-alb :80) ──► Flask App (:5000)
```

## 2. Nginx Configuration Steps

Perform the following steps on your Web EC2 instances (`Web-Tier-1a` at `10.0.0.226` and `Web-Tier-1b`):

```bash
# 1. Back up the default Nginx configuration
sudo cp /etc/nginx/nginx.conf /etc/nginx/nginx.conf.bak

# 2. Update /etc/nginx/nginx.conf with the server and /api/ reverse proxy block
#    Replace <INTERNAL-ALB-DNS> with your actual app-internal-alb DNS name in ap-south-1
sudo nano /etc/nginx/nginx.conf
```

### Example Reverse Proxy `location` Block

```nginx
server {
    listen 80;
    server_name _;

    root /usr/share/nginx/html;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    location /api/ {
        proxy_pass [http://internal-app-internal-alb-xxxxxxxx.ap-south-1.elb.amazonaws.com/](http://internal-app-internal-alb-xxxxxxxx.ap-south-1.elb.amazonaws.com/);
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

## 3. Syntax Validation & Reload

```bash
# Validate Nginx configuration syntax
sudo nginx -t

# Restart Nginx to apply reverse proxy changes
sudo systemctl restart nginx
sudo systemctl status nginx
```

## 4. Verification Checklist
- [x] Existing `/etc/nginx/nginx.conf` backed up prior to modification.
- [x] `location /api/` block configured with trailing slash (`proxy_pass http://<INTERNAL-ALB-DNS>/;`) so `/api/submit` routes to `/submit`.
- [x] `sudo nginx -t` reports `syntax is ok` and `test is successful`.
- [x] API requests sent to `http://web-public-alb-863240223.ap-south-1.elb.amazonaws.com/api/submit` forward cleanly to Flask on port `5000`.

## 5. Evidence Screenshots
*Place captured screenshots inside `screenshots/ec2/` and link them below:*
- **Nginx Configuration & Syntax Test (`nginx -t`):** `../screenshots/ec2/nginx-proxy-test.png`
