# Day 3 – Linux Networking Fundamentals

## Topics recorded
- IP addresses, public/private IPs, ports, DNS and gateways.
- VPC, subnet, Internet Gateway, NAT, Elastic IP, Security Groups and NACL concepts.

## Commands practised
```bash
ip addr
hostname -I
ip route
ping -c 4 8.8.8.8
ss -tuln
```

## Command purpose
- `ip addr`: shows network interfaces and assigned addresses.
- `hostname -I`: prints host IP addresses.
- `ip route`: displays routing table entries.
- `ping`: tests IP reachability using ICMP.
- `ss -tuln`: lists listening TCP/UDP sockets numerically.

## Evidence note
These commands and networking concepts are present in the Day 1–7 progress summary. Exact Day 3 outputs were not preserved; add actual output after rerunning.

## Interview practice
**Q: What does a route table do?**
A: It determines where network traffic is forwarded based on destination routes.
