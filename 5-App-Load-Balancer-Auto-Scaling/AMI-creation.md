## 4. Phase 3 — IAM role and S3 code

1. IAM → Roles → Create role → AWS service → EC2.
2. Role: `three-tier-ec2-role`. Attach `AmazonSSMManagedInstanceCore` and S3 read access scoped to the project bucket (the learning setup used S3 read access).
3. Launch EC2 with this instance profile, or attach it through EC2 → Actions → Security → Modify IAM role.
4. S3 → Create bucket in Mumbai, block public access, keep encryption enabled.
5. Clone/download the upstream repository on your local computer. Upload the application files from `application-code/`, **without secrets or node_modules**.

```text
project-code-bucket/
├── app-tier/
│   ├── DbConfig.js
│   ├── TransactionService.js
│   ├── index.js
│   └── package.json
├── web-tier/
│   ├── public/
│   ├── src/
│   └── package.json
└── nginx.conf
```
