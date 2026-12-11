# Day 13 – AWS EC2 and Linux Troubleshooting

## 1. Introduction to Amazon EC2

Amazon EC2 stands for Elastic Compute Cloud. It is an AWS service that allows us to launch and manage virtual servers in the cloud.

**Use cases:**
- Hosting applications
- Running Linux servers
- Application deployment
- Server administration and troubleshooting

## 2. AMI vs EC2 Instance

**AMI (Amazon Machine Image):**
- Reusable template used to launch EC2 instances.
- Contains an operating system and required configurations.
- We can create custom AMIs.

**EC2 Instance:**
- A virtual server running in AWS.
- We select an AMI to launch an EC2 instance.

## 3. Security Groups

A Security Group acts as a virtual firewall for EC2 instances.

Common ports:

| Service | Port |
|---|---:|
| SSH | 22 |
| HTTP | 80 |
| HTTPS | 443 |
| MySQL | 3306 |

**Important:** Security Groups are stateful.

## 4. Bastion Host

A Bastion Host allows administrators to connect securely to EC2 instances in private subnets.

Connection flow:

Laptop → Bastion Host → Private EC2

- Bastion Host is deployed in a public subnet.
- Private EC2 does not require a public IP.
- Allow SSH from the Bastion Host Security Group to the private EC2 Security Group.

## 5. NAT Gateway and Route Tables

NAT Gateway allows instances in private subnets to initiate internet connections.

**Public Route Table:**
- Default route: 0.0.0.0/0 → Internet Gateway.

**Private Route Table:**
- Default route: 0.0.0.0/0 → NAT Gateway.

## 6. CloudWatch Monitoring

Amazon CloudWatch monitors AWS resources and applications.

Important monitoring metrics:
- CPU Utilization
- Network In/Out
- Disk utilization (requires an appropriate agent or custom metric)
- Memory utilization (requires CloudWatch Agent or custom metric)

## 7. CPU Troubleshooting

Check CPU utilization:

```bash
top
```

Identify top CPU-consuming processes:

```bash
ps aux --sort=-%cpu | head -10
```

## 8. Memory Troubleshooting

Check memory utilization:

```bash
free -h
```

Identify top memory-consuming processes:

```bash
ps aux --sort=-%mem | head -10
```

## 9. Disk Troubleshooting

Check disk utilization:

```bash
df -h
```

Check directory sizes:

```bash
sudo du -sh /var/*
```

Find large files:

```bash
sudo find /var/log -type f -size +100M -exec ls -lh {} \;
```

Check inode utilization:

```bash
df -i
```

## 10. Application Troubleshooting

Check Nginx service:

```bash
sudo systemctl status nginx
```

Check application logs:

```bash
sudo journalctl -u nginx -n 50
```

Monitor error logs:

```bash
sudo tail -f /var/log/nginx/error.log
```

## 11. Deleted Files Still Consuming Disk Space

Sometimes Linux processes continue holding deleted files open.

Identify these files:

```bash
sudo lsof +L1
```

After identifying the process, safely reload or restart the affected service according to the production change procedure.

## 12. Troubleshooting Process

1. Identify the alert.
2. Check CloudWatch metrics.
3. Connect to EC2 using SSH.
4. Investigate CPU, memory and disk.
5. Identify the root cause.
6. Apply an approved corrective action.
7. Verify application health.
8. Monitor the server again.

## 13. Interview Questions

**Q1. What is Amazon EC2?**

Amazon EC2 is an AWS service that provides scalable virtual servers in the cloud.

**Q2. What is an AMI?**

An AMI is a reusable template used to launch EC2 instances.

**Q3. What is a Security Group?**

A Security Group is a virtual firewall that controls inbound and outbound traffic.

**Q4. What is a Bastion Host?**

A Bastion Host provides secure SSH access to instances in private subnets.

**Q5. What is a NAT Gateway?**

A NAT Gateway allows private subnet resources to access the internet without accepting unsolicited inbound internet connections.

**Q6. How do you troubleshoot high CPU utilization?**

I check CloudWatch metrics, connect through SSH, use top and ps commands, investigate abnormal processes and take corrective action.

**Q7. How do you troubleshoot high disk utilization?**

I use df -h, du -sh and find commands to identify large directories and files.

---

## Key Learning

Today I learned AWS EC2 concepts, AMI, Security Groups, Bastion Host, NAT Gateway, CloudWatch monitoring and Linux troubleshooting commands.

**Day 13 – AWS DevOps Learning Journey**
