## 5. Phase 4 — RDS MySQL and AppLayer

**RDS:** Subnet groups → Create DB subnet group → select both private DB subnets. Databases → Create database → MySQL-compatible RDS engine → existing VPC → DB subnet group → public access No → DBSG. Use the writer endpoint, port 3306, and your database username/password. The lab used an admin login; create a least-privilege application user for a long-lived deployment.

**AppLayer EC2:** Ubuntu x86_64, private app subnet, public IP disabled, PrivateInstanceSG, three-tier-ec2-role. Connect using EC2 → Connect → Session Manager.

```bash
sudo apt update
sudo apt install -y mysql-client curl unzip ca-certificates gnupg
mysql --version
cd "$HOME"
curl -fSL https://truststore.pki.rds.amazonaws.com/global/global-bundle.pem -o global-bundle.pem
mysql -h YOUR_RDS_ENDPOINT -P 3306 -u admin -p \
  --ssl-mode=VERIFY_IDENTITY --ssl-ca="$HOME/global-bundle.pem"
