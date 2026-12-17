## 13. Final validation and learning outcomes

| Test | Result at documentation checkpoint |
|---|---|
| MySQL login, table creation, sample row | Verified |
| AppLayer /health and /transaction | Verified |
| PM2 systemd enabled and service active | Verified |
| Original AppTier target | Healthy |
| WebLayer → internal ALB → RDS | Verified |
| Nginx HTTP 200 + /health + /api/transaction | Verified |
| External ALB browser API request | Verified |
| WebTier ASG | Instances launched; target status after replacement not independently verified |
| AppTier ASG | Instances launched; two new targets unhealthy |
| Full frontend interaction, ASG self-healing, RDS failover | Pending |

After both replacement targets in each tier are healthy, test one-instance failure at a time and confirm ASG replacement plus continued website/API access. CloudWatch metrics: CPUUtilization, HealthyHostCount, UnHealthyHostCount, RequestCount, TargetResponseTime and RDS DatabaseConnections.


