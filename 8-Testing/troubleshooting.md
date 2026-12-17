## 12. Troubleshooting log

| Error / symptom | Resolution or diagnostic |
|---|---|
| Session Manager: instance not connected | Verify EC2 role/SSM agent, outbound HTTPS 443, private subnet NAT route and public NAT route to IGW. |
| `source: not found`, `nvm: not found` | Session Manager used sh; use system-wide NodeSource installation instead of a shell-bound PATH. |
| `index.js not found` | S3 was empty; upload app-tier files and download recursively to the correct path. |
| `aws: not found` / curl write permission denied | Install AWS CLI in a writable directory, e.g. /tmp; verify IAM via STS. |
| `getaddrinfo ENOTFOUND` | Set DB_HOST to hostname only; remove leading whitespace and the entire mysql CLI command. |
| `Orequire is not defined` | Correct malformed first line in DbConfig.js; check actual module import and syntax. |
| `ER_NOT_SUPPORTED_AUTH_MODE` | Replace old mysql import with mysql2; configure AWS RDS CA TLS. Verified successful. |
| `Result: protocol` for PM2 | Save app list; stop service and manually running daemon; start systemd service. Verified successful. |
| Internal ALB Request timed out | Correct SG port 4000 source, ALB attached SG and outbound; target became Healthy. |
| React build killed / missing index.html / ESLint error | Add safe swap if needed, restore missing HTML entrypoint, temporary lint bypass. |
| `cd ~/nginx.config` | Nginx config is a file, not directory; use cat or editor and correct filename. |
| ASG No AMI specified | Choose AMI in launch-template version; select that version in ASG. |
| Two new AppTier targets Unhealthy | **Open:** verify launch template/security group, PM2 service startup, port 4000, health path, SSL/DB connection, subnet/NACL. |

### Pending AppTier ASG troubleshooting

On each **new** AppTier instance, not the original:

```bash
sudo systemctl status pm2-ssm-user --no-pager
sudo journalctl -u pm2-ssm-user -n 50 --no-pager
pm2 list
sudo ss -lntp | grep 4000
curl --max-time 5 -i http://localhost:4000/health
curl --max-time 10 http://localhost:4000/transaction
pm2 logs app-tier --err --lines 40 --nostream
```

If local health fails, investigate startup and fix the image or startup configuration. If local health succeeds but ALB times out, verify actual attached launch-template SG, ALB SG/outbound 4000, AZ enablement, target port, and NACLs. Make a new sanitized AMI/template version if required and replace unhealthy instances via the ASG. Keep the known-good original AppLayer serving while investigating. Do not assume the root cause until logs confirm it.


