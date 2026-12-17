## 8. Phase 7 — WebLayer deployment and React build

Launch Ubuntu EC2 in a public web subnet, with WebTier-SG and three-tier-ec2-role. The learning setup used a public IP for outbound connectivity; the browser accesses the application through the external ALB. Use Session Manager.

```bash
sudo apt update
sudo apt install -y nginx curl unzip build-essential
sudo systemctl enable --now nginx
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo bash
sudo apt install -y nodejs
node -v
npm -v
free -h
sudo swapon --show
```

**If memory is low and no swap exists**, create 2 GiB swap only if sufficient disk is available (check `df -h`). Do not overwrite an existing swapfile.

```bash
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
grep -q '^/swapfile ' /etc/fstab || echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
free -h
```

Install AWS CLI as in Phase 5 if needed. Upload complete web-tier source (including public/ and src/) to S3.

```bash
mkdir -p "$HOME/web-tier"
aws s3 cp s3://YOUR_BUCKET/web-tier/ "$HOME/web-tier/" --recursive
cd "$HOME/web-tier"
ls -la
```

The downloaded files lacked `public/index.html`. Prefer the original file; the lab used this minimal fallback when absent:

```bash
mkdir -p public
if [ ! -f public/index.html ]; then
cat > public/index.html <<'HTML'
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>AWS Three Tier Web Application</title>
</head>
<body><div id="root"></div></body>
</html>
HTML
fi
npm install
DISABLE_ESLINT_PLUGIN=true npm run build
sudo mkdir -p /var/www/web-tier
sudo cp -r build/. /var/www/web-tier/
sudo chown -R www-data:www-data /var/www/web-tier
ls -lh /var/www/web-tier/index.html
```

Disabling ESLint was a temporary workaround for the project's Jest/ESLint compatibility error; fix the dependency mismatch and re-enable linting for production.


