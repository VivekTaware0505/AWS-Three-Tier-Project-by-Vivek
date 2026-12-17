## 9. Phase 8 — Nginx reverse proxy

The React code calls `/api/transaction`. Nginx serves React and forwards that path to the internal ALB as `/transaction` (the trailing slash in proxy_pass matters).

For a clean Ubuntu install, use a site configuration inside `/etc/nginx/sites-available/`, remove the default site symlink only when it is the stock default, and leave any other existing site intact. The lab used a simplified main nginx.conf with the same server block.

```nginx
server {
    listen 80 default_server;
    listen [::]:80 default_server;
    server_name _;
    root /var/www/web-tier;
    index index.html;

    location = /health {
        default_type text/plain;
        return 200 "Web Tier Health Check";
    }
    location / {
        try_files $uri $uri/ /index.html;
    }
    location /api/ {
        proxy_pass http://YOUR_INTERNAL_ALB_DNS:80/;
        proxy_http_version 1.1;
        proxy_set_header Host $proxy_host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Save as `/etc/nginx/sites-available/web-tier` using sudo, substitute the actual internal ALB DNS, ensure the main config includes sites-enabled once, then enable it (fresh stock Ubuntu only):

```bash
sudo rm -f /etc/nginx/sites-enabled/default
sudo ln -s /etc/nginx/sites-available/web-tier /etc/nginx/sites-enabled/web-tier
sudo nginx -t
sudo systemctl reload nginx
sudo systemctl status nginx --no-pager
curl -I http://localhost/
curl -sS http://localhost/health
curl -sS http://localhost/api/transaction
```

Only reload if `nginx -t` succeeds. For the existing lab's standalone main config, keep its already-working configuration rather than adding duplicate server blocks. On a production deployment account for ALB DNS changes over time.

Observed: Nginx active, HTTP 200, Web Tier Health Check, and the same test transaction returned through the reverse proxy.

