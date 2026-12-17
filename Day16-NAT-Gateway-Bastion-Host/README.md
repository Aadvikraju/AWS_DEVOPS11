## Learning objectives
- Build a VPC with public and private subnets.
- Configure an Internet Gateway and route tables.
- Provide outbound IPv4 internet access to a private EC2 instance using a NAT Gateway.
- Connect to a private EC2 instance through a Bastion Host using SSH agent forwarding.
- Troubleshoot connectivity and understand blackhole routes.
- Explain the architecture in an interview.

## 1. Lab architecture and resources

| Resource | Name / CIDR | Purpose |
|---|---|---|
| VPC | `DevOps-VPC` – `10.0.0.0/16` | Isolated network |
| Public subnet | `10.0.1.0/24` | Bastion/public EC2 and NAT Gateway |
| Private subnet | `10.0.2.0/24` | Private EC2 |
| Internet Gateway | Attached to `DevOps-VPC` | Internet route for public subnet and NAT Gateway |
| Public route table | `0.0.0.0/0` → IGW | Public subnet internet route |
| Private route table | `0.0.0.0/0` → NAT Gateway | Private subnet outbound internet route |
| Public EC2 | `Public-EC2-Day16` | Bastion host |
| Private EC2 | `Private-EC2-Day16` | Private server |

The actual public/private IP addresses and resource IDs depend on the AWS account and are intentionally not hard-coded here.

## 2. Route table configuration

### Public route table
| Destination | Target |
|---|---|
| `10.0.0.0/16` | `local` |
| `0.0.0.0/0` | Internet Gateway |

Associate this route table with the public subnet.

### Private route table
| Destination | Target |
|---|---|
| `10.0.0.0/16` | `local` |
| `0.0.0.0/0` | NAT Gateway |

Associate this route table with the private subnet.

**Important:** `10.0.0.0/16` is the VPC's automatically created local route. It enables routing between subnets in the same VPC, subject to security groups and network ACLs. `0.0.0.0/0` is the default route for all IPv4 destinations not matched by a more specific route.

## 3. NAT Gateway – purpose and configuration

A NAT Gateway allows instances in a private subnet to initiate outbound IPv4 connections to the internet. It does not provide inbound SSH access to private instances.

High-level setup:
1. Create/attach an Internet Gateway to the VPC.
2. Ensure the public subnet route table has `0.0.0.0/0` pointing to the Internet Gateway.
3. Allocate an Elastic IP.
4. Create the NAT Gateway in the public subnet and associate the Elastic IP.
5. Wait until the NAT Gateway state is `Available`.
6. Add `0.0.0.0/0` → NAT Gateway to the private route table.
7. Associate the private route table with the private subnet.

A NAT Gateway belongs in a public subnet because it needs a route to the Internet Gateway to reach the internet. The private EC2 instance normally does not need a public IPv4 address for this outbound path.

## 4. Security groups

### Public/Bastion EC2 security group
- Inbound: SSH TCP 22 from the administrator's trusted public IP (prefer My IP / a restricted CIDR).
- Outbound: allow the required traffic, commonly all outbound for this lab.

### Private EC2 security group
- Inbound: SSH TCP 22 from the Bastion Host's security group (recommended), not from the whole internet.
- Outbound: allow required destinations/ports. For a simple lab, all outbound was allowed.

Security groups are stateful. Network ACLs are stateless and should also be checked when troubleshooting.

## 5. SSH access through the Bastion Host

The lab used Windows PowerShell, a local PEM key, and SSH agent forwarding.

On Windows PowerShell, load the private key into the SSH agent (ensure the Windows OpenSSH Authentication Agent service is running):
```powershell
ssh-add "C:\Users\Hello\Downloads\Day16.key.pem"
```

Connect to the public EC2 with agent forwarding:
```powershell
ssh -A -i "C:\Users\Hello\Downloads\Day16.key.pem" ubuntu@YOUR_PUBLIC_IP
```

From the Bastion Host, connect to the private EC2:
```bash
ssh ubuntu@YOUR_PRIVATE_IP
```

Replace placeholders with the actual addresses from the EC2 console.

**Security note:** Do not copy your private PEM key onto the Bastion Host. Agent forwarding avoids placing the private key file on the server. Use it carefully and only with a trusted Bastion Host. Systems Manager Session Manager is another option where configured.

## 6. Practical verification performed

The user confirmed the private EC2 instance was running and successfully tested outbound connectivity.

### HTTPS test
Command:
```bash
curl -I https://www.google.com
```
User-shared result: the response showed `HTTP/2 200`. This confirms that the HTTPS request reached the website and received a successful response at the time of the test.

### ICMP connectivity test
Command:
```bash
ping -c 4 8.8.8.8
```
User-shared screenshot showed successful replies, including a line similar to:
```text
64 bytes from 8.8.8.8: icmp_seq=1 ttl=116 time=3.91 ms
```
The screenshot showed multiple replies. Exact values can vary between runs.

### Package repository test
Command:
```bash
sudo apt update
```
User confirmed that it was working. This verifies package repository connectivity at the time of the test.

**Troubleshooting note:** Ping failure alone does not prove that NAT is broken because ICMP may be blocked. Use multiple tests such as `curl`, DNS lookup, route inspection, and package manager output.

## 7. Linux troubleshooting commands

Run these from the private EC2 instance:

| Command | What it checks |
|---|---|
| `ip route` | Routing table and default route |
| `ping -c 4 8.8.8.8` | Basic IP/ICMP reachability |
| `nslookup google.com` | DNS name resolution |
| `curl -I https://www.google.com` | HTTPS connectivity and HTTP response |
| `sudo apt update` | Package repository access |
| `getent hosts google.com` | System name resolution |

Suggested troubleshooting sequence:
1. Confirm the EC2 instance is running and the correct subnet is used.
2. Check the private subnet's route-table association.
3. Confirm `0.0.0.0/0` points to the correct, available NAT Gateway.
4. Check NAT Gateway state and subnet placement.
5. Check the public route table has `0.0.0.0/0` → Internet Gateway.
6. Check the Internet Gateway is attached to the correct VPC.
7. Review security-group outbound rules and relevant network ACL rules.
8. Test IP connectivity, DNS, and HTTPS separately.
9. Check whether the destination website or package repository itself is unavailable.

## 8. NAT Gateway vs. Bastion Host

| Topic | NAT Gateway | Bastion Host |
|---|---|---|
| Type | Managed AWS networking service | EC2 instance used as a jump server |
| Main purpose | Private subnet outbound internet access | Administrator SSH access to private instances |
| Placement | Public subnet | Public subnet |
| Traffic direction/use | Private instance initiates outbound connection | Administrator connects to Bastion, then to private EC2 |
| Provides SSH access? | No | Yes, when configured |
| Requires the other? | No | No |

Memory aid:
- NAT Gateway = private EC2 to internet (outbound).
- Bastion Host = administrator to private EC2 (SSH administration).

## 9. What happens if the NAT Gateway is unavailable or deleted?

Private EC2 instances that rely on that NAT Gateway lose the outbound internet path. Package downloads, operating-system updates, and calls to external services may fail. Existing SSH access through a healthy Bastion Host can still work because Bastion SSH traffic does not depend on the NAT Gateway.

Check:
- NAT Gateway state.
- Private route table default route.
- Public route table default route to the Internet Gateway.
- Internet Gateway attachment.
- Security groups and network ACLs.

## 10. Blackhole route

If a route table still points to a target that has been deleted or is no longer available, AWS may mark the route as `blackhole`.

Example:
| Destination | Target | State |
|---|---|---|
| `10.0.0.0/16` | `local` | Active |
| `0.0.0.0/0` | Deleted NAT Gateway | Blackhole |

A blackhole route cannot forward traffic to its unavailable target. To fix it, edit the private route table and remove the invalid route, or replace it with a valid target when the intended architecture is restored.

**Subnet association clarification:** Deleting a NAT Gateway does not normally remove the private subnet's route-table association. Do not associate the subnet again if the correct private route table is already associated. Fix the invalid route instead.

## 11. Public subnet vs. private subnet

A subnet is considered public when its associated route table has a route to an Internet Gateway. For direct inbound/outbound IPv4 internet communication, an EC2 instance also needs a public IPv4 address and suitable security/network rules.

A private subnet does not have a direct route to the Internet Gateway. It can still get outbound internet access through a NAT Gateway if its route table sends the default route to that NAT Gateway.

Examples:
- Public subnet: Bastion Host or internet-facing load balancer.
- Private subnet: application EC2 or database server.

## 12. Why put database servers in private subnets?

Database servers should generally not be directly reachable from the public internet. Place them in private subnets and allow database traffic only from authorized application tiers/security groups and required sources. This reduces exposure and supports least-privilege network access.

## 13. Interview questions and answers

### Q1. What is a NAT Gateway?
**Answer:** A NAT Gateway allows instances in a private subnet to initiate outbound IPv4 connections to the internet. It does not allow unsolicited inbound connections and does not provide SSH access.

### Q2. Why is a NAT Gateway placed in a public subnet?
**Answer:** It is placed in a public subnet because it needs a route to the Internet Gateway to send traffic to the internet. It uses an Elastic IP for its public internet path.

### Q3. What happens if the NAT Gateway becomes unavailable?
**Answer:** Private instances that depend on it lose outbound internet connectivity. Package downloads, software updates, and communication with external services may fail. SSH through a healthy Bastion Host can still work.

### Q4. A private EC2 instance cannot connect to an external website. What would you check?
**Answer:** I would check the instance's route-table association, the `0.0.0.0/0` route to the NAT Gateway, NAT Gateway state, public route to the Internet Gateway, Internet Gateway attachment, security groups, network ACLs, and DNS. On Linux, I would use `ip route`, `ping`, `nslookup`, `getent hosts`, and `curl`.

### Q5. What is the difference between a NAT Gateway and a Bastion Host?
**Answer:** A NAT Gateway provides outbound internet connectivity for private instances. A Bastion Host is an EC2 jump server that administrators use to connect to private instances over SSH.

### Q6. Why is a Bastion Host placed in a public subnet?
**Answer:** The Bastion Host needs to be reachable from an administrator's trusted public IP address over SSH. From the Bastion Host, the administrator can connect to private EC2 instances. Its SSH access does not depend on the NAT Gateway.

### Q7. Can you SSH to a private EC2 instance through a Bastion Host after deleting the NAT Gateway?
**Answer:** Yes. SSH can still work if the Bastion Host is running, its security group allows the administrator's SSH connection, the private instance allows SSH from the Bastion Host, and the VPC local routing is available. NAT Gateway is not required for this SSH path.

### Q8. What is the destination CIDR for the default internet route?
**Answer:** `0.0.0.0/0`. It represents all IPv4 destinations not matched by a more specific route. In the public route table it points to the Internet Gateway; in the private route table it points to the NAT Gateway.

### Q9. What is the purpose of the `10.0.0.0/16` local route?
**Answer:** It enables routing between resources in the VPC CIDR, including resources in different subnets, subject to security groups and network ACLs. AWS creates this local route automatically.

### Q10. What is a blackhole route?
**Answer:** A blackhole route is a route whose target is unavailable or deleted. For example, if a NAT Gateway is deleted while the private route table still references it, the route may show `blackhole` and cannot forward traffic.

### Q11. Do we need to associate the private subnet again after deleting a NAT Gateway?
**Answer:** No, not if the correct private route table is already associated. Remove or replace the invalid NAT Gateway route; subnet association is a separate setting.

### Q12. What is the difference between a public and private subnet?
**Answer:** A public subnet's route table has a route to an Internet Gateway. A private subnet has no direct route to the Internet Gateway; it may use a NAT Gateway for outbound internet access.

### Q13. Why should a database server be in a private subnet?
**Answer:** To prevent direct exposure to the public internet. Allow database connections only from authorized application servers or other required sources using restrictive security-group rules.

### Q14. Which Linux commands help troubleshoot connectivity?
**Answer:** `ip route` checks routes; `ping` tests ICMP reachability; `nslookup` and `getent hosts` test DNS; `curl -I` tests HTTP/HTTPS; and `sudo apt update` checks package repository connectivity.

## 14. English practice – polished interview sentences

- “I will first check the private route table and confirm that the default route points to the NAT Gateway.”
- “Next, I will verify the NAT Gateway state and the public route to the Internet Gateway.”
- “I will use `curl` to test HTTPS connectivity and `nslookup` to verify DNS resolution.”
- “A Bastion Host provides administrative SSH access, whereas a NAT Gateway provides outbound internet connectivity.”
- “A private EC2 instance does not need a public IP address to access the internet through a NAT Gateway.”

## 15. GitHub repository instructions

Suggested repository structure:
```text
AWS_DEVOPS11/
└── Day16-NAT-Gateway-Bastion-Host/
    └── README.md
```

From the local clone of your repository or your EC2 development environment:
```bash
cd ~/AWS_DEVOPS11
mkdir -p Day16-NAT-Gateway-Bastion-Host
```

Save this note as:
`Day16-NAT-Gateway-Bastion-Host/README.md`

Then run:
```bash
git status
git add Day16-NAT-Gateway-Bastion-Host/README.md
git commit -m "Add Day 16 NAT Gateway and Bastion Host notes"
git push origin main
```

If your default branch is named `master`, use `master` instead of `main`. If the file is already committed, edit it and repeat `git add`, `git commit`, and `git push`.

## 16. Cleanup checklist

Before leaving the lab, verify resources in the AWS Console:
- Delete the NAT Gateway if it is no longer required; wait until deletion completes.
- Release the Elastic IP only after the NAT Gateway is deleted and the address is no longer associated or needed.
- Stop or terminate EC2 instances that are no longer required. Termination is permanent for the instance's local instance-store data.
- Remove unused resources carefully, checking dependencies before deleting route tables, subnets, or the VPC.

NAT Gateways incur hourly and data-processing charges while provisioned. Check current AWS pricing for your Region and account.

## Lab result summary

The user confirmed:
- Private EC2 instance was running.
- SSH access from the public EC2/Bastion Host to the private EC2 was successful.
- `curl -I https://www.google.com` returned `HTTP/2 200` in the shared test.
- `ping 8.8.8.8` returned successful replies in the shared test.
- `sudo apt update` was confirmed working.

These are the outputs/results shared during the practical session. Any future rerun may produce different IPs, latency, headers, or package output.

