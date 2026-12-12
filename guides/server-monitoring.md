# Linux Server Monitoring: How to Monitor CPU, RAM, Disk, and Network Usage

Monitoring is an important part of Linux server administration. It helps administrators understand server performance, identify resource bottlenecks, investigate errors, and maintain service availability.

Whether you manage a small VPS or a production server, regularly monitoring system resources can help you detect potential problems before they affect users.

This guide explains how to monitor CPU usage, memory, disk space, running processes, network connections, and system logs using common Linux commands.

## Table of Contents

1. What Is Linux Server Monitoring?
2. Check CPU Usage
3. Monitor RAM and Memory Usage
4. Check Disk Space
5. Monitor Running Processes
6. Monitor System Uptime and Load
7. Monitor Network Connections
8. Check Service Status
9. Review System Logs
10. Monitor Nginx Logs
11. Useful Monitoring Tools
12. Create a Basic Monitoring Routine
13. Conclusion

## 1. What Is Linux Server Monitoring?

Linux server monitoring involves observing system resources and services to understand server health and performance.

Important monitoring areas include:

- CPU utilization.
- RAM and memory usage.
- Disk space and storage.
- Running processes.
- Network activity.
- System uptime and load.
- Application and service availability.
- System logs and errors.

Monitoring helps administrators identify resource shortages, service failures, and unusual system activity.

## 2. Check CPU Usage

CPU monitoring helps identify processes that consume excessive processing resources.

### Use the top command

```bash
top
```

The output provides information about:

- Running processes.
- CPU utilization.
- Memory usage.
- System load.
- Process IDs.

Press `q` to exit.

### Use the uptime command

```bash
uptime
```

This displays system uptime and load averages over different time intervals.

Load average should be interpreted in relation to the number of available CPU cores and the system's workload.

## 3. Monitor RAM and Memory Usage

Memory monitoring helps identify whether applications are consuming more RAM than expected.

Use:

```bash
free -h
```

The command displays memory statistics in a human-readable format.

Important fields include:

- Total memory.
- Used memory.
- Free memory.
- Shared memory.
- Available memory.
- Swap usage.

Pay particular attention to available memory rather than judging system health using the free-memory figure alone.

## 4. Check Disk Space

Insufficient disk space can affect applications, databases, logs, and system services.

Check filesystem usage:

```bash
df -h
```

This displays total, used, and available storage for mounted filesystems.

To identify large directories, use:

```bash
sudo du -sh /var/log
sudo du -sh /var/www
sudo du -sh /home
```

You can also inspect storage devices:

```bash
lsblk
```

Investigate large files and directories before deleting anything.

## 5. Monitor Running Processes

Processes are programs currently running on the server.

Use:

```bash
ps aux
```

This displays running processes and their resource usage.

To find a particular process, for example Nginx:

```bash
ps aux | grep nginx
```

To monitor processes interactively:

```bash
top
```

You can also install htop for a more user-friendly process-monitoring interface:

```bash
sudo apt update
sudo apt install htop
```

Run it:

```bash
htop
```

## 6. Monitor System Uptime and Load

System uptime provides information about how long the server has been running.

Use:

```bash
uptime
```

For more detailed CPU and system statistics, install sysstat:

```bash
sudo apt install sysstat
```

Run:

```bash
mpstat -P ALL 1 5
```

This displays CPU statistics at one-second intervals for five reports.

These metrics can help identify CPU utilization patterns and potential processing bottlenecks.

## 7. Monitor Network Connections

Network monitoring helps administrators understand traffic and active connections.

Check network interfaces:

```bash
ip addr
```

Display routing information:

```bash
ip route
```

View listening TCP and UDP ports:

```bash
sudo ss -tulpn
```

Check active network connections:

```bash
ss -tun
```

Review unexpected listening services and confirm that only required ports are exposed.

## 8. Check Service Status

Linux services are commonly managed through systemd.

Check the status of Nginx:

```bash
sudo systemctl status nginx
```

Check SSH:

```bash
sudo systemctl status ssh
```

List failed services:

```bash
systemctl --failed
```

If a service fails, inspect its logs before restarting or changing its configuration.

## 9. Review System Logs

System logs help administrators investigate errors, service failures, and unusual activity.

View recent system logs:

```bash
sudo journalctl -n 100
```

View logs from the current boot:

```bash
sudo journalctl -b
```

Follow new system log entries:

```bash
sudo journalctl -f
```

To inspect logs for a particular service:

```bash
sudo journalctl -u nginx
```

Logs should be reviewed regularly to identify recurring errors and unexpected behavior.

## 10. Monitor Nginx Logs

If your VPS hosts websites through Nginx, its access and error logs can provide useful information.

Common log locations on Ubuntu include:

```text
/var/log/nginx/access.log
/var/log/nginx/error.log
```

View recent access log entries:

```bash
sudo tail -n 50 /var/log/nginx/access.log
```

View recent error log entries:

```bash
sudo tail -n 50 /var/log/nginx/error.log
```

Follow the error log in real time:

```bash
sudo tail -f /var/log/nginx/error.log
```

These logs can help investigate:

- HTTP 404 errors.
- HTTP 502 Bad Gateway errors.
- Upstream application failures.
- Unexpected requests.
- Configuration problems.

Remember that access logs may contain IP addresses and other potentially sensitive information. Protect them appropriately.

## 11. Useful Monitoring Tools

Several tools can help administrators monitor Linux server performance.

### top

A built-in process monitoring utility that displays CPU, memory, and process information.

### htop

An interactive process viewer with a more user-friendly interface.

### vmstat

Displays information about processes, memory, swap, CPU, and system activity.

Example:

```bash
vmstat 1 5
```

### iostat

Provides CPU and disk input/output statistics when the sysstat package is installed.

Example:

```bash
iostat -xz 1 5
```

### Prometheus and Grafana

Prometheus can collect and store monitoring metrics, while Grafana can visualize metrics through dashboards.

These tools are useful for more advanced monitoring environments.

## 12. Create a Basic Monitoring Routine

A regular monitoring routine makes it easier to detect performance changes.

| Monitoring Area | Command | What to Check |
|---|---|---|
| CPU and load | `uptime` | System load |
| RAM | `free -h` | Available memory |
| Disk | `df -h` | Filesystem usage |
| Processes | `top` | Resource-intensive processes |
| Network | `ss -tulpn` | Listening ports |
| Services | `systemctl --failed` | Failed services |
| System logs | `journalctl -n 100` | Recent errors |
| Nginx logs | `tail` | Web server activity |

Monitoring frequency depends on server workload, business requirements, and operational risk.

For production systems, consider automated monitoring and alerts rather than relying only on manual checks.

## 13. Conclusion

Linux server monitoring helps administrators maintain system performance, identify resource bottlenecks, and troubleshoot application and infrastructure problems.

By regularly checking CPU usage, memory, disk space, processes, network connections, and system logs, administrators can better understand server health and respond to issues.

For production environments, combining command-line monitoring with centralized dashboards and alerting systems provides better visibility.

## About NodeGuard

NodeGuard provides hosting and server management solutions for businesses, developers, and infrastructure users.

Website:

https://nodeguard.io/

Explore our services:

https://nodeguard.io/services

---

**Disclaimer:** Monitoring commands and tools may vary across Linux distributions. Test monitoring configurations in your environment and protect logs and monitoring data from unauthorized access.
