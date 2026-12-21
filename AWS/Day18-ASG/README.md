# Day 18 – AWS Auto Scaling Group (ASG) Practical

## Overview

In this practical, I configured an AWS Auto Scaling Group using private EC2 instances across two Availability Zones. I accessed the instances through AWS Systems Manager Session Manager without public IP addresses or SSH access.

I also practised automatic instance replacement, manual scale-out, manual scale-in, and configured a Target Tracking Scaling Policy.

**AWS Region:** ap-south-1 (Mumbai)  
**Operating System:** Amazon Linux 2023  
**Instance Type:** t3.micro

---

## 1. Architecture

- Custom VPC with CIDR `10.0.0.0/16`
- Two private subnets across different Availability Zones
- Private EC2 instances without public IP addresses
- SSM interface VPC endpoints
- S3 Gateway Endpoint
- IAM instance role for Systems Manager
- Launch Template
- Auto Scaling Group
- Target Tracking Scaling Policy

## 2. VPC Configuration

| Resource | Name | Configuration |
|---|---|---|
| VPC | Day18-ASG-VPC | 10.0.0.0/16 |
| Private Subnet A | Day18-Private-Subnet-A | 10.0.1.0/24 |
| Private Subnet B | Day18-Private-Subnet-B | 10.0.2.0/24 |
| Route Table | Day18-Private-RT | Associated with both subnets |
| S3 Endpoint | S3 Gateway Endpoint | Private S3 connectivity |

### VPC IDs

- VPC: `vpc-088246a277b81203a`
- Subnet A: `subnet-08c32b16db15a9f3e`
- Subnet B: `subnet-04e7a415316a80575`
- S3 Gateway Endpoint: `vpce-04201467dbb354c55`

No NAT Gateway was created.

## 3. Security Group Configuration

### EC2 Security Group

Name: `Day18-EC2-SG`

ID: `sg-005e0a7f29fbcdd99`

- Inbound rules: None
- Outbound rules: All traffic (default)

### SSM Endpoint Security Group

Name: `Day18-SSM-SG`

ID: `sg-054cc5e0ceb1f9d4d`

Inbound rule:

| Type | Protocol | Port | Source |
|---|---|---|---|
| HTTPS | TCP | 443 | 10.0.0.0/16 |

## 4. Systems Manager VPC Endpoints

Configured the following interface endpoints:

| Endpoint | Service |
|---|---|
| SSM | com.amazonaws.ap-south-1.ssm |
| SSMMessages | com.amazonaws.ap-south-1.ssmmessages |
| EC2Messages | com.amazonaws.ap-south-1.ec2messages |

Private DNS was enabled.

The SSM endpoints allow private EC2 instances to communicate with Systems Manager without requiring a NAT Gateway for this traffic.

## 5. IAM Role Configuration

Role name:

`Day18-EC2-SSM-Role`

Attached AWS managed policy:

`AmazonSSMManagedInstanceCore`

Purpose:

This role allows EC2 instances to communicate with AWS Systems Manager.

No inbound SSH access was required because we used Session Manager.

## 6. Launch Template Configuration

Launch Template name:

`Day18-ASG-LT-New`

Launch Template ID:

`lt-03f855ac1957e6d21`

| Setting | Value |
|---|---|
| AMI | ami-0960c2f913909f16 |
| OS | Amazon Linux 2023 |
| Instance type | t3.micro |
| Key pair | None |
| Security group | Day18-EC2-SG |
| IAM role | Day18-EC2-SSM-Role |
| Public IP | Disabled |

The Launch Template provides a consistent configuration whenever the Auto Scaling Group launches a new EC2 instance.

## 7. Auto Scaling Group Configuration

ASG name:

`Day18-ASG`

| Setting | Value |
|---|---|
| Launch Template | Day18-ASG-LT-New |
| Desired capacity | Initially 2 |
| Minimum capacity | 1 |
| Maximum capacity | 3 |
| Subnets | Two private subnets |
| Health check type | EC2 |
| Health check grace period | 120 seconds |

The Auto Scaling Group was configured to launch EC2 instances in both private subnets.

## 8. Instance Refresh

We updated the Auto Scaling Group to use the new Amazon Linux 2023 Launch Template.

Instance Refresh configuration:

- Strategy: Rolling
- Minimum healthy percentage: 50%
- Maximum healthy percentage: 100%
- Instance warmup: 120 seconds
- Skip matching: Enabled
- Automatic rollback: Disabled

The refreshed instances were:

- `i-04afefe35f814cff6`
- `i-0515df7e80f01fff3`

Both instances were observed running with SSM status Online.

## 9. Connect to Private EC2 Using Session Manager

Steps:

1. Open EC2 Console.
2. Select Instances.
3. Select the private EC2 instance.
4. Click Connect.
5. Select Session Manager.
6. Click Connect.

Successfully connected without a public IP address or SSH key.

### Actual command outputs

#### Check logged-in user

```bash
whoami
```

Output:

```text
ssm-user
```

#### Check hostname

```bash
hostname
```

Output:

```text
ip-10-0-1-77.ap-south-1.compute.internal
```

#### Check uptime

```bash
uptime
```

Actual output:

```text
17:52:04 up 6 min, 0 users, load average: 0.00, 0.00, 0.00
```

#### Check operating system

```bash
cat /etc/os-release
```

Actual output:

```text
NAME="Amazon Linux"
VERSION="2023"
ID="amzn"
ID_LIKE="fedora"
VERSION_ID="2023"
PLATFORM_ID="platform:al2023"
PRETTY_NAME="Amazon Linux 2023.12.20261219"
SUPPORT_END="2029-06-30"
```

#### Check IP address

```bash
ip addr
```

Relevant actual output:

```text
inet 10.0.1.77/24
```

#### Check disk utilization

```bash
df -h
```

Actual output:

```text
Filesystem        Size  Used Avail Use% Mounted on
/dev/nvme0n1p1    8.0G  1.4G  6.6G  17% /
```

#### Check memory

```bash
free -h
```

Actual output:

```text
               total        used        free      shared  buff/cache   available
Mem:           913Mi       149Mi       626Mi       0.0Ki       137Mi       633Mi
Swap:             0B          0B          0B
```

#### Check SSM Agent

```bash
systemctl status amazon-ssm-agent
```

Actual output:

```text
Active: active (running)
Main PID: 1910 (amazon-ssm-agen)
Tasks: 34
Memory: 75.5M
```

## 10. Instance Metadata – IMDSv2

We tested the EC2 instance metadata service.

Request an IMDSv2 token:

```bash
TOKEN=$(curl -s -X PUT \
"http://169.254.169.254/latest/api/token" \
-H "X-aws-ec2-metadata-token-ttl-seconds: 21600")
```

Retrieve the instance ID:

```bash
curl -s \
-H "X-aws-ec2-metadata-token: $TOKEN" \
http://169.254.169.254/latest/meta-data/instance-id
```

The IMDSv2 token request succeeded.

**Security note:** Never publish the metadata token. It is temporary sensitive data.

## 11. Practical 1 – Automatic Instance Replacement

Initial configuration:

Desired capacity = 2

Practical steps:

1. Open EC2 Instances.
2. Select one instance managed by Day18-ASG.
3. Select Instance state.
4. Click Terminate instance.
5. Confirm termination.

Expected behaviour:

- ASG detects that an instance is missing.
- ASG launches a replacement instance.
- Desired capacity remains 2.

**Our result:** The replacement EC2 instance was automatically launched and became healthy.

## 12. Practical 2 – Manual Scale-Out

Scale-out means increasing the number of EC2 instances.

Initial configuration:

Desired capacity = 2

Steps:

1. Open EC2.
2. Select Auto Scaling Groups.
3. Select Day18-ASG.
4. Open Details.
5. Click Edit.
6. Change desired capacity from 2 to 3.
7. Keep minimum capacity at 1.
8. Keep maximum capacity at 3.
9. Click Update.

**Our result:** The ASG automatically launched an additional EC2 instance.

Final instance count = 3.

## 13. Practical 3 – Manual Scale-In

Scale-in means reducing the number of EC2 instances.

Steps:

1. Open Day18-ASG.
2. Go to Details.
3. Click Edit.
4. Change desired capacity from 3 to 2.
5. Keep minimum capacity at 1.
6. Keep maximum capacity at 3.
7. Click Update.

**Our result:** The ASG automatically terminated one EC2 instance.

Final instance count = 2.

## 14. Target Tracking Scaling Policy

We created a dynamic scaling policy.

Configuration:

| Setting | Value |
|---|---|
| Policy type | Target tracking scaling |
| Status | Enabled |
| Scaling metric | Average CPU utilization |
| Target value | 50% |
| Instance warmup | 120 seconds |
| Scale-in | Enabled |

Purpose:

The policy attempts to maintain average CPU utilization around 50% by adding or removing EC2 instances as required.

### How it works

- When CPU utilization remains above the target, the ASG can scale out.
- When CPU utilization remains below the target, the ASG can scale in.
- Minimum and maximum capacity limits still apply.

**Practical status:** Policy creation was successful. CPU-load-based automatic scaling has not yet been verified.

## 15. Git Installation Troubleshooting

We attempted to install Git on the private EC2 instance.

Command:

```bash
git --version
```

Initial result:

```text
git: command not found
```

Installation command:

```bash
sudo dnf install git -y
```

The command appeared to remain running.

We checked repository configuration:

```bash
sudo dnf repolist
```

Actual output:

```text
repo id                 repo name
amazonlinux             Amazon Linux 2023 repository
kernel-livepatch        Amazon Linux 2023 Kernel Livepatch repository
```

Git installation and GitHub cloning were not completed.

**Learning:** An S3 Gateway Endpoint does not provide general internet access or direct GitHub access. A suitable egress path is needed for GitHub HTTPS access from a private subnet.

## 16. Important Interview Questions and Answers

### Q1. What is an Auto Scaling Group?

An Auto Scaling Group manages a group of EC2 instances and maintains the required capacity based on minimum, maximum and desired capacity settings.

### Q2. What is desired capacity?

Desired capacity is the number of EC2 instances that the ASG attempts to maintain.

### Q3. What is minimum capacity?

Minimum capacity is the lowest number of instances that the ASG is allowed to maintain.

### Q4. What is maximum capacity?

Maximum capacity is the highest number of instances that the ASG can launch.

### Q5. What happens when an EC2 instance is terminated manually?

The ASG detects that the number of instances is below desired capacity and attempts to launch a replacement instance.

### Q6. What is scale-out?

Scale-out means increasing the number of EC2 instances to handle increased traffic or workload. It is also called horizontal scaling.

### Q7. What is scale-in?

Scale-in means reducing the number of EC2 instances when workload decreases.

### Q8. What is the difference between horizontal and vertical scaling?

Horizontal scaling adds or removes instances. Vertical scaling increases or decreases the size of an individual instance.

### Q9. What is a Launch Template?

A Launch Template stores EC2 launch configuration such as AMI, instance type, security group, IAM role and storage.

### Q10. What is a Target Tracking Scaling Policy?

It automatically adjusts ASG capacity to keep a selected metric near a configured target, such as average CPU utilization at 50%.

### Q11. Why did we use private subnets?

Private subnets prevent direct public access to the EC2 instances. We used Systems Manager Session Manager for administration.

### Q12. Why did we attach an IAM role to EC2?

The IAM role provides permissions for the EC2 instance to communicate with AWS Systems Manager without storing long-term access keys.

### Q13. Why did we configure SSM VPC endpoints?

They allow private EC2 instances to communicate with Systems Manager without requiring a NAT Gateway for SSM traffic.

### Q14. Does an S3 Gateway Endpoint provide access to GitHub?

No. It provides private connectivity to supported S3 resources, not general internet connectivity.

### Q15. What is instance warmup?

It is the time allowed for a newly launched instance to initialize before it is included in the scaling policy's aggregated metrics.

## 17. Cleanup Instructions

Before deleting resources, confirm that no required data remains on the EC2 instances.

Recommended order:

1. Delete `Day18-ASG`.
2. Wait for its managed EC2 instances to terminate.
3. Delete `Day18-ASG-LT-New`.
4. Delete the older Launch Template only if it is no longer needed.
5. Check dependencies before deleting VPC endpoints, subnets, security groups, route tables and the VPC.
6. Remove the IAM role only after confirming no other resource uses it.

Deleting the ASG terminates the instances managed by it.

## 18. Day 18 Summary

In this practical, I configured an Auto Scaling Group using private EC2 instances across two Availability Zones.

I configured an IAM role, Launch Template, SSM VPC endpoints and private subnet networking.

I successfully tested automatic instance replacement, manual scale-out and manual scale-in.

I also created a Target Tracking Scaling Policy with a 50% average CPU utilization target.

The CPU-load-based automatic scaling test and GitHub cloning remain pending.

---

**Day 18 – AWS Auto Scaling Group Practical Completed (core configuration and manual scaling tests).**
