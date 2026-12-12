# How to Set Up an Ubuntu VPS: A Beginner's Guide

Setting up an Ubuntu Virtual Private Server (VPS) is an important first step for hosting websites, deploying applications, and managing online infrastructure.

This guide explains how to configure a fresh Ubuntu VPS, establish secure SSH access, update system packages, create a non-root user, and configure basic firewall protection.

## Table of Contents

1. What Is an Ubuntu VPS?
2. Prerequisites
3. Connect to Your VPS Using SSH
4. Update Ubuntu Packages
5. Create a New User
6. Configure SSH Key Authentication
7. Configure the UFW Firewall
8. Check Server Resources
9. Verify Your Configuration
10. Common VPS Setup Problems
11. Conclusion

## 1. What Is an Ubuntu VPS?

An Ubuntu VPS is a virtual server running the Ubuntu Linux operating system. It provides dedicated virtual resources, including CPU, RAM, and storage, within a virtualized hosting environment.

You can use an Ubuntu VPS for:

- Hosting websites and applications.
- Running databases and web servers.
- Deploying development environments.
- Managing cloud infrastructure.
- Running automation scripts.
- Hosting APIs and backend services.

## 2. Prerequisites

Before starting, make sure you have:

- An active Ubuntu VPS.
- The server's public IP address.
- SSH access credentials.
- An SSH client (Terminal on Linux/macOS or PowerShell on Windows).
- An account with administrative privileges.

You should also confirm that your VPS provider has completed the initial server provisioning.

## 3. Connect to Your VPS Using SSH

SSH (Secure Shell) allows you to connect to and manage your remote Linux server securely.

Open your terminal and execute:

```bash
ssh root@YOUR_SERVER_IP
```

Replace `YOUR_SERVER_IP` with your actual VPS IP address.

If SSH uses a custom port, specify it with:

```bash
ssh -p YOUR_SSH_PORT root@YOUR_SERVER_IP
```

When connecting for the first time, SSH may ask you to verify the server's host key.

Only accept it after verifying the server fingerprint through a trusted channel.

## 4. Update Ubuntu Packages

Keeping your operating system updated helps address known security vulnerabilities and software issues.

First, refresh the package lists:

```bash
sudo apt update
```

Next, install available package updates:

```bash
sudo apt upgrade
```

You can check the Ubuntu release information using:

```bash
lsb_release -a
```

After major system updates, check whether a reboot is recommended:

```bash
[ -f /var/run/reboot-required ] && echo "Reboot recommended"
```

Schedule any required reboot during an appropriate maintenance window.

## 5. Create a New User

For routine server administration, avoid using the root account directly.

Create a new administrative user:

```bash
adduser adminuser
```

Replace `adminuser` with your preferred username.

Grant administrative privileges through the sudo group:

```bash
usermod -aG sudo adminuser
```

Verify group membership:

```bash
groups adminuser
```

Before closing your existing root session, open another terminal and confirm that the new user can log in and execute administrative commands.

## 6. Configure SSH Key Authentication

SSH keys provide a more secure authentication method than password-only SSH access.

### Generate an SSH key

On your local computer, run:

```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
```

Protect your private key with a passphrase.

### Copy the public key to your VPS

On systems that support `ssh-copy-id`, use:

```bash
ssh-copy-id adminuser@YOUR_SERVER_IP
```

Alternatively, install the public key manually in:

```text
/home/adminuser/.ssh/authorized_keys
```

Ensure the permissions are correct:

```bash
chmod 700 /home/adminuser/.ssh
chmod 600 /home/adminuser/.ssh/authorized_keys
```

Test key-based login in a separate terminal before changing SSH authentication settings.

**Important:** Never share your private SSH key. Do not disable password authentication until key-based access has been successfully tested and you have a recovery method.

## 7. Configure the UFW Firewall

UFW (Uncomplicated Firewall) provides a straightforward way to manage firewall rules on Ubuntu.

Check its current status:

```bash
sudo ufw status verbose
```

Allow SSH connections before enabling the firewall:

```bash
sudo ufw allow OpenSSH
```

If SSH uses a custom port, allow that specific port instead:

```bash
sudo ufw allow YOUR_SSH_PORT/tcp
```

Allow HTTP and HTTPS traffic if you plan to host websites:

```bash
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
```

Enable UFW:

```bash
sudo ufw enable
```

Verify the firewall configuration:

```bash
sudo ufw status numbered
```

**Important:** Confirm that your SSH access remains available before enabling or changing firewall rules. Also review any cloud-provider firewall or network security rules.

## 8. Check Server Resources

Monitor the basic resources available on your VPS.

### Check CPU and system load

```bash
uptime
```

### Check available memory

```bash
free -h
```

### Check disk usage

```bash
df -h
```

### Check storage devices

```bash
lsblk
```

These commands help you understand the current resource usage of your server.

## 9. Verify Your Configuration

Before deploying an application, confirm that your basic VPS setup is working.

Run:

```bash
whoami
```

Check your Ubuntu version:

```bash
lsb_release -a
```

Check firewall status:

```bash
sudo ufw status
```

Check SSH service status:

```bash
sudo systemctl status ssh
```

Check system resources:

```bash
free -h
df -h
uptime
```

Review the results and resolve any configuration issues before proceeding.

## 10. Common VPS Setup Problems

### SSH Connection Refused

Possible causes:

- SSH service is not running.
- The wrong SSH port is being used.
- Firewall rules are blocking access.

Check the SSH service and network firewall configuration.

### Permission Denied

Possible causes:

- Incorrect username.
- Incorrect SSH key.
- Incorrect permissions on SSH files.

Verify your login credentials and SSH key configuration.

### Insufficient Disk Space

Check storage usage:

```bash
df -h
```

Identify large directories before removing files. Avoid deleting system files without understanding their purpose.

## 11. Conclusion

Setting up an Ubuntu VPS involves more than simply connecting to a server. Proper user management, software updates, SSH authentication, firewall configuration, and resource monitoring are important parts of a reliable server environment.

Following these steps provides a foundation for hosting websites, deploying applications, and managing Linux infrastructure.

## About NodeGuard

NodeGuard provides hosting and server management solutions for businesses, developers, and infrastructure users.

Explore our website:

https://nodeguard.io/

Explore our hosting services:

https://nodeguard.io/web-hosting

---

**Disclaimer:** This guide is for educational purposes. Commands and configurations should be reviewed and tested against your Ubuntu version and hosting environment before production use.
