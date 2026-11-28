# Highly Available Web Application on AWS

## Objective
To run a web application across two Availability Zones with load
balancing, automatic server replacement and email alerts.

## Architecture
- **Web traffic:** Users → Application Load Balancer → EC2 web servers
- **Server management:** Auto Scaling Group across two Availability Zones
- **Alerts:** Auto Scaling events and a CloudWatch CPU alarm → SNS email

## Services Used
VPC, Security Groups, EC2, Launch Template, Application Load Balancer,
Target Group, Auto Scaling, CloudWatch, SNS

## Configuration
- **Region:** N. Virginia (us-east-1)
- **Network:** VPC with two public subnets, no NAT Gateway
- **Servers:** Amazon Linux 2023, t3.micro, Apache
- **Capacity:** Desired 2, Minimum 2, Maximum 3 (no scaling policy)

## Steps
1. Created a VPC with two public subnets.
2. Allowed HTTP to the web servers only from the load balancer.
3. Created a launch template with a user data script to install Apache.
4. Created a target group, load balancer and Auto Scaling Group.
5. Set up SNS email notifications and a CloudWatch CPU alarm.
6. Terminated one server to test automatic replacement.

## Test Results
- The website stayed available when checked during the replacement.
- Auto Scaling replaced the server, and the targets became healthy again.
- Termination and launch emails were received.
- The CPU alarm was configured, but not tested with high CPU load.

## Problem and Fix
**Problem:** The Auto Scaling setup showed no instance type and asked
for instance requirements.

**Cause:** The launch template did not include an instance type.

**Fix:** Created a new template version with the instance type and
selected the latest version.

## Security Note
Public subnets were used to avoid NAT Gateway cost. In production, web
servers would usually be in private subnets. This practice setup used
HTTP; a production website should use HTTPS.

## What I Learned
- How a load balancer sends traffic to healthy servers
- How Auto Scaling replaces a terminated server
- How security groups restrict access
- How SNS sends email alerts

## Screenshots

### 1. Project Setup
![VPC resource map](01-vpc.jpeg)
![Security groups](02-security-groups.jpeg)
![Launch template](03-launch-template.jpeg)
![User data script](04-user-data.jpeg)

### 2. Deployment
![Healthy targets](05-healthy-targets.jpeg)
![Auto Scaling Group](06-auto-scaling-group.jpeg)

### 3. Load Balancing
![Server 1](07-server-1.png)
![Server 2](08-server-2.png)

### 4. Alerts Setup
![SNS subscription](09-sns-confirmed.jpeg)
![Auto Scaling notifications](10-asg-notifications.jpeg)
![CloudWatch alarm](11-cloudwatch-alarm.jpeg)

### 5. Server Replacement Test
![Replacement activity](12-replacement-activity.jpeg)
![Targets recovered](13-targets-recovered.jpeg)
![New server](14-new-server.jpeg)
![Email alert](15-email-alert.jpeg)
