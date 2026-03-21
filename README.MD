# Linux System Administration Home Lab

## Overview
This project demonstrates hands-on Linux system administration in a virtualized environment. It covers user and group management, file permission enforcement, SSH hardening, firewall configuration, and automated backup scripting.

Technologies used:
- Ubuntu 24.04 LTS
- VirtualBox
- Bash scripting
- OpenSSH
- UFW (firewall)
- Cron (task scheduling)

## Key Skills Demonstrated
- Linux system administration
- User and group management
- File permission and access control
- SSH configuration and hardening
- Firewall configuration using UFW
- Bash scripting and automation
- Task scheduling with cron

---

## Phase 0 – Environment Setup

### Objective
Deploy Ubuntu 24.04 LTS in a virtualized environment and prepare it for system administration tasks.

## Host Environment
- Windows 11
- Oracle VM VirtualBox
- 4 GB RAM allocated
- 2 CPU cores
- 30 GB dynamically allocated disk
- NAT networking

## Guest Operating System
- Ubuntu 24.04.4 LTS (noble)
- Hostname: admin-lab
- Primary Administrative User: finityadmin
- IP Address (NAT): 10.0.2.15

## Installation Steps Performed
1. Created virtual machine in VirtualBox
2. Allocated 4096 MB RAM and 2 CPUs
3. Configured NAT networking
4. Installed Ubuntu using interactive installation
5. Created primary administrative user `finityadmin`
6. Set hostname to `admin-lab`
7. Updated system using apt update and apt upgrade


## Verification Results
- Hostname confirmed as `admin-lab`
- OS confirmed as Ubuntu 24.04.4 LTS
- Network interface obtained NAT IP address 10.0.2.15

## Commands Used
    hostname
    lsb_release -a
    ip a

---

## Phase 1 – User and Group Management

### Groups Created
- eng
- hr
- sec

### Commands Used
    sudo groupadd eng
    sudo groupadd hr
    sudo groupadd sec
    sudo useradd -m -G eng alice
    sudo useradd -m -G hr bob
    sudo useradd -m -G sec charlie

---

## Phase 2 – File Permissions and Access Control

### Directory Structure
Created departmental directories to simulate organizational data separation:
- /company/eng
- /company/hr
- /company/sec

### Ownership Configuration
Assigned group ownership based on department:
- eng → engineering group
- hr → human resources group
- sec → security group

### Permissions Applied
    
    chmod 770

This enforces:
- Full access for owner and group
- No access for others

### Access Testing
- Users could access their own department directories
- Access to other department directories was denied

This demonstrates implementation of the principle of least privilege.

---

## Phase 3 – SSH Configuration and Hardening

### SSH Installation
Installed and enabled OpenSSH server to allow remote access.

### Configuration Changes
Modified SSH configuration to improve security:
- Disabled root login
- Restricted access to specific user (`finityadmin`)
- Configured SSH service using systemctl

### Commands Used
    sudo apt install openssh-server -y
    sudo systemctl enable ssh
    sudo systemctl start ssh
    sudo systemctl status ssh
    ssh finityadmin@localhost
    sudo nano /etc/ssh/sshd_config
    sudo systemctl restart ssh
    sudo systemctl restart ssh.socket
    sudo ss -tulnp | grep ssh
    ssh -p 2222 finityadmin@localhost

### SSH Verification/Connection
![SSH Config](screenshots/15-ssh-port-verification&connection.png)

### Result
- SSH access successfully established
- Remote login restricted to authorized user
- Basic hardening applied
- Updated SSH socket-activated service after changing the port to 2222
- Verified SSH was listening on port 2222 using `ss -tulnp`
- Successfully authenticated to localhost over SSH on the custom port

---

## Phase 4 – Firewall Configuration

### Firewall Tool
Configured UFW (Uncomplicated Firewall) to control inbound access to the system.

### Rules Applied
- Allowed inbound TCP port 2222 for SSH
- Enabled host firewall protection
- Verified SSH access remained available after firewall activation

### Commands Used
    sudo apt install ufw -y
    sudo ufw status verbose
    sudo ufw allow 2222/tcp
    sudo ufw enable
    sudo ufw status verbose
    ssh -p 2222 finityadmin@localhost

### UFW Setup
![UFW Setup](screenshots/17-ufw-setup.png)

### Result
- Firewall enabled successfully
- Custom SSH port remained accessible
- Basic host-based network filtering implemented


---

## Phase 5 – Backup Automation

### Backup Script Implementation
A Bash script (`backup.sh`) was created to archive the `/company` directory and store compressed backups in a designated directory.

### Script Details
- Backup directory: `/home/finityadmin/backups`
- Source directory: `/company`
- Filename format: `company-backup-YYYY-MM-DD.tar.gz`
- Compression method: `tar` with gzip (`-czvf`)

### Backup Script
![Backup Script](screenshots/20-backup-script.png)

### Script Code
#!/bin/bash

BACKUP_DIR="/home/finityadmin/backups"
SOURCE_DIR="/company"
DATE=$(date +%F)

mkdir -p $BACKUP_DIR

tar -czvf $BACKUP_DIR/company-backup-$DATE.tar.gz $SOURCE_DIR

### Backup Automation
Created a Bash backup script to archive the `/company` directory into `/home/finityadmin/backups` using date-based filenames.

### Privilege Consideration
Because departmental directories were protected with restrictive permissions (`770`), the backup operation required elevated privileges. This preserved the access control model while allowing administrative backup execution.

### Commands Used
    nano backup.sh
    chmod +x backup.sh
    sudo ./backup.sh
    ls backups
    crontab -e
    crontab -l

### Results
- Backup archives successfully created in /home/finityadmin/backups
- Backup filenames include timestamps for version tracking
- Automation ensures consistent daily backups
- Access control model preserved without modifying permissions

