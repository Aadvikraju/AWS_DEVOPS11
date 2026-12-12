# Day 4 – Linux Processes and Services

## Topics recorded
- Process inspection and resource monitoring.
- Service management and log inspection using `systemctl` and `journalctl`.

## Command reference
```bash
ps aux
top
systemctl status nginx
systemctl is-active nginx
journalctl -u nginx --no-pager -n 50
```

## Explanation
- `ps aux` displays running processes.
- `top` provides a live process/resource view.
- `systemctl status` shows service state and recent status details.
- `systemctl is-active` checks whether a service is active.
- `journalctl -u` displays journal entries for a unit.

## Evidence note
The progress summary confirms practice with `ps`, `top`, `systemctl`, and `journalctl`. Exact Day 4 output was not retained. Verify service names on your own Ubuntu instance before running.

## Interview practice
**Q: How do you check whether a Linux service is running?**
A: I use `systemctl is-active service-name` or `systemctl status service-name`.
