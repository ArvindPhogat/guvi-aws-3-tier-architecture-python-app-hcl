# Configure Nginx Reverse Proxy

This guide explains how to configure [Nginx](https://github.com/Arijit-Seal/aws-3-tier-architecture-python-app/blob/main/extras/proxy.md#configure-nginx-reverse-proxy) as a reverse proxy on the Web Tier EC2 instance (`Web-Tier-1a` at `10.0.0.226` in `ap-south-1`) to serve the static frontend (`index.html`) at `/` and forward API requests (`/api/submit` -> `/submit`) to the Internal Application Load Balancer (`app-internal-alb`)[cite: 1].

## Step 1: Edit the Nginx Configuration

Open the Nginx configuration file:

```bash
sudo nano /etc/nginx/nginx.conf
```

Replace the existing configuration or update the appropriate `server` block with the reverse proxy configuration (substituting your `app-internal-alb` DNS name in `ap-south-1`):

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

Ensure the configuration includes the frontend web content and the reverse proxy settings for the `/api/` endpoint.

## Step 2: Save the Configuration

After making the changes:
1. Press `CTRL` + `X`
2. Press `Y`
3. Press `ENTER`
to save and exit the editor.

## Step 3: Validate the Nginx Configuration

Test the configuration for syntax errors:

```bash
sudo nginx -t
```
## Start services

# Validate Nginx configuration syntax
sudo nginx -t

# Restart Nginx to apply reverse proxy changes
sudo systemctl restart nginx
sudo systemctl status nginx

### Expected Output

```text
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

If errors are displayed, review the configuration and
