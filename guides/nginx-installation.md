# How to Install Nginx on Ubuntu: Step-by-Step Guide

Nginx is a popular open-source web server used for hosting websites, serving static content, reverse proxying, and handling web traffic.

Its efficient architecture makes it a common choice for websites, web applications, and production infrastructure.

This guide explains how to install Nginx on Ubuntu, configure firewall access, manage the Nginx service, and verify that the web server is working correctly.

## Table of Contents

1. What Is Nginx?
2. Prerequisites
3. Update Ubuntu Packages
4. Install Nginx
5. Check Nginx Status
6. Configure the Firewall
7. Test Your Nginx Installation
8. Understand Nginx Configuration Files
9. Create a Server Block
10. Manage the Nginx Service
11. Troubleshoot Common Nginx Errors
12. Conclusion

## 1. What Is Nginx?

Nginx is a web server that can also function as:

- A reverse proxy.
- A load balancer.
- An HTTP cache.
- A static file server.
- A gateway for web applications.

It is commonly used with PHP applications, WordPress websites, APIs, and other web technologies.

## 2. Prerequisites

Before installing Nginx, make sure you have:

- An active Ubuntu VPS.
- SSH access to your server.
- A user account with sudo privileges.
- An internet connection from your server.
- A public IP address.

## 3. Update Ubuntu Packages

Connect to your Ubuntu VPS and refresh the package lists:

```bash
sudo apt update
```

Install available package updates:

```bash
sudo apt upgrade
```

This helps ensure that your server has the latest available package information and updates from its configured repositories.

## 4. Install Nginx

Install Nginx using Ubuntu's package manager:

```bash
sudo apt install nginx
```

Confirm the installation:

```bash
nginx -v
```

This displays the installed Nginx version.

## 5. Check Nginx Status

Check whether the Nginx service is running:

```bash
sudo systemctl status nginx
```

If the service is not running, start it:

```bash
sudo systemctl start nginx
```

Enable Nginx to start automatically when the server boots:

```bash
sudo systemctl enable nginx
```

Verify the service again:

```bash
sudo systemctl status nginx
```

## 6. Configure the Firewall

If UFW is enabled, allow HTTP and HTTPS traffic.

Check the available Nginx application profiles:

```bash
sudo ufw app list
```

For an HTTP and HTTPS setup, use:

```bash
sudo ufw allow 'Nginx Full'
```

Check firewall rules:

```bash
sudo ufw status
```

If UFW is not enabled, first review your existing SSH and firewall configuration before enabling it. Make sure remote administration access is allowed.

## 7. Test Your Nginx Installation

Find your server's public IP address through your VPS provider's dashboard.

Open the following address in your browser:

```text
http://YOUR_SERVER_IP
```

If Nginx is installed and configured correctly, you should see the default Nginx welcome page.

You can also test the local HTTP response from the VPS:

```bash
curl -I http://localhost
```

A successful response typically includes an HTTP status such as:

```text
HTTP/1.1 200 OK
```

## 8. Understand Nginx Configuration Files

Ubuntu's standard Nginx installation uses the following directories:

| Location | Purpose |
|---|---|
| `/etc/nginx/` | Main configuration directory |
| `/etc/nginx/nginx.conf` | Main Nginx configuration |
| `/etc/nginx/sites-available/` | Available website configurations |
| `/etc/nginx/sites-enabled/` | Enabled website configurations |
| `/var/www/html/` | Default website document root |
| `/var/log/nginx/` | Nginx logs |

Understanding these locations makes it easier to configure and troubleshoot websites.

## 9. Create a Server Block

A server block allows Nginx to serve a website using a particular domain name.

Create a configuration file:

```bash
sudo nano /etc/nginx/sites-available/example.com
```

Add a basic configuration:

```nginx
server {
    listen 80;
    listen [::]:80;

    server_name example.com www.example.com;

    root /var/www/example.com;
    index index.html index.htm;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

Replace `example.com` with your actual domain.

Create the website directory:

```bash
sudo mkdir -p /var/www/example.com
```

Create a basic test page:

```bash
echo "<h1>Welcome to my website</h1>" | sudo tee /var/www/example.com/index.html
```

Enable the server block:

```bash
sudo ln -s /etc/nginx/sites-available/example.com /etc/nginx/sites-enabled/
```

Check the configuration syntax:

```bash
sudo nginx -t
```

If the test succeeds, reload Nginx:

```bash
sudo systemctl reload nginx
```

Make sure the domain's DNS records point to your VPS before testing the website through its domain name.

## 10. Manage the Nginx Service

Here are some useful commands for managing Nginx.

Check status:

```bash
sudo systemctl status nginx
```

Start Nginx:

```bash
sudo systemctl start nginx
```

Stop Nginx:

```bash
sudo systemctl stop nginx
```

Restart Nginx:

```bash
sudo systemctl restart nginx
```

Reload configuration:

```bash
sudo systemctl reload nginx
```

Test configuration syntax:

```bash
sudo nginx -t
```

Always test the configuration before reloading or restarting the service.

## 11. Troubleshoot Common Nginx Errors

### Nginx Service Failed to Start

Check the service status:

```bash
sudo systemctl status nginx
```

Inspect recent logs:

```bash
sudo journalctl -u nginx -n 50 --no-pager
```

### Configuration Test Failed

Run:

```bash
sudo nginx -t
```

Check the reported file and line number for syntax errors.

### Website Not Loading

Check:

- Whether Nginx is running.
- Whether the domain points to the correct server IP.
- Whether firewall rules allow HTTP and HTTPS.
- Whether the server block is enabled.
- Whether the website files have appropriate permissions.

### 502 Bad Gateway

A 502 error often occurs when Nginx cannot obtain a valid response from an upstream application or service.

Check the upstream application, its listening port, and Nginx error logs:

```bash
sudo tail -n 50 /var/log/nginx/error.log
```

## 12. Conclusion

Nginx is a flexible web server that can support websites, applications, and reverse-proxy configurations.

By installing Nginx, configuring server blocks, managing firewall access, and monitoring service status, you can establish a foundation for hosting websites on an Ubuntu VPS.

## Further Reading

For a more detailed installation walkthrough, visit the NodeGuard blog:

https://nodeguard.io/blog/how-to-install-nginx-on-ubuntu/

## About NodeGuard

NodeGuard provides hosting and server management solutions.

Website: https://nodeguard.io/

---

**Disclaimer:** Test configurations in an appropriate environment before applying them to production servers. Use valid DNS settings, appropriate file permissions, and HTTPS for public websites.
