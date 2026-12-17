EC2 → Instances → Select AppLayer → Connect → Session Manager.



```bash
sudo apt update
sudo apt install -y mysql-client curl unzip ca-certificates gnupg
mysql --version
cd "$HOME"
curl -fSL https://truststore.pki.rds.amazonaws.com/global/global-bundle.pem -o global-bundle.pem
mysql -h YOUR_RDS_ENDPOINT -P 3306 -u admin -p \
  --ssl-mode=VERIFY_IDENTITY --ssl-ca="$HOME/global-bundle.pem"
```

**In the MySQL prompt:**

```sql
CREATE DATABASE IF NOT EXISTS webappdb;
USE webappdb;
CREATE TABLE IF NOT EXISTS transactions (
    id INT AUTO_INCREMENT PRIMARY KEY,
    amount DECIMAL(10,2) NOT NULL,
    description VARCHAR(255),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
INSERT INTO transactions (amount, description)
VALUES (500, 'AWS three tier project test');
SELECT * FROM transactions;
EXIT;
```

Insert the sample only once. Confirm the row before exiting. The MySQL client is not a local database server; data resides in RDS.
