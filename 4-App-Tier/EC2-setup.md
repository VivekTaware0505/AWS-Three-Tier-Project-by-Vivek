AWS Console → EC2 → Launch Instance.
Configuration:
•	Name: AppLayer
•	OS: Ubuntu
•	Instance type: Project ke requirements ke according
•	VPC: three-tier-vpc
•	Subnet: Private-App-AZ1
•	Auto-assign Public IP: Disabled
•	Security Group: PrivateInstanceSG
•	IAM Role: three-tier-ec2-role






EC2 → Launch Instance.
Configuration:
•	Name: WebLayer
•	OS: Ubuntu
•	Instance type: Project requirements ke according
•	VPC: three-tier-vpc
•	Subnet: Public-Web-AZ1
•	Security Group: WebTierSG
•	IAM Role: three-tier-ec2-role
