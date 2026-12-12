# Day 10 – Python for DevOps

## Learning objectives
- Define and call functions.
- Distinguish parameters from arguments.
- Use a reusable function with different inputs.
- Process a list with a `for` loop.
- Classify CPU utilization using `if / elif / else`.

## Task 1 – Function without parameters
```python
def check_monitorserver():
    print("Checking CPU usage server monitor")
    print("Checking memory usage server monitor")
    print("Checking disk usage server monitor")

check_monitorserver()
```

## Task 2 – Function with a parameter
```python
def check_server(server_name):
    print(server_name, "status is running")

check_server("WebServer")
check_server("AppServer")
check_server("DBServer")
```
Expected output:
```text
WebServer status is running
AppServer status is running
DBServer status is running
```

A parameter is the variable in the function definition. An argument is the actual value passed when calling the function.

## Task 3 – Function + list + loop
```python
def check_server(server_name):
    print(server_name, "status is running")

servers = [
    "webserver",
    "applicationserver",
    "dbserver",
    "testserver",
    "backupserver"
]

for server in servers:
    check_server(server)
```

## Task 4 – CPU classification
```python
def check_cpu(cpu_usage):
    if cpu_usage < 70:
        print("CPU status: Normal")
    elif cpu_usage <= 85:
        print("CPU status: Warning")
    else:
        print("CPU status: Critical")

check_cpu(65)
check_cpu(80)
check_cpu(92)
```
Expected output:
```text
CPU status: Normal
CPU status: Warning
CPU status: Critical
```
Thresholds: below 70% Normal; 70–85% Warning; above 85% Critical. The `elif cpu_usage <= 85` branch follows the first condition, so it covers the intended middle range.

## Important limitation
These exercises print practice messages and classify sample CPU values. They do not collect live CPU, memory or disk metrics from a real server.

## Interview revision
- A function is a reusable block of code designed to perform a task.
- A parameter appears in the function definition; an argument is passed in the function call.
- A reusable function avoids writing separate repeated code for every server.
- A `for` loop takes each item from a list and passes it to the function.
- Functions, loops and conditions can organize repeated monitoring checks and classify results.
