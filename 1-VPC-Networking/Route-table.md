Step 4: Create Public Route Table
Open VPC > Route Tables.
Click Create route table.

Name it rt-public.
Select VPC three-tier-vpc.

Add route:
Destination

Target
0.0.0.0/0

Internet Gateway
Associate the route table with public-web-a and public-web-b.



Step 5: Create Application Route Tables
Create route table rt-app-a.
Associate it with private-app-a.
Create route table rt-app-b.
Associate it with private-app-b.
The NAT Gateway routes will be added after the NAT Gateway is created.

Step 6: Create Database Route Table
Create route table rt-database.
Associate it with private-db-a and private-db-b.
Keep the local route only.



Step 8: Add NAT Routes
For both application route tables:
Open the route table.
Click Routes > Edit routes.
Add destination 0.0.0.0/0.
Select NAT Gateway nat-app-a.

Save changes.
