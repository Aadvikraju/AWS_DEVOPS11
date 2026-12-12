# Day 5 – Storage, Nginx and VPC Basics

## Topics recorded
- Disk and filesystem inspection: `df`, `du`, `lsblk`, and `mount`.
- Nginx and document-root basics.
- VPC public-subnet routing concepts.

## Command reference
```bash
df -h
du -sh /var/log
lsblk
free -h
find /var/log -type f -size +100M -exec ls -lh {} \; 2>/dev/null
```

## Networking concept
A subnet is public when its route table has a route to an Internet Gateway (and the instance/network configuration permits connectivity). A Security Group alone does not make a subnet public.

## Evidence note
The progress summary confirms Nginx/document-root and VPC basics, plus storage troubleshooting topics. No exact Day 5 command output was retained. Add actual output after rerunning.

## Interview practice
**Q: What is the difference between `df` and `du`?**
A: `df` reports filesystem space usage; `du` estimates space used by files and directories.
