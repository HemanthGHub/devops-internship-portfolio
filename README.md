# DevOps Internship Portfolio

## About Me
I'm Hemanth J. This portfolio shows my tasks and learning
during my internship.

---

## AWS

### Services and Concepts Learnt
| Category | Services / Concepts |
|----------|---------------------|
| Compute | EC2 (including Hibernate), Lightsail (WordPress), Auto Scaling Groups (ASG) |
| Storage | S3, EBS, EFS |
| Networking | VPC (public and private subnets), Elastic Network Interface (ENI), Elastic IP |
| Load Balancing | Application (ALB), Network (NLB), Gateway (GWLB) |
| Security and Access | IAM |
| Monitoring and Auditing | CloudWatch, CloudTrail |
| Infrastructure as Code | CloudFormation |
| Web Hosting and Deployment | Amplify |
| Messaging | SNS |
| AI / Chatbot | Amazon Lex |

### AWS Tasks
- [WordPress on Amazon Lightsail](01-aws/wordpress-lightsail/README.md)
- [Highly Available Web Application on AWS](01-aws/highly-available-web-app/README.md) - Load balancing, Auto Scaling and email alerts

---

## DevOps

### Tools and Concepts
| Category | Tools / Concepts |
|----------|------------------|
| Version Control and CI | Git (DVCS), GitHub, GitHub Actions, Repository, Commit, Branch, Merge, Pull Request |
| Configuration Management | Ansible (Inventory, Playbooks, Modules, Variables, Handlers, Roles, Ansible Vault) |
| Containerization | Docker (Dockerfile, Images, Containers, Docker Hub, Volumes, Bind Mounts, Networks, Docker Compose) |
| Container Orchestration | Kubernetes (Cluster, Nodes, Pods, ReplicaSets, Deployments, Services, ConfigMaps, Secrets, Namespaces) |
| CI/CD | Jenkins (Jobs, Pipelines, Jenkinsfile, Agents, Plugins, Triggers, Credentials) |
| Infrastructure as Code | Terraform (Providers, Resources, Variables, Outputs, State, Modules, Plan, Apply, Destroy) |
| Monitoring and Visualization | Prometheus (Exporters, Metrics, PromQL, Alertmanager), Grafana (Data Sources, Dashboards, Panels) |

### DevOps Tasks

#### Ansible
- [Installing Google Chrome on EC2 with Ansible](02-devops/ansible-chrome-install/README.md)

#### Docker
- [Live Code Changes with Docker Compose](02-devops/docker-compose-bind-mounts/README.md)

#### Git / GitHub
- [Git and GitHub Workflow: Python Calculator](02-devops/git-github-workflow/README.md)

  
---

## Security (DevSecOps and Cyber Security)

### Tools and Concepts
| Category | Tools / Concepts |
|----------|------------------|
| Network Scanning | Nmap (Port Scanning, Service and Version Detection, OS Detection, NSE Scripts) |
| Vulnerability Assessment | Burp Suite (Proxy, HTTP History, Sequencer), Acunetix (Web Vulnerability Scanning) |
| DevSecOps | DAST with Burp Suite |
| Penetration Testing | Metasploit Framework (msfconsole, Modules, Payloads) |
| Traffic Analysis | Wireshark (Packet Capture, Display Filters) |

### Security Tasks

#### Nmap
- [Windows 7 Vulnerability Assessment using Nmap](03-security/nmap-scan/README.md)

## Entropy Testing and DAST
- [Entropy Testing (Burp Suite) and DAST (Acunetix)](dast-web-scan/README.md)
