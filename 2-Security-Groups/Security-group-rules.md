
## 3. Phase 2 — Security groups

Create these groups in the project VPC. Names are representative; choose the actual attached group IDs in the console.

| Group | Inbound | Source |
|---|---|---|
| Internet-Facing-lb-sg | TCP 80 | Trusted test-client CIDR; public demo only if safe |
| WebTier-SG | TCP 80 | Internet-Facing-lb-sg |
| internal-lb-sg | TCP 80 | WebTier-SG |
| PrivateInstanceSG | TCP 4000 | internal-lb-sg |
| DBSG | TCP 3306 | PrivateInstanceSG |

Outbound: allow necessary traffic for ALBs to target ports, WebTier to internal ALB, AppTier to RDS, DNS, HTTPS for SSM/S3/package installation, and return traffic. Default outbound was used in the lab; review and restrict in production. Never open ports 4000 or 3306 to the internet. SSH port 22 is not required with Session Manager.
