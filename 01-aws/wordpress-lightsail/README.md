# WordPress on Amazon Lightsail

## Objective
To deploy a WordPress website on AWS using Amazon Lightsail.

## Services Used
Amazon Lightsail, WordPress

## Configuration
- **Region:** Mumbai (ap-south-1)
- **Blueprint:** WordPress
- **Plan:** General purpose, 1 GB RAM, Dual-stack

## Steps
1. Created a Lightsail instance with the WordPress blueprint.
2. Waited for the instance to run.
3. Retrieved the login details and signed in to WordPress.
4. Created and published a page.
5. Deleted the instance after the task to stop its charges.

## Screenshots

### Plan Selection
![Plan selection](01-plan.jpeg)

### Running Instance
![Running instance](02-running.png)

### WordPress Dashboard
![WordPress dashboard](03-dashboard.png)

### Published Page
![Published page](04-live-page.png)

## What I Learned
- How to create a Lightsail instance using a blueprint
- How to access WordPress and publish a page
- Why unused cloud resources should be cleaned up
