Step 3: Create Web Tier Launch Template
EC2 → Launch Templates → Create.
Configuration:
•	Name: web-tier-launch-template
•	AMI: Web Tier ka configured AMI
•	Instance type: Web Tier ke liye selected instance type
•	Security Group: WebTierSG
•	IAM Instance Profile: three-tier-ec2-role
Web Tier AMI banane se pehle Nginx aur React deployment properly test kar lena.

