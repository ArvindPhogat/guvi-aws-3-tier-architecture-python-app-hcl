# Flask Application Setup on Amazon Linux 2023 EC2

This guide explains how to set up and run the Python Flask backend application on a private **Amazon Linux 2023** EC2 instance (`app-server-1a` at `10.0.2.16` in `ap-south-1`).

## Step 1: Update the System

```bash
sudo dnf update -y
```

## Step 2: Install Python 3, pip, and MariaDB/MySQL Client

Install Python 3, `pip`, and the MariaDB/MySQL command-line client to connect to Amazon RDS (`database-1`):

```bash
sudo dnf install python3 python3-pip mariadb105 -y
mysql --version
```

## Step 3: Create and Activate a Virtual Environment

Create your project directory (`~/flask-app`) and activate a Python virtual environment:

```bash
mkdir -p ~/flask-app && cd ~/flask-app
python3 -m venv venv
source venv/bin/activate
```

## Step 4: Install Python Dependencies

Install Flask, PyMySQL, and Gunicorn inside the active virtual environment:

```bash
pip install Flask PyMySQL gunicorn
```

## Step 5: Create the Flask Application

Create `app.py` inside `~/flask-app/` and configure your RDS MySQL connection parameters (`database-1.c5a8ww2q69rn.ap-south-1.rds.amazonaws.com`, database `feedbackdb`):

```bash
nano app.py
```

## Step 6: Run and Verify the Flask Application

Start the Flask application on port `5000` (or run via Gunicorn / `systemd` `flaskapp.service` in production):

```bash
python3 app.py &

# Verify listening port and local health endpoint
ss -tlnp | grep 5000
curl -i [http://127.0.0.1:5000/](http://127.0.0.1:5000/)
```

### Expected Output

```json
{"status": "Flask is running"}
```

## Notes
- Ensure the virtual environment (`source ~/flask-app/venv/bin/activate`) is active before running commands manually.
- Keep your real RDS password (`YourDatabase1!`) in environment variables or on the private EC2 instance only—never commit real database passwords to GitHub.
- For production deployment behind `app-internal-alb`, run the application with **Gunicorn** managed by `systemd` (`flaskapp.service`) bound to `0.0.0.0:5000`.
