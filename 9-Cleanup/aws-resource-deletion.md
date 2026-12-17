## 14. Cleanup and security

This was a short-lived lab. Avoid leaving NAT Gateways, ALBs, EC2, RDS or EBS snapshots running unnecessarily. Save only non-sensitive documentation and required backups. Delete ASGs first, then ALBs/target groups, launch templates, unused AMIs and associated snapshots, remaining EC2, DB resources after backup decision, NAT gateways/EIPs, S3 objects/bucket, routes, IGW, subnets, SGs and VPC. Delete dedicated IAM resources only when unused.

Rotate the exposed lab credential, remove secret-bearing S3 objects/source revisions and retire the old AppTier image/snapshots. Stop public exposure until the application is authenticated and SQL queries are parameterized. This report does not claim production security or verified high availability.

## References

- [Original project repository](https://github.com/iamtejasmane/aws-three-tier-web-app)
- [AWS ALB target health checks](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html)
- [AWS ALB security groups](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-update-security-groups.html)
- [AWS RDS CA bundles](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.SSL.html)
- [PM2 startup](https://pm2.keymetrics.io/docs/usage/startup/)
- [mysql2 documentation](https://sidorares.github.io/node-mysql2/docs)

**Implementation and practical documentation:** Vivek Taware | DevOps & Cloud Engineering

