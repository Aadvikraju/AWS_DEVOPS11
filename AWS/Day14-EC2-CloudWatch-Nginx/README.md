# Day 14 – EC2 Troubleshooting, CloudWatch, SNS and Nginx

## Overview

In Day 14, I practiced AWS EC2 troubleshooting, Linux resource monitoring, log management, CloudWatch monitoring, SNS email notifications, and Nginx website deployment.

## 1. EC2 Ubuntu System Investigation

### Commands

```bash
whoami
hostname
hostnamectl
uptime
free -h
df -h
```

### Actual results

Hostname:

```text
ip-10-0-0-163
```

Memory:

```text
Mem: 908Mi total, 310Mi used, 376Mi free, 598Mi available
Swap: 0B
```

Disk:

```text
/dev/root  6.7G  2.9G  3.8G  43%
```

## 2. CPU Troubleshooting

```bash
top
ps aux --sort=-%cpu | head
```

Purpose:
- Identify high CPU processes.
- Monitor CPU utilization in real time.
- Identify the PID of a process.

## 3. Memory Troubleshooting

```bash
free -h
ps aux --sort=-%mem | head
```

Investigate a specific process:

```bash
ps -p 613 -o pid,ppid,%cpu,%mem,rss,etime,cmd
systemctl status snapd
```

### Actual result

```text
PID: 613
PPID: 1
CPU: 0.0%
Memory: 4.5%
RSS: 42732 KB
Command: /usr/lib/snapd/snapd
```

The snapd service was active and running.

## 4. Disk Utilization Investigation

```bash
df -h
sudo du -sh /var/log
sudo du -ah /var/log | sort -rh | head -10
```

### Actual results

```text
/var/log: approximately 71 MB
/var/log/journal: approximately 63 MB
/var/log/sysstat: approximately 2.4 MB
/var/log/syslog.1: approximately 1.3 MB
```

## 5. Journal Logs

```bash
sudo journalctl --disk-usage
sudo journalctl --list-boots
sudo journalctl -p err -n 20
sudo journalctl -b
sudo journalctl -b -1
sudo journalctl -b -1 -p err
sudo journalctl -u snapd
```

Actual observation:
- Current boot index: 0.
- Previous boot index: -1.
- An SSH connection-reset message was observed in the error output.

## 6. Logrotate

```bash
logrotate --version
cat /etc/logrotate.conf
cat /etc/logrotate.d/rsyslog
cat /etc/logrotate.d/nginx
sudo logrotate --debug /etc/logrotate.conf
```

Actual version:

```text
logrotate 3.22.0
```

Important Nginx logrotate settings:

```text
daily
rotate 14
compress
delaycompress
missingok
notifempty
```

Check timer and service:

```bash
systemctl status logrotate.timer
systemctl status logrotate.service
sudo journalctl -u logrotate.service -n 20 --no-pager
```

Actual service result:

```text
Starting logrotate.service
Deactivated successfully
Finished logrotate.service
```

Check deleted-but-open files:

```bash
sudo lsof +L1
```

## 7. CloudWatch CPU Monitoring

Navigation:

```text
CloudWatch
→ Metrics
→ All metrics
→ EC2
→ Per-Instance Metrics
→ CPUUtilization
```

Actual CPU readings observed:

```text
0.111%
1.82%
```

Both values indicated low CPU utilization.

## 8. CloudWatch CPU Alarm

Alarm configuration:

```text
Alarm name: EC2-CPU-Above-80
Metric: CPUUtilization
Statistic: Average
Period: 5 minutes
Threshold: Greater than 80%
Datapoints to alarm: 1
```

Actual alarm condition:

```text
CPUUtilization > 80
for 1 datapoints within 5 minutes
```

Alarm states:

```text
OK
ALARM
INSUFFICIENT_DATA
```

Actual result:
The alarm initially showed Insufficient data and later changed to OK.

## 9. Amazon SNS Email Notification

Created SNS topic:

```text
EC2-CPU-Alerts
```

Subscription configuration:

```text
Protocol: Email
Endpoint: Confirmed email address
```

The subscription confirmation email was received and confirmed.

Connected the SNS topic to the CloudWatch alarm under the In alarm notification setting.

Notification architecture:

```text
EC2
 |
 v
CloudWatch Metrics
 |
 v
CloudWatch Alarm
 |
 v
Amazon SNS
 |
 v
Email Notification
```

## 10. Nginx Website Deployment

Check website files:

```bash
ls -l /var/www/html/
```

Actual output:

```text
total 8
-rw-r--r-- 1 root root 220 Nov 23 17:08 index.html
-rw-r--r-- 1 root root 615 Nov 22 09:32 index.nginx-debian.html
```

Verify Nginx:

```bash
curl -I http://localhost
```

Actual output:

```text
HTTP/1.1 200 OK
```

Update website:

```bash
sudo nano /var/www/html/index.html
```

HTML deployed:

```html
<!DOCTYPE html>
<html>
<head>
    <title>AWS DevOps Project</title>
</head>
<body>
    <h1>Welcome to My AWS DevOps Project</h1>
    <h2>EC2 and Nginx Deployment</h2>
    <p>My application is running on an Ubuntu EC2 instance.</p>
    <p>Monitoring: Amazon CloudWatch</p>
    <p>Notifications: Amazon SNS</p>
</body>
</html>
```

Verify:

```bash
curl http://localhost
```

Actual output:

```html
<!DOCTYPE html>
<html>
<head>
    <title>AWS DevOps Project</title>
</head>
<body>
    <h1>Welcome to My AWS DevOps Project</h1>
    <h2>EC2 and Nginx Deployment</h2>
    <p>My application is running on an Ubuntu EC2 instance.</p>
    <p>Monitoring: Amazon CloudWatch</p>
    <p>Notifications: Amazon SNS</p>
</body>
</html>
```

### External verification

Opened the EC2 public IPv4 address in a browser and confirmed that the website was accessible.

## Key Learnings

- Troubleshooting CPU, memory, and disk utilization.
- Investigating Linux processes using PID.
- Understanding system journal logs.
- Managing log files using Logrotate.
- Monitoring EC2 metrics with CloudWatch.
- Creating CPU alarms.
- Sending notifications using SNS.
- Deploying a static website using Nginx.
- Verifying HTTP response codes.

## Interview Preparation

**Q: How do you troubleshoot high CPU?**

I use `top` and `ps aux --sort=-%cpu | head` to identify high CPU-consuming processes. Then I investigate the process and identify the root cause before taking corrective action.

**Q: What is CloudWatch?**

CloudWatch is an AWS monitoring service used to monitor AWS resources and applications.

**Q: What is SNS?**

SNS is an AWS notification service used to send messages through supported endpoints such as email and SMS.

**Q: What is Logrotate?**

Logrotate manages log files by rotating, compressing, and retaining old logs.

**Q: What is Nginx?**

Nginx is a web server used to serve web applications and static content.

**Q: What does HTTP 200 OK mean?**

It indicates that the HTTP request was successful.

---

**Day 14 Status: Completed**
