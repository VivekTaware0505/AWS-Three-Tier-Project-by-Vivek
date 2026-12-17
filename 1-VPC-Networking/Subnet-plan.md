Step 2: Create Subnets
Open VPC > Subnets.
Click Create subnet.
Select the VPC three-tier-vpc.
Create six subnets using the subnet table above.
Select two different Availability Zones.
Enable Auto-assign public IPv4 address for the two public web subnets only.




**AWS Console:** VPC → Your VPCs → Create VPC. Create a VPC with DNS resolution/hostnames enabled, then create six subnets in two AZs. The values below are an example consistent with the lab layout; use your actual VPC/subnet CIDRs.

| Subnet | AZ | Example IPv4 CIDR |
|---|---|---|
| Public-Web-AZ1 | ap-south-1a | 10.0.0.0/24 |
| Public-Web-AZ2 | ap-south-1b | 10.0.1.0/24 |
| Private-App-AZ1 | ap-south-1a | 10.0.2.0/24 |
| Private-App-AZ2 | ap-south-1b | 10.0.3.0/24 |
| Private-DB-AZ1 | ap-south-1a | 10.0.4.0/24 |
| Private-DB-AZ2 | ap-south-1b | 10.0.5.0/24 |

VPC example: `10.0.0.0/16`.
