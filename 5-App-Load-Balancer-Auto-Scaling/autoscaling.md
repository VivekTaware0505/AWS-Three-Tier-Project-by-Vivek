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


