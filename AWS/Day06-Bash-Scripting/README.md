# Day 6 – Bash Scripting Foundations

## Topics recorded
- Shebang, variables, `echo`, `read`, quoting, command substitution and exit status.
- Practice scripts included `system-info.sh`, `user-input.sh`, `system-health.sh`, and `final-system-report.sh`.

## Example
```bash
#!/bin/bash
host=$(hostname)
echo "System information for: $host"
echo "Current user: $(whoami)"
echo "Current directory: $(pwd)"
exit 0
```

## Key points
- The shebang selects the interpreter.
- Variables store values; use `"$variable"` when expanding values safely.
- `$(command)` captures command output.
- `$?` contains the exit status of the most recently executed command.
- `exit 0` conventionally indicates success; a nonzero status indicates failure.

## Evidence note
The progress summary lists these scripts and concepts, but not their exact terminal output. Rerun and paste the real output here.

## Interview practice
**Q: What does exit status 0 mean?**
A: It conventionally indicates that the command or script completed successfully.
