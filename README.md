# Create VM Instance in GCP and Connect via Shell

This guide explains:

- Create Virtual Machine (VM)
- Configure firewall
- Connect using browser SSH
- Connect using local terminal
- Install software
- Common troubleshooting

---

# 1. What is a VM?

VM (Virtual Machine) is:

```text
A virtual server running in cloud infrastructure
```

In GCP, VM service is called:

```text
Compute Engine
```

---

# 2. Open Google Cloud Console

Open:

- [Google Cloud Console](https://console.cloud.google.com/?utm_source=chatgpt.com)

---

# 3. Create or Select Project

## Create New Project

Steps:

```text
Navigation Menu
→ IAM & Admin
→ Create Project
```

Example:
```text
Project Name: devops-project
```

---

# 4. Enable Compute Engine API

Go to:

```text
APIs & Services
→ Enable APIs
→ Search "Compute Engine API"
→ Enable
```

---

# 5. Create VM Instance

Go to:

```text
Compute Engine
→ VM Instances
→ Create Instance
```

---

# 6. VM Configuration

# Basic Information

| Field | Example |
|---|---|
| Name | ubuntu-server |
| Region | asia-south1 |
| Zone | asia-south1-a |

---

# Machine Configuration

## Machine Type

Recommended for practice:

```text
e2-medium
```

Specs:
```text
2 vCPU
4GB RAM
```

---

# 7. Choose Operating System

# Boot Disk

Click:
```text
Change
```

Recommended OS:

| OS | Best For |
|---|---|
| Ubuntu | DevOps/Linux |
| Debian | Lightweight |
| CentOS | Enterprise |
| Windows | Windows apps |

---

# Recommended

```text
Ubuntu 22.04 LTS
```

Disk Size:
```text
20 GB
```

---

# 8. Firewall Rules

Enable:

```text
✔ Allow HTTP traffic
✔ Allow HTTPS traffic
```

Use Case:
```text
Access websites hosted on VM
```

---

# 9. Create VM

Click:

```text
Create
```

Wait:
```text
1–2 minutes
```

---

# 10. Connect Using Browser SSH

After VM creation:

```text
VM Instances
→ Click SSH
```

GCP opens browser terminal automatically.

---

# 11. Verify Server

Run:

```bash
whoami
```

---

## Check OS

```bash
uname -a
```

---

## Check RAM

```bash
free -h
```

---

## Check Disk

```bash
df -h
```

---

# 12. Connect VM Using Local Terminal

# Step 1 — Install Google Cloud SDK

Install:
- [Google Cloud SDK Installation](https://cloud.google.com/sdk/docs/install?utm_source=chatgpt.com)

---

# Step 2 — Login

```bash
gcloud auth login
```

---

# Step 3 — Set Project

```bash
gcloud config set project PROJECT_ID
```

Example:

```bash
gcloud config set project devops-project
```

---

# Step 4 — Connect VM

```bash
gcloud compute ssh ubuntu-server --zone asia-south1-a
```

---

# 13. Connect Using SSH Key

# Generate SSH Key

```bash
ssh-keygen -t rsa -b 4096
```

---

# Copy Public Key

```bash
cat ~/.ssh/id_rsa.pub
```

---

# Add SSH Key in GCP

Go to:

```text
Compute Engine
→ Metadata
→ SSH Keys
→ Add SSH Key
```

Paste public key.

---

# Connect via SSH

```bash
ssh USERNAME@EXTERNAL_IP
```

Example:

```bash
ssh ubuntu@34.xx.xx.xx
```

---

# 14. Important VM Commands

# Update Packages

```bash
sudo apt update
```

---

# Install Nginx

```bash
sudo apt install nginx -y
```

---

# Check Nginx Status

```bash
systemctl status nginx
```

---

# Start Nginx

```bash
sudo systemctl start nginx
```

---

# Enable Nginx

```bash
sudo systemctl enable nginx
```

---

# 15. Check External IP

# Using Console

```text
Compute Engine
→ VM Instances
→ External IP
```

---

# Using Command

```bash
curl ifconfig.me
```

---

# 16. Open Website

Example:

```text
http://EXTERNAL_IP
```

---

# 17. Important GCP VM Commands

# List VM Instances

```bash
gcloud compute instances list
```

---

# Start VM

```bash
gcloud compute instances start VM_NAME --zone ZONE
```

---

# Stop VM

```bash
gcloud compute instances stop VM_NAME --zone ZONE
```

---

# Delete VM

```bash
gcloud compute instances delete VM_NAME --zone ZONE
```

---

# 18. File Transfer Commands

# Upload File to VM

```bash
gcloud compute scp file.txt VM_NAME:/home/ubuntu --zone asia-south1-a
```

---

# Download File

```bash
gcloud compute scp VM_NAME:/home/ubuntu/file.txt . --zone asia-south1-a
```

---

# 19. Open Firewall Port

# Example Port 3000

Go to:

```text
VPC Network
→ Firewall
→ Create Firewall Rule
```

Settings:

| Field | Value |
|---|---|
| Name | allow-3000 |
| Targets | All instances |
| Source IP | 0.0.0.0/0 |
| Protocols | tcp:3000 |

---

# 20. Production Best Practices

```text
✔ Use static IP
✔ Disable root login
✔ Use SSH keys
✔ Configure firewall
✔ Enable monitoring
✔ Use HTTPS
✔ Backup disks
✔ Use least privilege IAM
```

---

# 21. Common Troubleshooting

# SSH Not Working

Check:
```bash
gcloud compute ssh VM_NAME --zone ZONE
```

---

# Website Not Opening

Check:
```bash
sudo systemctl status nginx
```

---

# Port Closed

Check firewall rules.

---

# Disk Full

Check:
```bash
df -h
```

---

# 22. Recommended Setup for DevOps Practice

Install:

```bash
Docker
Kubernetes CLI
Node.js
Nginx
Git
Terraform
```

---

# 23. Install Docker on VM

```bash
sudo apt update

sudo apt install docker.io -y

sudo systemctl start docker

sudo systemctl enable docker
```

---

# 24. Install Git

```bash
sudo apt install git -y
```

---

# 25. Install Node.js

```bash
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -

sudo apt install -y nodejs
```

---

# 26. VM Architecture

```text
Local Machine
      ↓
SSH
      ↓
GCP VM Instance
      ↓
Applications
(Docker/Nginx/Node.js)
```

---

# 27. Official Documentation

- [Google Compute Engine Documentation](https://cloud.google.com/compute/docs?utm_source=chatgpt.com)
- [Google Cloud SDK Docs](https://cloud.google.com/sdk/docs?utm_source=chatgpt.com)
- [OpenSSH Documentation](https://www.openssh.com/manual.html?utm_source=chatgpt.com)
