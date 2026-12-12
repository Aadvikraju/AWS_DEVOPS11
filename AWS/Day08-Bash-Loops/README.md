# Day 8 – Bash Loops, Service Monitoring and Python Basics

## Completed tasks recorded
1. Bash `for` loop printed even numbers from 1 to 20 using modulo and an `if` condition.
2. Bash `while` loop counted down from 10 to 1.
3. Checked Nginx, SSH and Docker with `systemctl is-active --quiet`.
4. Added total/running/stopped counters. Recorded result: 3 total, 2 running, 1 stopped.
5. Python program printed even numbers from 1 to 20.
6. Practised interview explanations for loops and service monitoring.

## Task 1 – Bash even numbers
```bash
#!/bin/bash
for (( i=1; i<=20; i++ ))
do
    if [ $((i % 2)) -eq 0 ]
    then
        echo "$i"
    fi
done
```

## Task 2 – Countdown
```bash
#!/bin/bash
i=10
while [ "$i" -ge 1 ]
do
    echo "Iteration: $i"
    ((i--))
done
```

## Task 3/4 – Service monitor with counters
```bash
#!/bin/bash
services="nginx ssh docker"
total=0
running=0
stopped=0
for service in $services
do
    total=$((total + 1))
    if systemctl is-active --quiet "$service"
    then
        echo "$service is running"
        running=$((running + 1))
    else
        echo "$service is stopped"
        stopped=$((stopped + 1))
    fi
done
echo "----------------------"
echo "Total services: $total"
echo "Running services: $running"
echo "Stopped services: $stopped"
```

## Recorded observation
The training progress record says Nginx and SSH were running and Docker was stopped. Summary: 3 services checked, 2 running, 1 stopped. Service state can differ on another run or machine.

## Task 5 – Python even numbers
```python
for i in range(1, 21):
    if i % 2 == 0:
        print(i)
```

## Interview practice
- A loop repeats a block of commands and reduces duplicate code.
- A `for` loop commonly iterates over a list or range.
- A `while` loop repeats while its condition remains true.
- A number is even when `number % 2 == 0`.
- Bash is useful for Linux command and system-administration automation; Python supports broader logic, data processing and API integration, including AWS automation with Boto3.
