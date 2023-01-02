# Lab Environment Setup Guide
### DVWA on VirtualBox — Isolated Local Lab |

---

## Overview

This guide documents how I set up the isolated lab environment used for the Project web application security study. Everything runs locally on a single laptop using VirtualBox — no internet connection required, no external systems involved.

>all software is open source or free tier

---

## What You Need

| Software | Version Used | Download |
|----------|-------------|---------|
| VirtualBox | 7.0 | virtualbox.org |
| Kali Linux ISO .4 | kali.org/get-kali |
| DVWA (via XAMPP or Docker) | v1.10 | github.com/digininja/DVWA |

**Hardware minimum:**
- 8GB RAM (4GB for Kali VM, 2GB for DVWA VM, 2GB for host)
- 40GB free disk space
- Any modern CPU with virtualisation support (Intel VT-x or AMD-V)

---

## Step 1 — Enable Virtualisation in BIOS

Before VirtualBox works properly, CPU virtualisation must be enabled in BIOS/UEFI.

1. Restart computer and enter BIOS (usually F2, F10, Del, or Esc during boot)
2. Find "Virtualisation Technology", "Intel VT-x", or "AMD-V"
3. Set to **Enabled**
4. Save and exit

**How to verify on Windows (after boot):**
```
Task Manager → Performance → CPU → Virtualisation: Enabled
```

---

## Step 2 — Install VirtualBox

1. Download VirtualBox installer from virtualbox.org
2. Run installer, accept defaults
3. Also install the **VirtualBox Extension Pack** (same download page) — adds USB 2.0/3.0 support

---

## Step 3 — Set Up the Kali Linux VM (Attacker Machine)

### 3.1 Download Kali Linux

- Go to kali.org/get-kali
- Download **Kali Linux VirtualBox** (pre-built .ova file — easiest option)
- File size ~3GB

### 3.2 Import into VirtualBox

1. Open VirtualBox
2. File → Import Appliance
3. Select the downloaded .ova file
4. Review settings — increase RAM to 4096MB if possible
5. Click Import

### 3.3 First boot

1. Default credentials: `kali` / `kali`
2. Open terminal and update:

```bash
sudo apt update && sudo apt upgrade -y
```

### 3.4 Configure network adapter

This is the critical step for isolation:

1. In VirtualBox, select Kali VM → Settings → Network
2. Adapter 1: Set to **Host-Only Adapter**
3. Select `vboxnet0` from the dropdown
4. Click OK

---

## Step 4 — Set Up the DVWA VM (Target Machine)

### Option A — DVWA on a Debian/Ubuntu VM (what I used)

**4.1 Create new VM:**
1. New → Name: "DVWA-Target" → Type: Linux → Version: Debian (64-bit)
2. RAM: 1024MB
3. Create new virtual hard disk: 20GB, VDI, dynamically allocated

**4.2 Install Debian:**
1. Download Debian netinstall ISO from debian.org
2. Mount ISO in VM settings: Storage → Optical Drive → Choose ISO
3. Boot VM and follow Debian installer
4. Install minimal system (no desktop needed)
5. Note the root password you set

**4.3 Install LAMP stack:**

```bash
# Login as root
apt update
apt install -y apache2 php php-mysqli mysql-server git curl

# Start services
systemctl start apache2
systemctl start mysql
systemctl enable apache2
systemctl enable mysql
```

**4.4 Install DVWA:**

```bash
# Clone DVWA into web root
cd /var/www/html
git clone https://github.com/digininja/DVWA.git dvwa

# Set permissions
chown -R www-data:www-data /var/www/html/dvwa
chmod -R 755 /var/www/html/dvwa

# Copy and edit config file
cp /var/www/html/dvwa/config/config.inc.php.dist \
 /var/www/html/dvwa/config/config.inc.php
nano /var/www/html/dvwa/config/config.inc.php
```

**4.5 Configure DVWA database settings in config.inc.php:**

```php
$_DVWA[ 'db_server' ] = '127.0.0.1';
$_DVWA[ 'db_database' ] = 'dvwa';
$_DVWA[ 'db_user' ] = 'dvwa';
$_DVWA[ 'db_password' ] = 'p@ssw0rd';
```

**4.6 Create MySQL database and user:**

```bash
mysql -u root -p
```

```sql
CREATE DATABASE dvwa;
CREATE USER 'dvwa'@'localhost' IDENTIFIED BY 'p@ssw0rd';
GRANT ALL ON dvwa.* TO 'dvwa'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

**4.7 Configure PHP settings:**

```bash
nano /etc/php/7.4/apache2/php.ini
# Find and change:
# allow_url_include = Off → allow_url_include = On (for DVWA file inclusion module)
# display_errors = Off → display_errors = On (to see SQL errors in learning)

systemctl restart apache2
```

**4.8 Set network to Host-Only:**

In VirtualBox settings for DVWA VM:
- Network → Adapter 1 → Host-Only Adapter → `vboxnet0`

---

## Step 5 — Configure the Host-Only Network

The host-only network needs an IP range configured.

1. VirtualBox → File → Host Network Manager
2. Select `vboxnet0`
3. Set IPv4 Address: `192.168.56.1`
4. Set IPv4 Network Mask: `255.255.255.0`
5. DHCP Server: Enabled
 - Server Address: `192.168.56.100`
 - Lower bound: `192.168.56.101`
 - Upper bound: `192.168.56.254`

---

## Step 6 — Find VM IP Addresses

### On DVWA VM:
```bash
ip addr show
# Look for inet address on eth0 or enp0s3
# Should be something like 192.168.56.101
```

### On Kali VM:
```bash
ip addr show
# Should be 192.168.56.102 or similar
```

---

## Step 7 — Complete DVWA Setup

1. On the Kali VM, open Firefox
2. Go to `http://192.168.56.101/dvwa/setup.php`
3. Click **Create / Reset Database**
4. Wait for success message
5. Go to `http://192.168.56.101/dvwa/login.php`
6. Login: `admin` / `password`
7. Go to **DVWA Security** (left menu)
8. Set security level to **Low**
9. Click Submit

---

## Step 8 — Verify Everything Works

From Kali VM terminal:

```bash
# Verify DVWA is reachable
ping 192.168.56.101

# Verify web server responds
curl -I http://192.168.56.101/dvwa/login.php

# Should return HTTP/1.1 200 OK
```

---

## Step 9 — Take Snapshots

Before starting any testing, take VirtualBox snapshots of both VMs. This allows instant rollback to a clean state.

**On each VM:**
- Machine → Take Snapshot → Name: "Clean baseline — pre-testing"

After any major change or if the lab gets messy:
- Machine → Snapshots → Select "Clean baseline" → Restore

---

## Network Architecture Diagram

```

 Windows 10 Host 
 
   
  Kali Linux   DVWA Target  
  192.168.56.102  192.168.56.101  
  (Attacker)   Apache + PHP  
    MySQL + DVWA  
   
   
  
  
 vboxnet0 (Host-Only) 
 192.168.56.0/24 
 NO INTERNET ACCESS 

```

---

## Troubleshooting

**DVWA shows database connection error:**
```bash
# Check MySQL is running
systemctl status mysql
# Check credentials in config.inc.php match MySQL user
mysql -u dvwa -pp@ssw0rd dvwa
```

**Can't reach DVWA from Kali:**
```bash
# Check both VMs are on Host-Only adapter
# Ping the target from Kali
ping 192.168.56.101
# Check Apache is running on target
systemctl status apache2
```

**VirtualBox won't start VMs (virtualisation error):**
- Enable VT-x/AMD-V in BIOS (see Step 1)
- On Windows: Disable Hyper-V if enabled
 `bcdedit /set hypervisorlaunchtype off` (run as Administrator, then reboot)

---

## Security Note

This lab is fully isolated from the internet and from your main network. The host-only adapter means:
- VMs cannot connect to the internet
- VMs cannot connect to your home/office network
- VMs can only communicate with each other and with the host machine
- No traffic leaves your computer

This makes the lab completely safe to use for learning offensive security techniques.

---

_@kayShahbaaz (kayn0x)_