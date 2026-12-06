# AWS Three-Tier Web Application

## Project Overview

This project demonstrates the deployment of a three-tier web application on Amazon Web Services (AWS).

The application is divided into three layers:

1. **Web Tier** – Handles user requests and serves the frontend.
2. **Application Tier** – Processes backend logic and API requests.
3. **Database Tier** – Stores application data using Amazon Aurora MySQL.

The goal of this project is to understand AWS networking, security, compute, database, load balancing, Auto Scaling, and monitoring services through practical implementation.

## Project Objectives

- Create a custom AWS Virtual Private Cloud (VPC).
- Configure public and private subnets.
- Configure Internet Gateway and NAT Gateway.
- Implement secure communication using Security Groups.
- Deploy application servers on Amazon EC2.
- Deploy a MySQL-compatible database using Amazon Aurora.
- Configure Application Load Balancers.
- Configure EC2 Auto Scaling Groups.
- Monitor application infrastructure using Amazon CloudWatch.
- Document the deployment and troubleshooting process.

## AWS Services Used

| AWS Service | Purpose |
|---|---|
| Amazon VPC | Creates an isolated network |
| Subnets | Separates public and private resources |
| Internet Gateway | Provides internet connectivity to public subnets |
| NAT Gateway | Allows private resources to access the internet outbound |
| Route Tables | Controls network traffic routing |
| Security Groups | Controls inbound and outbound traffic |
| Amazon EC2 | Runs web and backend servers |
| Amazon S3 | Stores and transfers application files |
| IAM | Provides secure access permissions |
| AWS Systems Manager | Allows secure instance management |
| Amazon Aurora MySQL | Stores application data |
| Application Load Balancer | Distributes application traffic |
| EC2 Auto Scaling | Maintains and scales EC2 instances |
| Amazon CloudWatch | Monitors AWS resources and application metrics |

## Architecture

The application follows a three-tier architecture.

```text
                       Internet
                          |
                          |
              Internet-facing ALB
                          |
                          |
                    Web Tier
                 EC2 + NGINX
                          |
                          |
                  Internal ALB
                          |
                          |
                 Application Tier
                  EC2 + Node.js
                          |
                          |
                 Aurora MySQL
                  Database Tier
```

The web and application tiers will be deployed across two Availability Zones to improve availability.

## Network Configuration

### VPC

| Setting | Value |
|---|---|
| VPC Name | three-tier-vpc |
| IPv4 CIDR | 10.0.0.0/16 |
| AWS Region | ap-south-1 |
| Availability Zones | 2 |

### Subnet Configuration

| Subnet Name | CIDR | Tier |
|---|---|---|
| public-web-a | 10.0.1.0/24 | Public Web |
| public-web-b | 10.0.2.0/24 | Public Web |
| private-app-a | 10.0.11.0/24 | Private Application |
| private-app-b | 10.0.12.0/24 | Private Application |
| private-db-a | 10.0.21.0/24 | Private Database |
| private-db-b | 10.0.22.0/24 | Private Database |

## Phase 1: VPC Networking

### Step 1: Create VPC

1. Open AWS Console.
2. Search for VPC.
3. Select Your VPCs.
4. Click Create VPC.
5. Select VPC only.
6. Enter the VPC name: `three-tier-vpc`.
7. Enter IPv4 CIDR: `10.0.0.0/16`.
8. Click Create VPC.

### Step 2: Create Subnets

1. Open VPC > Subnets.
2. Click Create subnet.
3. Select the VPC `three-tier-vpc`.
4. Create six subnets using the subnet table above.
5. Select two different Availability Zones.
6. Enable Auto-assign public IPv4 address for the two public web subnets only.

### Step 3: Create Internet Gateway

1. Open VPC > Internet Gateways.
2. Click Create internet gateway.
3. Name it `three-tier-igw`.
4. Create the gateway.
5. Select Actions > Attach to VPC.
6. Attach it to `three-tier-vpc`.

### Step 4: Create Public Route Table

1. Open VPC > Route Tables.
2. Click Create route table.
3. Name it `rt-public`.
4. Select VPC `three-tier-vpc`.
5. Add route:

| Destination | Target |
|---|---|
| 0.0.0.0/0 | Internet Gateway |

6. Associate the route table with `public-web-a` and `public-web-b`.

### Step 5: Create Application Route Tables

1. Create route table `rt-app-a`.
2. Associate it with `private-app-a`.
3. Create route table `rt-app-b`.
4. Associate it with `private-app-b`.

The NAT Gateway routes will be added after the NAT Gateway is created.

### Step 6: Create Database Route Table

1. Create route table `rt-database`.
2. Associate it with `private-db-a` and `private-db-b`.
3. Keep the local route only.

### Step 7: Create NAT Gateway

1. Open VPC > NAT Gateways.
2. Click Create NAT Gateway.
3. Name it `nat-app-a`.
4. Select public subnet `public-web-a`.
5. Select Public connectivity type.
6. Allocate an Elastic IP.
7. Create the NAT Gateway.
8. Wait until the status becomes Available.

### Step 8: Add NAT Routes

For both application route tables:

1. Open the route table.
2. Click Routes > Edit routes.
3. Add destination `0.0.0.0/0`.
4. Select NAT Gateway `nat-app-a`.
5. Save changes.

### Phase 1 Verification

- VPC created successfully.
- Six subnets created.
- Internet Gateway attached.
- Public route table configured.
- Application route tables configured.
- Database route table configured.
- NAT Gateway available.
- Route table associations verified.

## Phase 2: Security Groups

### Security Group Configuration

| Security Group | Inbound Port | Source |
|---|---|---|
| sg-external-alb | 80, 443 | Internet |
| sg-web-tier | 80 | External ALB SG |
| sg-internal-alb | 80 | Web Tier SG |
| sg-app-tier | 4000 | Internal ALB SG |
| sg-database | 3306 | App Tier SG |

### Step 1: Create Security Groups

1. Open EC2 > Security Groups.
2. Click Create security group.
3. Select VPC `three-tier-vpc`.
4. Create the five security groups listed above.

### Step 2: Configure External ALB Security Group

Allow:

- HTTP port 80 from `0.0.0.0/0`
- HTTPS port 443 from `0.0.0.0/0`

### Step 3: Configure Web Tier Security Group

Allow:

- HTTP port 80 from `sg-external-alb`

### Step 4: Configure Internal ALB Security Group

Allow:

- HTTP port 80 from `sg-web-tier`

### Step 5: Configure App Tier Security Group

Allow:

- TCP port 4000 from `sg-internal-alb`

### Step 6: Configure Database Security Group

Allow:

- MySQL port 3306 from `sg-app-tier`

### Phase 2 Verification

- Five security groups created.
- All security groups belong to the project VPC.
- Only required traffic is allowed.
- Database is not publicly accessible.
- Backend port 4000 is not publicly accessible.

## Deployment Plan

| Phase | Description |
|---|---|
| Phase 1 | VPC Networking |
| Phase 2 | Security Groups |
| Phase 3 | Aurora MySQL Database |
| Phase 4 | Application Tier |
| Phase 5 | Application Tier Load Balancer and Auto Scaling |
| Phase 6 | Web Tier Deployment |
| Phase 7 | Web Tier Load Balancer and Auto Scaling |
| Phase 8 | Testing and Monitoring |
| Phase 9 | Documentation and Cleanup |

## Security Best Practices

- Keep the database in private subnets.
- Do not expose database port 3306 to the internet.
- Do not expose backend port 4000 to the internet.
- Use IAM roles instead of storing AWS credentials in application files.
- Use AWS Systems Manager Session Manager for secure EC2 access.
- Do not upload passwords, access keys, or secret files to GitHub.
- Use HTTPS for the final public website.
- Restrict Security Group rules to required sources.

## Cost Management

The project may create billable AWS resources, including:

- EC2 instances
- NAT Gateways
- Aurora database instances
- Application Load Balancers
- Elastic IP addresses
- EBS volumes
- Snapshots and data transfer

Resources will be monitored and deleted when they are no longer required for the practical.







Screenshots will be added to the following folders:



Author

Vivek Taware

AWS Cloud and DevOps Learning Project
