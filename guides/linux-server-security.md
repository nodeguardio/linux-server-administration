# Linux Server Security: Essential Practices to Protect Your VPS

Linux servers are widely used for hosting websites, applications, databases, and business infrastructure. However, an improperly configured server can expose sensitive information and create opportunities for unauthorized access.

Securing a Linux server requires a combination of access controls, software updates, firewall rules, monitoring, and backup strategies.

This guide covers essential security practices for protecting Linux servers and VPS environments.

## Table of Contents

1. Why Linux Server Security Matters
2. Keep Your System Updated
3. Create a Non-Root Administrative User
4. Secure SSH Access
5. Configure a Firewall
6. Use Strong Authentication
7. Install and Configure Fail2ban
8. Enable Automatic Security Updates
9. Secure File Permissions
10. Configure Regular Backups
11. Monitor Server Logs
12. Use HTTPS and SSL/TLS
13. Perform Regular Security Reviews
14. Conclusion

## 1. Why Linux Server Security Matters

Linux server security helps protect:

- Website files and application data.
- Customer information.
- Database credentials.
- Administrative accounts.
- Server resources.
- Business operations.

A security incident can cause service interruptions, data exposure, unauthorized changes, and financial losses.

## 2. Keep Your System Updated

Outdated software can contain known vulnerabilities.

On Ubuntu or Debian-based systems, refresh package information:

```bash
sudo apt update
```

Install available updates:

```bash
sudo apt upgrade
```

Review packages that may require additional attention:

```bash
apt list --upgradable
```

Schedule updates regularly and review major upgrades before applying them to production systems.

## 3. Create a Non-Root Administrative User

Using the root account for everyday activities increases the impact of accidental or unauthorized administrative actions.

Create a separate user:

```bash
sudo adduser adminuser
```

Add the user to the sudo group:

```bash
sudo usermod -aG sudo adminuser
```

Test the account in a separate SSH session before restricting root access.

## 4. Secure SSH Access

SSH provides remote access to Linux servers.

### Use SSH key authentication

Generate an SSH key on your local computer:

```bash
ssh-keygen -t ed25519
```

Install the public key on your server:

```bash
ssh-copy-id adminuser@YOUR_SERVER_IP
```

Test key-based authentication before making further changes.

### Review SSH configuration

The SSH server configuration is commonly located at:

```text
/etc/ssh/sshd_config
```

Important settings to review include:

```text
PermitRootLogin
PasswordAuthentication
PubkeyAuthentication
```

Use settings appropriate for your environment.

**Important:** Do not disable password authentication or root login until you have confirmed that an alternative administrative account and SSH key work correctly. Keep a recovery method available.

After changing SSH configuration, validate it:

```bash
sudo sshd -t
```

If validation succeeds, reload the SSH service using the service name appropriate for your distribution:

```bash
sudo systemctl reload ssh
```

Test a new connection before closing your existing session.

## 5. Configure a Firewall

A firewall controls which network connections are permitted to reach your server.

Ubuntu includes UFW, a user-friendly firewall management tool.

Check its status:

```bash
sudo ufw status verbose
```

Allow SSH before enabling UFW:

```bash
sudo ufw allow OpenSSH
```

Allow web traffic when required:

```bash
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
```

Enable the firewall:

```bash
sudo ufw enable
```

Review the active rules:

```bash
sudo ufw status numbered
```

Only expose services that are required. Review cloud-provider firewalls and other network security controls as well.

## 6. Use Strong Authentication

Strong authentication reduces the risk of unauthorized account access.

Recommended practices:

- Use unique passwords for administrative accounts.
- Avoid sharing login credentials.
- Use SSH keys where appropriate.
- Protect private keys with passphrases.
- Enable multi-factor authentication where supported.
- Remove access for users who no longer require it.

Review local accounts regularly:

```bash
cut -d: -f1 /etc/passwd
```

This command lists account names. Review the results carefully rather than deleting accounts automatically.

## 7. Install and Configure Fail2ban

Fail2ban can help protect services by monitoring logs and temporarily banning IP addresses that repeatedly trigger configured authentication failures.

Install Fail2ban on Ubuntu:

```bash
sudo apt update
sudo apt install fail2ban
```

Check its service status:

```bash
sudo systemctl status fail2ban
```

Create a local configuration file rather than directly modifying the packaged default:

```bash
sudo nano /etc/fail2ban/jail.local
```

A basic SSH jail example is:

```ini
[sshd]
enabled = true
port = ssh
backend = systemd
maxretry = 5
findtime = 10m
bantime = 1h
```

Review the settings for your distribution and logging configuration before enabling the jail.

Restart the service:

```bash
sudo systemctl restart fail2ban
```

Check the SSH jail status:

```bash
sudo fail2ban-client status sshd
```

Fail2ban is an additional security measure, not a replacement for strong authentication and firewall protection.

## 8. Enable Automatic Security Updates

Ubuntu supports automatic installation of certain security updates through the unattended-upgrades package.

Install it:

```bash
sudo apt install unattended-upgrades
```

Configure automatic updates:

```bash
sudo dpkg-reconfigure unattended-upgrades
```

Review its configuration and logs regularly to confirm that updates are being installed as expected.

For production environments, test updates and plan reboots when necessary.

## 9. Secure File Permissions

Linux uses file permissions to control access to files and directories.

Review permissions using:

```bash
ls -l
```

For example, a private SSH directory should normally have restricted permissions:

```bash
chmod 700 ~/.ssh
```

An authorized SSH keys file should normally use:

```bash
chmod 600 ~/.ssh/authorized_keys
```

Avoid granting unnecessary write or administrative permissions.

Do not apply broad recursive permission changes to system directories without understanding their effects.

## 10. Configure Regular Backups

Backups help recover data after accidental deletion, hardware failures, or security incidents.

Important backup practices include:

- Back up website files.
- Back up databases.
- Protect backup credentials.
- Store copies separately from the production server.
- Encrypt sensitive backup data.
- Test restoration procedures regularly.

A backup that has never been tested may not be recoverable when needed.

## 11. Monitor Server Logs

Logs provide information about system activity, errors, and potential security events.

View recent system logs:

```bash
sudo journalctl -n 100
```

Check authentication-related logs on Ubuntu:

```bash
sudo tail -n 100 /var/log/auth.log
```

Check failed SSH login attempts:

```bash
sudo grep "Failed password" /var/log/auth.log
```

Review logs regularly and investigate unusual authentication attempts or unexpected service activity.

## 12. Use HTTPS and SSL/TLS

Websites should use HTTPS to protect data transmitted between visitors and the server.

Recommended practices:

- Use valid SSL/TLS certificates.
- Redirect HTTP traffic to HTTPS.
- Renew certificates before expiration.
- Use secure TLS configurations.
- Protect certificate private keys.

For Nginx websites, certificate management can be automated with appropriate tools such as Certbot, depending on your environment.

## 13. Perform Regular Security Reviews

Create a recurring security review process.

Review:

- Operating system updates.
- SSH access and administrative accounts.
- Firewall rules.
- Open network ports.
- File permissions.
- Authentication logs.
- Backup availability.
- SSL/TLS certificate status.
- Installed services and packages.

Document security changes so administrators can understand what has been modified.

## 14. Conclusion

Linux server security is an ongoing responsibility rather than a one-time configuration task.

By maintaining updates, protecting SSH access, configuring firewalls, managing permissions, monitoring logs, and maintaining reliable backups, administrators can strengthen their server security.

Regular security reviews help identify configuration problems before they become larger issues.

## About NodeGuard

NodeGuard provides hosting and server management solutions for businesses, developers, and infrastructure users.

Explore our website:

https://nodeguard.io/

Explore our services:

https://nodeguard.io/services

---

**Disclaimer:** This guide provides general educational information. Security configurations should be reviewed and tested for the specific operating system, application, and hosting environment before production deployment.
