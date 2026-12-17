Step 3: Create Web Tier Launch Template
EC2 → Launch Templates → Create.
Configuration:
•	Name: web-tier-launch-template
•	AMI: Web Tier ka configured AMI
•	Instance type: Web Tier ke liye selected instance type
•	Security Group: WebTierSG
•	IAM Instance Profile: three-tier-ec2-role
Web Tier AMI banane se pehle Nginx aur React deployment properly test kar lena.




## 11. Phase 10 — AMIs, launch templates and Auto Scaling

### AMI preparation

- EC2 → Instances → source instance → Actions → Image and templates → Create image. Make WebTier-AMI and AppTier-AMI, preferably with reboot enabled (short downtime).
- Before creating a reusable App AMI, move credentials to runtime secret retrieval, remove secret files/caches, rotate any exposed password, and verify app startup. Do not share or reuse a credential-bearing image publicly.
- EC2 → AMIs → Owned by me → wait for Available.

In my lab both images were created, but the AppTier AMI was produced before credential hardening. It is a private lab artifact and must be replaced with a sanitized image before ongoing use.

### Launch templates

| Setting | WebTier-LT | AppTier-LT |
|---|---|---|
| AMI | WebTier-AMI | Sanitized AppTier-AMI |
| Instance type | t3.micro example | t3.micro example |
| Security group | WebTier-SG | PrivateInstanceSG |
| IAM instance profile | three-tier-ec2-role | three-tier-ec2-role |
| Subnet | Do not include | Do not include |
| Public IP | Match web egress design | Disabled |
| IMDS | IMDSv2 required | IMDSv2 required |
| Startup | Nginx enabled | PM2 + runtime credentials |

If **No AMI specified**, select the actual AMI in a new launch-template version, set it as default if desired and select the specific verified version when creating/updating the ASG.

### Auto Scaling groups
