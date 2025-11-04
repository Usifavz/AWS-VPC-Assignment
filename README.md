# AWS VPC & Networking Assignment

## Overview
This assignment demonstrates creating a custom AWS VPC, launching EC2 instances in public and private subnets, configuring Security Groups, enabling connectivity, and testing VPC Peering.

---

## Steps Followed

1. **Create Custom VPC**
   - Created `StudentVPC` with CIDR block `10.0.0.0/16`.

2. **Create Subnets**
   - Public subnet: `10.0.1.0/24` for web server.
   - Private subnet: `10.0.2.0/24` for database server.
   - Placed subnets in different Availability Zones for redundancy.

3. **Configure Gateways and Routing**
   - Attached Internet Gateway to VPC.
   - Updated public subnet route table to allow internet access.
   - Created NAT Gateway in the public subnet.
   - Updated private subnet route table to allow outbound internet via NAT.

4. **Launch EC2 Instances**
   - Public subnet instance (web server) with public IP for SSH access.
   - Private subnet instance (database) without public IP.
   - Verified connectivity:
     ```bash
     ssh -i ~/student-key.pem ec2-user@<public-ip>

5. **Configure Security Groups**
   - Web server SG: Allow inbound HTTP (80) from anywhere, SSH (22) from my IP.
   - Private server SG: Allow inbound traffic only from web server’s private IP.

6. **VPC Peering**
   - Created `AnalyticsVPC` with CIDR `10.1.0.0/16`.
   - Established VPC Peering with `StudentVPC`.
   - Updated route tables to allow cross-VPC traffic.
   - Confirmed connectivity with ping between instances in different VPCs.

---

## Key Differences: Security Groups vs NACLs

| Feature            | Security Group                     | Network ACL (NACL)                  |
|-------------------|----------------------------------|-----------------------------------|
| Level             | Instance-level                    | Subnet-level                       |
| Default Behavior  | Deny all inbound, allow all outbound | Allow all by default               |
| Stateful          | Yes (response traffic allowed automatically) | No (response must be explicitly allowed) |
| Rules             | Allow rules only                   | Allow and deny rules               |

---

## Importance of Private Subnets + NAT
- **Private subnets** protect sensitive resources (e.g., databases) from direct internet access.  
- **NAT Gateway** allows instances in private subnets to access the internet for updates or external services without exposing them publicly.  
- This setup enhances security and reduces attack surface for internal resources.

