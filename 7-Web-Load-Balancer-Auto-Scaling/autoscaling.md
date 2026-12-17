
### Auto Scaling groups

EC2 → Auto Scaling Groups → Create → select launch template and version.

| Setting | WebTier-ASG | AppTier-ASG |
|---|---|---|
| Subnets | Both public web | Both private app |
| Target group | WebTier-TG | AppTier-TG |
| Desired / Min / Max | 2 / 2 / 3 (example) | 2 / 2 / 3 (example) |
| Health checks | EC2 + ELB | EC2 + ELB |
| Grace period | 300 s example | 300 s example |
| Scaling | CPU target tracking 50% example | CPU target tracking 50% example |

The groups launched instances in the lab. Verify the registered targets and ASG Activity. EC2 instance status checks are not equivalent to ALB health checks. Only deregister and stop the original source instance after **all replacement instances in that tier are healthy** and transactions still work. Keep the original AppLayer running until the AppTier ASG issue is resolved.

### Execution evidence — selected terminal results

These are excerpts from my actual Ubuntu lab outputs, with deployment identifiers omitted.

Verified versions: Node.js 22.24.0; npm 10.9.9; PM2 7.1.4; AWS CLI 2.44.2.

```text
$ sudo systemctl status pm2-ssm-user --no-pager
Active: active (running)
$ sudo nginx -t
nginx: configuration file /etc/nginx/nginx.conf test is successful
$ curl -I http://localhost/
HTTP/1.1 200 OK
$ curl http://localhost/api/transaction
{"result":[{"id":1,"amount":"500.00","description":"AWS three tier project test"}]}
```

The public ALB returned the same JSON record in the browser test. These results establish the working core deployment; they do not establish that all Auto Scaling replacement targets are healthy.


