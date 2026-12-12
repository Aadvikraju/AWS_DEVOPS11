# Day 2 – Linux Users, Groups and Permissions

## Topics recorded
- Creating users and groups; group membership.
- `chmod`, ownership, and Access Control Lists (ACLs).
- Shared directory permissions.

## Command reference
```bash
sudo groupadd developers
sudo useradd -m raju
sudo usermod -aG developers raju
id raju
ls -ld /project
chmod 770 /project
getfacl /project
```

## Permission reference
| Number | Permission |
|---:|---|
| 0 | none |
| 1 | execute |
| 2 | write |
| 3 | write + execute |
| 4 | read |
| 5 | read + execute |
| 6 | read + write |
| 7 | read + write + execute |

`770` gives owner and group read/write/execute, and gives others no permissions. `usermod -aG` appends a supplementary group without replacing existing supplementary groups.

## Evidence note
Earlier practice included a `developers` group, `/project` directory permissions, and ACL practice. Exact terminal output was not retained in the summary. Add a fresh output after rerunning.

## Interview practice
**Q: Why use a group?**
A: A group lets an administrator assign shared access to multiple users more efficiently.
