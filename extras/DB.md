# Configure Amazon RDS Connection for Flask Application

This guide explains how to connect the Flask application running on the private **Amazon Linux 2023** EC2 instance (`app-server-1a` at `10.0.2.16` in `ap-south-1`) to the **Amazon RDS MySQL** database (`database-1`).

## Step 1: Connect to the Amazon RDS Instance

From the private Application EC2 instance (`10.0.2.16`), connect to the MySQL database:

```bash
mysql -h database-1.c5a8ww2q69rn.ap-south-1.rds.amazonaws.com -P 3306 -u admin -p
```

Enter the RDS master password when prompted.

## Step 2: Create the Database

Inside the MySQL shell, create and select the application database (`feedbackdb`):

```sql
CREATE DATABASE IF NOT EXISTS feedbackdb;
USE feedbackdb;
```

## Step 3: Create the Feedback Table

Create the table to store customer feedback:

```sql
CREATE TABLE IF NOT EXISTS feedback (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(100),
    feedback TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## Step 4: Verify the Database

Check that the table has been created successfully and inspect its schema:

```sql
SHOW TABLES;
DESCRIBE feedback;
```

## Step 5: Configure the Flask Application

Open the Flask application inside `~/flask-app/`:

```bash
nano ~/flask-app/app.py
```

Locate the database configuration and ensure it points to your Amazon RDS instance (`database-1.c5a8ww2q69rn.ap-south-1.rds.amazonaws.com`) and `feedbackdb` (using environment variables in production so real passwords are never committed to GitHub):

```python
DB_CONFIG = {
    'host': 'database-1.c5a8ww2q69rn.ap-south-1.rds.amazonaws.com',
    'user': 'admin',
    'password': '<YOUR_DB_PASSWORD>',
    'database': 'feedbackdb'
}
```

## Step 6: Restart the Flask Application

Restart the Gunicorn `systemd` service (`flaskapp.service`) on your private App EC2 instance:

```bash
sudo systemctl daemon-reload
sudo systemctl restart flaskapp
sudo systemctl status flaskapp
```

*(If running manually in a virtual environment instead of `systemd`, activate `source ~/flask-app/venv/bin/activate` and restart `python3 ~/flask-app/app.py &`.)*

## Step 7: Test Database Connectivity

Send a test request to the Flask API on port `5000`:

```bash
curl -X POST [http://127.0.0.1:5000/submit](http://127.0.0.1:5000/submit) \
  -H "Content-Type: application/json" \
  -d '{"name":"Arvind Phogat","email":"adphogat@gmail.com","feedback":"End-to-end 3-tier ALB to RDS test"}'
```

### Expected Response

```json
{"message": "Feedback submitted successfully!"}
```

## Step 8: Verify the Data in Amazon RDS

Reconnect to the database and verify the stored feedback records:

```bash
mysql -h database-1.c5a8ww2q69rn.ap-south-1.rds.amazonaws.com -P 3306 -u admin -p
```

```sql
USE feedbackdb;
SELECT id, name, email, feedback, created_at FROM feedback ORDER BY id DESC;
```

If the record appears, the Flask application is successfully connected to the Amazon RDS database.

## Architecture Flow

```text
Flask Application (Private EC2: 10.0.2.16)
          │
          │  INSERT Feedback (TCP 3306 via app-sg -> db-tier-sg)
          ▼
Amazon RDS MySQL (database-1 in ap-south-1a Private Subnet)
          │
          ▼
      feedbackdb.feedback
```
