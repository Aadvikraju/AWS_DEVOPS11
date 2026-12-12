# Day 9 – Bash and Python Conditions

## Learning objectives
- Use `if`, `elif`, and `else` in Bash and Python.
- Check CPU, disk and service status.
- Practise even/odd logic and EC2 state checks.

## Bash CPU condition
```bash
#!/bin/bash
CPU=85
if [ "$CPU" -ge 80 ]; then
    echo "WARNING: High CPU usage"
else
    echo "CPU usage is normal"
fi
```
Expected output: `WARNING: High CPU usage`

## Bash disk condition
```bash
#!/bin/bash
DISK=90
if [ "$DISK" -ge 90 ]; then
    echo "CRITICAL: Disk usage is high"
elif [ "$DISK" -ge 75 ]; then
    echo "WARNING: Disk usage is high"
else
    echo "Disk usage is normal"
fi
```
Recorded test values: 92 → CRITICAL; 80 → WARNING; 50 → NORMAL.

## Nginx service check
```bash
#!/bin/bash
SERVICE="nginx"
if systemctl is-active --quiet "$SERVICE"; then
    echo "Nginx is running"
else
    echo "Nginx is stopped"
fi
```

## Python even/odd
```python
number = 10
if number % 2 == 0:
    print("The number is even")
else:
    print("The number is odd")
```

## Python CPU and disk checks
```python
cpu_usage = 85
if cpu_usage >= 90:
    print("CRITICAL: CPU usage is very high")
elif cpu_usage >= 75:
    print("WARNING: CPU usage is high")
else:
    print("CPU usage is normal")

disk_usage = 92
if disk_usage >= 90:
    print("CRITICAL: Disk usage is very high")
elif disk_usage >= 75:
    print("WARNING: Disk usage is high")
else:
    print("Disk usage is normal")
```
Expected CPU output for 85: WARNING. Expected disk output for 92: CRITICAL.

## AWS CLI – EC2 instance state
```bash
INSTANCE_ID="your-instance-id"
STATE=$(aws ec2 describe-instances \
    --instance-ids "$INSTANCE_ID" \
    --query "Reservations[0].Instances[0].State.Name" \
    --output text)
if [ "$STATE" = "running" ]; then
    echo "EC2 instance is running"
else
    echo "EC2 instance is not running"
fi
```
Replace the placeholder with your instance ID. Requires AWS CLI configuration and permission to describe the instance. This checks state only; it does not start or stop the instance.

## Python EC2-state variable exercise
```python
instance_state = "running"
if instance_state == "running":
    print("Instance is running")
elif instance_state == "stopped":
    print("Instance is stopped")
else:
    print("Check instance state")
```
This is variable-based practice, not a live AWS API call.

## Comparison operators
| Bash operator | Meaning |
|---|---|
| `-eq` | equal |
| `-ne` | not equal |
| `-gt` | greater than |
| `-ge` | greater than or equal |
| `-lt` | less than |
| `-le` | less than or equal |

## Interview questions
1. `if/else` selects a code path based on whether a condition is true.
2. Bash numeric tests use operators such as `-eq`; Python commonly uses `==` for equality.
3. `elif` checks another condition after the preceding condition is false.
4. `aws ec2 describe-instances` with a query can retrieve an EC2 instance state.
5. Conditions allow automation to respond differently to normal, warning and critical states.
6. If the `if` and all `elif` conditions are false, the `else` block runs if present.

## English speaking practice
“In today's task, I learned Bash and Python conditions. Conditions help us make decisions in automation. For example, we can check CPU usage, disk usage, and service status. We can also use conditions to check whether an EC2 instance is running. This helps us reduce manual work and improve monitoring.”
