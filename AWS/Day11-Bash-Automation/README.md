# Day 11 – Bash Automation

## Learning goal
Practise Bash functions, parameters, directory/file automation, log searching, service-state checks and exit-code handling.

## Task 1 – Bash functions
```bash
#!/bin/bash
check_cpu() { echo "Checking CPU utilization"; }
check_memory() { echo "Checking memory utilization"; }
check_disk() { echo "Checking disk utilization"; }
check_cpu
check_memory
check_disk
```
Expected output:
```text
Checking CPU utilization
Checking memory utilization
Checking disk utilization
```

## Task 2 – Function parameters
```bash
#!/bin/bash
check_service() {
    service_name=$1
    echo "$service_name service is running"
}
check_service "Nginx"
check_service "Docker"
check_service "SSH"
```
Expected output:
```text
Nginx service is running
Docker service is running
SSH service is running
```
`$1` is the first argument passed to the function. Quote variable expansions such as `"$service_name"`.

## Task 3 – Directory and file automation
```bash
#!/bin/bash
mkdir -p devops_project/{logs,scripts,backup}
touch devops_project/logs/application.log
touch devops_project/logs/error.log
echo "Directory structure created successfully"
ls -R devops_project
```
Expected structure:
```text
devops_project/
├── backup/
├── logs/
│   ├── application.log
│   └── error.log
└── scripts/
```
`mkdir -p` creates missing parent directories; brace expansion creates the named directories. `touch` creates an empty file if absent or updates its timestamp. `ls -R` is recursive listing; `ls -r` means reverse sorting.

## Task 4 – Search logs with grep
Example log content:
```text
INFO Application started
INFO Database connected
ERROR Database connection failed
INFO User logged in
ERROR Application timeout
WARNING High memory usage
```
Script:
```bash
#!/bin/bash
log_file="logs/application.log"
echo "Checking application logs..."
echo "Error messages:"
grep -i "ERROR" "$log_file"
error_count=$(grep -ic "ERROR" "$log_file")
echo "Total errors found: $error_count"
```
Expected result for the sample log: the two ERROR lines are displayed and the count is 2. `grep -c` counts matching lines, not every occurrence of a word in a line. `wc -l` counts all lines.

## Task 5 – Check actual service state
```bash
#!/bin/bash
check_service() {
    service_name=$1
    if systemctl is-active --quiet "$service_name"; then
        echo "$service_name is running"
    else
        echo "$service_name is stopped"
    fi
}
check_service nginx
check_service docker
check_service ssh
```
Run with:
```bash
chmod +x service_monitor.sh
./service_monitor.sh
```
This task checks the real state on the machine where it runs. Do not assume a service is running; verify the output.

## Exit-code revision
`$?` displays the previous command's exit status. `0` conventionally means success; nonzero means an error or another unsuccessful status. Check `$?` immediately after the command being tested.

## Interview questions
1. A Bash function groups reusable commands under a name.
2. `$1` represents the first positional argument.
3. `mkdir -p` creates parent directories as needed.
4. `grep -i` searches without case sensitivity; `grep -c` counts matching lines.
5. `systemctl is-active --quiet` checks a systemd service and communicates the result through its exit status.
6. `$?` contains the previous command's exit status.

## Practice checklist
- [ ] Define and call functions.
- [ ] Pass service names as function arguments.
- [ ] Create nested directories and files.
- [ ] Search a sample log and count errors.
- [ ] Check Nginx, Docker and SSH status on the current server.
- [ ] Practise explaining exit codes.
