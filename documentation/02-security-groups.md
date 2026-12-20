AWS Security Groups | Overview & Configuration
1. What is a Security Group?

An AWS Security Group (SG) is a virtual firewall that controls inbound and outbound network traffic for AWS resources such as EC2 instances, Application Load Balancers, and RDS databases.

Security Groups help protect cloud infrastructure by allowing only authorised network traffic based on specific protocols, ports, and sources.

Security Groups operate at the resource level and are associated with resources inside an Amazon Virtual Private Cloud (VPC).

Key Features of Security Groups
Virtual Firewall: Controls incoming and outgoing network traffic.
Stateful: Return traffic is automatically allowed for permitted connections.
Inbound Rules: Define which traffic can enter a resource.
Outbound Rules: Define which traffic can leave a resource.
Allow Rules Only: Security Groups support allow rules, not explicit deny rules.
Default Behaviour: Newly created Security Groups have no inbound rules and allow all outbound traffic by default.
Resource-Level Security: Security Groups can be associated with EC2 instances, load balancers, and RDS databases.
2. Security Group Configuration for AWS 3-Tier Architecture

The following Security Groups are configured to secure communication between the Presentation Tier, Application Tier, and Database Tier.

Security Group Inbound Rules
Security Group Name	Attached Resource	Inbound Rule	Allowed Source
public-alb-sg	web-public-alb	HTTP 80, HTTPS 443	0.0.0.0/0
web-sg	Web EC2 (Web-Tier-1a & Web-Tier-1b)	HTTP 80	public-alb-sg
internal-alb-sg	app-internal-alb	HTTP 80	web-sg
app-sg	App EC2 (app-server-1a & app-server-1b)	Custom TCP 5000	internal-alb-sg
db-tier-sg	Amazon RDS (database-1)	MySQL 3306	app-sg
Security Group IDs
Security Group	Security Group ID
app-sg	sg-0574e54a3e4c5e927
db-tier-sg	sg-03af8aa7e08ad0d0f
3. Security Group Configuration Explanation
1. Public ALB Security Group (public-alb-sg)
Attached to the internet-facing Application Load Balancer.
Allows HTTP traffic on port 80.
Allows HTTPS traffic on port 443.
Accepts requests from the internet (0.0.0.0/0).
2. Web Tier Security Group (web-sg)
Attached to both Web EC2 instances.
Allows HTTP traffic on port 80.
Accepts traffic only from public-alb-sg.
Prevents direct inbound web access from the internet through this rule.
3. Internal ALB Security Group (internal-alb-sg)
Attached to the internal Application Load Balancer.
Allows HTTP traffic on port 80.
Accepts requests from the Web Tier Security Group.
4. Application Tier Security Group (app-sg)
Attached to both Application EC2 instances.
Allows application traffic on TCP port 5000.
Accepts traffic only from internal-alb-sg.
5. Database Tier Security Group (db-tier-sg)
Attached to the Amazon RDS MySQL database.
Allows MySQL connections on port 3306.
Accepts database connections only from app-sg.
Restricts direct database access from the Web Tier and the internet through this rule.
4. Network Traffic Flow

AWS 3-Tier Architecture Communication Flow

Internet → Public ALB

HTTP: 80
HTTPS: 443

Public ALB → Web EC2

HTTP: 80

Web EC2 → Internal ALB

HTTP: 80

Internal ALB → Application EC2

TCP: 5000

Application EC2 → Amazon RDS

MySQL: 3306

Note: This is the intended traffic flow. Successful connectivity also requires appropriate outbound rules, routing, ALB listeners, target groups, and health checks. For example, the Internal ALB must have a listener on port 80 and permission to communicate with its targets on port 5000.

5. Security Best Practices
Follow the Principle of Least Privilege.
Avoid opening unnecessary ports to 0.0.0.0/0.
Allow Web Tier traffic only from the Public ALB.
Allow Application Tier traffic only from the Internal ALB.
Allow Database Tier traffic only from the Application Tier.
Restrict SSH access to trusted administrative sources.
Review inbound and outbound rules regularly.
Use Security Group references instead of broad IP ranges wherever appropriate.

AWS recommends referencing the load balancer's Security Group in target instance inbound rules to restrict access to the load balancer.

6. Conclusion

AWS Security Groups provide resource-level network protection by controlling communication between different tiers of cloud infrastructure.

In this AWS 3-Tier Architecture, five Security Groups are configured to ensure that:

The Public ALB accepts internet traffic.
Web Servers accept traffic from the Public ALB.
The Internal ALB accepts requests from Web Servers.
Application Servers accept traffic from the Internal ALB.
The RDS Database accepts connections from Application Servers.

This design follows a layered security approach, reducing unnecessary network exposure and helping protect the application and database tiers.
