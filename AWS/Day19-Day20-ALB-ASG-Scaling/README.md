# Day 19 & Day 20 – AWS ALB, Auto Scaling and Scaling Policies

## 1. Objective

Build an AWS application architecture using:

- Application Load Balancer (ALB)
- Target Group
- Private EC2 instances
- Auto Scaling Group (ASG)
- Launch Template
- NAT Gateway
- Target Tracking Scaling Policy

Learn horizontal scaling and vertical scaling.

## 2. Architecture

Internet Users  
↓  
Internet-facing Application Load Balancer  
↓  
Target Group  
↓  
Private EC2 Instance 1 and EC2 Instance 2

The private EC2 instances use a NAT Gateway for outbound internet access.

The Auto Scaling Group maintains the EC2 instances.

## 3. Network Configuration

| Resource | Configuration |
|---|---|
| Region | ap-south-1 |
| VPC CIDR | 10.0.0.0/16 |
| Public subnet 1 | 10.0.3.0/24 |
| Public subnet 2 | 10.0.4.0/24 |
| Private subnet 1 | 10.0.1.0/24 |
| Private subnet 2 | 10.0.2.0/24 |
| Internet Gateway | Day19-IGW |
| NAT Gateway | Day19-NAT-GW |
| Public Route Table | Day19-Public-RT |
| Private Route Table | Day18-Private-RT |

### Public Route Table

- Destination: 10.0.0.0/16
- Target: local
- Destination: 0.0.0.0/0
- Target: Internet Gateway

### Private Route Table

- Destination: 10.0.0.0/16
- Target: local
- Destination: 0.0.0.0/0
- Target: NAT Gateway

## 4. Security Groups

### Day19-ALB-SG

Inbound:
- HTTP – TCP 80 – 0.0.0.0/0

### Day19-EC2-SG

Inbound:
- HTTP – TCP 80 – Source: ALB Security Group

The EC2 instances accept application traffic from the ALB.

## 5. Launch Template

Launch Template: Day19-LT

- AMI: Amazon Linux 2023
- Instance type: t3.micro
- Key pair: Day16.key
- Public IP: Disabled
- User Data: Apache installation

### User Data Script

```bash
#!/bin/bash

dnf update -y
dnf install -y httpd

systemctl enable httpd
systemctl start httpd

echo "<h1>Day 19 - AWS DevOps Project</h1>" > /var/www/html/index.html
```

Purpose:

1. Update packages.
2. Install Apache.
3. Enable Apache at startup.
4. Start Apache.
5. Create a sample web page.

## 6. Verify Apache

Command:

```bash
sudo systemctl status httpd
```

Expected output:

```text
Active: active (running)
```

We checked Apache on both EC2 instances and confirmed that the service was running.

## 7. Target Group

Name: Day19-TG-11

Configuration:

- Target type: Instance
- Protocol: HTTP
- Port: 80
- Health check: HTTP
- Health check path: /

Purpose:

The Target Group registers EC2 instances and performs health checks.

Both EC2 instances were confirmed Healthy during the practical.

## 8. Application Load Balancer

Name: Day19-ALB

Configuration:

- Scheme: Internet-facing
- Listener: HTTP
- Port: 80
- Forward action: Day19-TG-11

ALB DNS:

```text
day19-alb-64764979.ap-south-1.elb.amazonaws.com
```

The ALB DNS name was used to access the application.

### Important concepts

- ALB works at Layer 7 of the OSI model.
- Supports HTTP and HTTPS.
- Supports host-based routing.
- Supports path-based routing.
- Uses listeners and Target Groups.
- Forwards traffic to healthy registered targets.

## 9. Auto Scaling Group

Name: Day19-ASG

Initial capacity configuration:

| Setting | Value |
|---|---:|
| Minimum | 1 |
| Desired | 2 |
| Maximum | 4 |

The ASG used the Day19-LT Launch Template and private subnets.

### Instance Refresh

We updated the Launch Template to version 2 and used Instance Refresh to replace instances.

The refresh completed successfully.

New instances were launched using the updated configuration, and Apache was verified.

## 10. Day 20 – Horizontal Scaling

Horizontal scaling means adding or removing EC2 instances based on workload or capacity requirements.

### Target Tracking Policy

| Setting | Value |
|---|---|
| Policy type | Target Tracking |
| Metric | Average CPU utilization |
| Target | 50% |
| Instance warmup | 300 seconds |
| Scale in | Enabled |
| Policy status | Enabled |

### Scale In Practical

Activity History showed:

```text
TargetTracking-Day19-ASG-AlarmLow
```

The low alarm triggered the scaling policy and changed desired capacity from 2 to 1.

AWS terminated one instance because the minimum capacity was 1.

### Scale Out Practical

We changed the minimum capacity from 1 to 2.

Final intended capacity:

| Setting | Value |
|---|---:|
| Minimum | 2 |
| Desired | 2 |
| Maximum | 4 |

The ASG launched another EC2 instance to maintain the required capacity.

This was a scale-out caused by changing the capacity settings.

Important: It was not a CPU-triggered scale-out test.

## 11. Horizontal vs Vertical Scaling

### Horizontal Scaling

Add or remove EC2 instances.

- Scale out: Add instances.
- Scale in: Remove instances.

Example:

2 EC2 instances → 3 EC2 instances.

### Vertical Scaling

Increase or decrease the resources of an existing EC2 instance.

- Scale up: Increase CPU and RAM by using a larger instance type.
- Scale down: Decrease CPU and RAM by using a smaller instance type.

Example:

t3.micro → t3.medium.

Vertical scaling was discussed conceptually but a separate instance-type change was not performed.

## 12. Important Troubleshooting

### Problem 1: ALB returned 502

Cause:
Apache was not installed or running on the private EC2 instances.

Resolution:
- Configure outbound access using NAT Gateway.
- Install Apache.
- Start Apache.
- Verify Target Group health.

### Problem 2: New EC2 instances launched during Instance Refresh

Cause:
The ASG was replacing instances according to the Instance Refresh configuration.

Resolution:
Wait for refresh completion and avoid manual termination.

### Problem 3: ASG terminated an instance

Cause:
Target Tracking low alarm triggered scale-in.

Resolution:
Changed minimum capacity to 2 to maintain at least two instances.

### Troubleshooting commands

```bash
sudo systemctl status httpd
```

```bash
curl -I http://localhost
```

```bash
sudo ss -lntp | grep ':80'
```

## 13. Interview Questions

**Q1. What is an Application Load Balancer?**

An Application Load Balancer works at Layer 7 of the OSI model. It supports HTTP and HTTPS and distributes incoming traffic to healthy targets.

**Q2. What is a Target Group?**

A Target Group registers targets such as EC2 instances. The ALB forwards incoming traffic to registered targets through the Target Group.

**Q3. What is horizontal scaling?**

Horizontal scaling means adding or removing EC2 instances based on workload.

**Q4. What is vertical scaling?**

Vertical scaling means increasing or decreasing the resources of an existing server, such as CPU and memory.

**Q5. What is scale out?**

Scale out means adding more EC2 instances.

**Q6. What is scale in?**

Scale in means removing EC2 instances.

**Q7. What is the difference between minimum, desired and maximum capacity?**

Minimum is the lowest capacity allowed. Desired is the capacity the ASG tries to maintain. Maximum is the highest capacity allowed.

**Q8. What is Target Tracking Scaling?**

Target Tracking Scaling automatically adjusts ASG capacity to keep a selected metric near a target value.

**Q9. Why do we use a NAT Gateway?**

A NAT Gateway allows private EC2 instances to access the internet for outbound connections without making them directly internet-accessible.

**Q10. What is Instance Refresh?**

Instance Refresh gradually replaces instances in an Auto Scaling Group, commonly after updating the Launch Template.

## 14. Cleanup

The Day 19/20 learning resources were deleted after the practical.

Verify that the following resources are removed:

- Auto Scaling Group
- EC2 instances
- Application Load Balancer
- Target Group
- NAT Gateway
- Elastic IP
- Unused EBS volumes
- Unused snapshots

Review AWS Billing and Cost Explorer for any charges already incurred.

## 15. Day 19 and Day 20 Learning Summary

Completed:

- VPC and subnet configuration.
- Internet Gateway and NAT Gateway.
- Public and private route tables.
- Security Groups.
- Launch Template.
- Apache installation using User Data.
- Target Group and health checks.
- Application Load Balancer.
- Auto Scaling Group.
- Instance Refresh.
- Target Tracking Policy.
- Scale-in behaviour.
- Scale-out through capacity changes.
- AWS resource cleanup.

**Status: Day 19 and Day 20 practical learning completed.**
