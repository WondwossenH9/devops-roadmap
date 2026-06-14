# Week 1: Linux & Networking Fundamentals

## Overview

This repository documents my Week 1 progress in a 12-week Cloud & DevOps Engineering learning roadmap.

The primary focus of this week was building a strong foundation in Linux system administration and networking fundamentals, which are core skills required for Cloud Engineering, DevOps Engineering, Site Reliability Engineering (SRE), and Platform Engineering roles.

---

## Learning Objectives

By the end of this week, I aimed to:

* Understand Linux users, groups, and permissions
* Learn Linux system administration basics
* Understand processes, services, and logs
* Practice SSH connectivity and server access
* Learn TCP/IP networking fundamentals
* Understand DNS, HTTP, HTTPS, and routing
* Build and document a simple AWS networking environment
* Develop the habit of documenting technical knowledge

---

## Topics Covered

### Linux Fundamentals

* Linux filesystem navigation
* User management
* Group management
* File ownership
* Linux permissions
* Special permissions (SUID, SGID, Sticky Bit)
* Process management
* System services (systemd)
* Log management
* SSH basics

### Networking Fundamentals

* OSI Model
* TCP/IP Model
* IPv4 addressing
* Private vs Public IP addresses
* DNS resolution
* HTTP vs HTTPS
* Routing
* Subnets
* Gateways
* Network troubleshooting basics

---

## Repository Structure

```text
week1-linux-networking/
├── README.md
├── linux-notes.md
├── networking-notes.md
├── ssh-guide.md
├── aws-vpc-notes.md
├── project-report.md
└── screenshots/
```

---

## Hands-On Labs Completed

### Lab 1: Linux User and Permission Management

Practiced:

* Creating users
* Creating groups
* Managing memberships
* Changing ownership
* Configuring permissions
* Working with special permissions

Example commands:

```bash
sudo useradd username
sudo groupadd developers
sudo usermod -aG developers username
chmod 755 filename
chown user:group filename
```

---

### Lab 2: Process and Service Management

Practiced:

* Viewing running processes
* Managing services using systemd
* Reading system logs

Commands used:

```bash
ps aux
top
systemctl status nginx
journalctl -xe
```

---

### Lab 3: SSH Access

Practiced:

* Generating SSH keys
* Connecting to remote Linux servers
* Managing authorized access

Commands used:

```bash
ssh-keygen
ssh user@server-ip
```

---

### Lab 4: Networking Fundamentals

Practiced:

* DNS lookups
* Route inspection
* Connectivity testing
* HTTP requests

Commands used:

```bash
ping google.com
nslookup google.com
dig google.com
curl https://google.com
ip route
```

---

### Lab 5: AWS Networking Basics

Built a simple AWS environment consisting of:

```text
Internet
   │
Internet Gateway
   │
VPC
   │
Public Subnet
   │
EC2 Instance
```

Concepts explored:

* VPCs
* Subnets
* Route Tables
* Internet Gateways
* Security Groups
* SSH Connectivity

---

## Key Concepts Learned

### Linux Permissions

Linux permissions are based on three permission types:

| Permission | Symbol | Value |
| ---------- | ------ | ----- |
| Read       | r      | 4     |
| Write      | w      | 2     |
| Execute    | x      | 1     |

Common permission examples:

| Numeric | Symbolic  |
| ------- | --------- |
| 755     | rwxr-xr-x |
| 644     | rw-r--r-- |
| 700     | rwx------ |
| 600     | rw------- |

---

### DNS Resolution Process

When a user visits a website:

1. Browser checks local cache
2. DNS resolver is queried
3. DNS server returns an IP address
4. Browser establishes a connection
5. Website content is retrieved

---

### Why Networking Matters in DevOps

Many production issues are related to networking rather than application code.

Examples include:

* DNS failures
* Firewall misconfigurations
* Routing issues
* Load balancer problems
* SSL/TLS certificate issues

Understanding networking fundamentals helps diagnose and resolve these issues efficiently.

---

## Tools Used

* Ubuntu Linux
* Bash
* OpenSSH
* Git
* GitHub
* AWS EC2
* AWS VPC

---

## Challenges Encountered

* Understanding Linux permission inheritance
* Distinguishing between users and groups
* Understanding route tables and subnet behavior
* Learning how DNS resolution works behind the scenes

These challenges were addressed through hands-on practice and documentation.

---

## Key Takeaways

* Linux is the foundation of modern cloud infrastructure.
* User and permission management are essential security concepts.
* Networking knowledge is critical for troubleshooting cloud environments.
* Documentation reinforces learning and improves technical communication skills.
* Hands-on practice is more valuable than passive learning.

---

## Next Steps

Week 2 Focus:

* Python for Automation
* AWS Automation with Boto3
* Working with APIs
* JSON and YAML processing
* Infrastructure automation fundamentals

---

## Author

**Wondwossen Hailu Tekle**

Aspiring Cloud & DevOps Engineer

Current focus:

* AWS
* Linux
* Networking
* Automation
* Infrastructure as Code
* Kubernetes
