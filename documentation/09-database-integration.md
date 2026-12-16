# 09. Flask Backend & Amazon RDS Integration

## Overview
This phase connects the **Application Tier** (`app.py` running via Gunicorn on `app-server-1a` at `10.0.2.16` and `app-server-1b`) to the **Database Tier** (Amazon RDS MySQL `database-1` in `ap-south-1a`). Database credentials are injected via environment variables in the `systemd` service unit rather than hardcoded inside source control.

## 1. Connection Parameters

| Environment Variable | Value / Description |
| :--- | :--- |
| `DB_HOST` | `database-1.c5a8ww2q69rn.ap-south-1.rds.amazonaws.com` (RDS Endpoint) |
| `DB_PORT` | `3306` |
| `DB_USER` | `admin` (Database user configured for `feedbackdb`) |
| `DB_PASSWORD` | Stored securely in `/etc/systemd/system/flaskapp.service` (never committed to GitHub) |
| `DB_NAME` | `feedbackdb` |

## 2. Applying Configuration & Restarting Gunicorn

On **both** `app-server-1a` (`10.0.2.16`) and `app-server-1b`:

```bash
# 1. Reload systemd daemon after updating DB environment variables
sudo systemctl daemon-reload

# 2. Restart the Flask/Gunicorn service
sudo systemctl restart flaskapp

# 3. Verify service logs show clean startup with zero DB connection errors
sudo journalctl -u flaskapp -n 25 --no-pager
```

## 3. End-to-End Integration Verification

1. Open the public application URL in a browser: `http://web-public-alb-863240223.ap-south-1.elb.amazonaws.com/`.
2. Fill out the **Name**, **Email**, and **Feedback** fields and submit the form.
3. Connect to RDS from a private Application EC2 instance (`10.0.2.16`) and query the `feedback` table:

```bash
mysql -h database-1.c5a8ww2q69rn.ap-south-1.rds.amazonaws.com -P 3306 -u admin -p
USE feedbackdb;
SHOW TABLES;
DESCRIBE feedback;
SELECT id, name, email, feedback, created_at FROM feedback ORDER BY id DESC;
```

## 4. Verification Checklist
- [x] Credentials stored via environment variables (never committed to GitHub).
- [x] Private App EC2 instances (`app-server-1a` at `10.0.2.16` and `app-server-1b`) restarted and healthy in `app-internal-alb` target group.
- [x] Test submission via
