### Install Node.js and PM2

The verified versions were Node.js 22.24.0, npm 10.9.9 and PM2 7.1.4. NodeSource was used to install Node system-wide, avoiding the earlier Session Manager shell/NVM PATH issue.

```bash
sudo apt install -y ca-certificates curl gnupg build-essential
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo bash
sudo apt install -y nodejs
node --version
npm --version
sudo npm install -g pm2
pm2 --version
```

### AWS CLI and application download

```bash
cd /tmp
curl -fSL https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip -o awscliv2.zip
unzip awscliv2.zip
sudo ./aws/install
aws --version
aws sts get-caller-identity
aws s3 ls s3://YOUR_BUCKET/app-tier/
mkdir -p "$HOME/app-tier"
aws s3 cp s3://YOUR_BUCKET/app-tier/ "$HOME/app-tier/" --recursive
cd "$HOME/app-tier"
ls -lh
cat package.json
npm install
npm install mysql2
```

The CLI installation shown is for x86_64; skip if AWS CLI is already installed. EC2 uses its IAM role, not manually configured access keys.


