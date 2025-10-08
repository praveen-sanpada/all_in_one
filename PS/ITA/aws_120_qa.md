# AWS Interview Q&A (120) — Copy-Paste Friendly

> Format: `Q# Question` then `Answer` with concise explanation and code/CLI where helpful.

---

## Foundations & Global Concepts

Q1. What is AWS?
Answer:
- Amazon Web Services: a global cloud platform providing compute, storage, databases, networking, ML, analytics, and security services on a pay‑as‑you‑go model.

---

Q2. AWS global infrastructure terms?
Answer:
- **Region** (geographical area), **Availability Zone (AZ)** (one or more data centers), **Edge location** (CloudFront/Route 53 points of presence).

---

Q3. Multi‑AZ vs Multi‑Region?
Answer:
- Multi‑AZ = high availability within a region; Multi‑Region = disaster recovery/latency routing across regions (higher cost/complexity).

---

Q4. Shared Responsibility Model?
Answer:
- AWS: **security of** the cloud (hardware, facilities). Customer: **security in** the cloud (configs, IAM, data, OS).

---

Q5. Well‑Architected Framework pillars?
Answer:
- **Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization, Sustainability.**

---

Q6. IAM users vs roles vs policies?
Answer:
- **User** = identity with long‑term creds. **Role** = assumable identity with temporary creds (STS). **Policy** = JSON permissions document attached to identities/resources.

---

Q7. Identity‑based vs resource‑based policy?
Answer:
- Identity‑based on users/roles/groups; resource‑based attached to resources (S3 bucket policy, Lambda permissions, KMS key policy).

---

Q8. SCPs (Service Control Policies) in Organizations?
Answer:
- Guardrails at account/OU level; set permission boundaries (never grant, only restrict).

---

Q9. Root user best practice?
Answer:
- Don’t use for daily tasks; enable MFA; lock away access keys; use roles/admin users instead.

---

Q10. IAM policy evaluation logic?
Answer:
- Explicit **deny** overrides allow; if no allow => default deny. Permission boundaries/SCPs also restrict.

---

## Networking & VPC

Q11. What is a VPC?
Answer:
- Virtual Private Cloud: logically isolated network with subnets, route tables, NACLs, and security groups.

---

Q12. Public vs private subnet?
Answer:
- Public has route to Internet Gateway (IGW). Private has no direct internet route (use NAT for egress).

---

Q13. Security Group vs NACL?
Answer:
- **SG**: stateful, instance‑level, allow rules only. **NACL**: stateless, subnet‑level, allow/deny numbered rules.

---

Q14. NAT Gateway vs NAT Instance?
Answer:
- Managed, scalable NAT Gateway vs self‑managed EC2 acting as NAT (cheaper but ops heavy).

---

Q15. VPC endpoints?
Answer:
- Private connectivity to AWS services: **Interface** (ENI) or **Gateway** (S3/DynamoDB). Keeps traffic on AWS network.

---

Q16. VPC peering vs Transit Gateway?
Answer:
- Peering is point‑to‑point. TGW is hub‑and‑spoke for thousands of VPCs/sites/VPNs; supports routing domains.

---

Q17. PrivateLink?
Answer:
- Expose a service privately via NLB + Interface Endpoints, without opening to the public internet.

---

Q18. Route 53 routing policies?
Answer:
- Simple, Weighted, Latency, Failover, Geolocation, Geoproximity, Multi‑Value Answer.

---

Q19. Route 53 health checks & failover?
Answer:
- Monitor endpoints (HTTP/TCP/CloudWatch Alarm) and automatically shift traffic to healthy resources.

---

Q20. VPC Flow Logs?
Answer:
- Capture IP traffic metadata for interfaces/subnets/VPCs into CloudWatch Logs/S3 for analysis.

---

## Compute

Q21. EC2 instance families (high‑level)?
Answer:
- General (t,m), Compute (c), Memory (r,x), Storage (i,d,h), Accelerated (p,g,inf,dl).

---

Q22. EC2 purchasing options?
Answer:
- On‑Demand, Reserved Instances (Standard/Convertible), Savings Plans (Compute/EC2), Spot, Dedicated Hosts/Instances.

---

Q23. EBS vs Instance Store?
Answer:
- EBS is durable network block storage; Instance Store is ephemeral local NVMe/SATA that’s lost on stop/terminate.

---

Q24. EBS volume types?
Answer:
- gp3/gp2 (SSD general), io2/io1 (provisioned IOPS), st1/sc1 (HDD).

---

Q25. EBS snapshots?
Answer:
- Incremental, stored in S3 (managed). Use for backup, cross‑region copy, Fast Snapshot Restore (FSR) for warm performance.

---

Q26. Auto Scaling Group (ASG) basics?
Answer:
- Scales EC2 based on demand using policies (target tracking, step, scheduled) across multiple AZs.

---

Q27. Load balancers types?
Answer:
- ALB (HTTP/HTTPS + path/host routing/WebSocket), NLB (TCP/UDP/TLS, static IP, high perf), CLB (legacy).

---

Q28. Sticky sessions with ALB?
Answer:
- Enable target group stickiness via cookies; consider trade‑offs with scaling.

---

Q29. Elastic Beanstalk vs App Runner?
Answer:
- EB: PaaS for web apps (EC2 under the hood). App Runner: container/app service with zero infra mgmt and auto HTTPS/scale.

---

Q30. Lambda basics?
Answer:
- Serverless compute; runs code on events; billed by duration & memory (ms). Concurrency, cold starts, and IAM perms matter.

---

Q31. Lambda cold start mitigation?
Answer:
- Provisioned Concurrency, keeping package lean, using ARM/Graviton, warming strategies (with care).

---

Q32. Lambda in VPC?
Answer:
- Attaches ENIs into your subnets to reach private resources; ensure NAT/Endpoints for internet/S3; watch ENI limits.

---

Q33. Step Functions Standard vs Express?
Answer:
- Standard: long‑running, durable, exactly‑once orchestration. Express: high‑throughput, short‑duration, at‑least‑once (cheaper).

---

Q34. Containers: ECS vs EKS vs Fargate?
Answer:
- ECS (AWS native), EKS (Kubernetes), Fargate (serverless compute for ECS/EKS tasks/pods).

---

Q35. ECS Service vs Task?
Answer:
- **Task** = running container(s) from a task definition. **Service** maintains desired tasks, integrates with LB/autoscaling.

---

Q36. EKS IAM Roles for Service Accounts (IRSA)?
Answer:
- Map Kubernetes service accounts to IAM roles via OIDC; grants pod‑level AWS permissions.

---

Q37. ECR?
Answer:
- Elastic Container Registry for storing Docker images; supports scanning, lifecycle policies, replication.

---

Q38. Batch processing options?
Answer:
- AWS Batch, Lambda (for short tasks), Step Functions orchestration, EMR/Spark, Glue Jobs.

---

Q39. Spot best practices?
Answer:
- Use multiple instance types/AZs, capacity‑optimized allocation, handle interruptions with notices & checkpointing.

---

Q40. SSM Agent & Session Manager?
Answer:
- Manage EC2/On‑prem instances without SSH; port forwarding, shell, run commands via IAM—no inbound ports needed.

---

## Storage & CDN

Q41. S3 storage classes?
Answer:
- Standard, Intelligent‑Tiering, Standard‑IA, One Zone‑IA, Glacier Instant/Flexible/Deep Archive. Choose based on access patterns & retrieval times.

---

Q42. S3 consistency model?
Answer:
- Strong read‑after‑write for PUTs of new objects and for overwrite/deletes (now strongly consistent globally).

---

Q43. S3 encryption options?
Answer:
- SSE‑S3 (AES‑256), SSE‑KMS (KMS CMK), SSE‑C (customer‑provided key), or client‑side encryption.

---

Q44. S3 presigned URL?
Answer:
- Temporary signed URL to upload/download without exposing credentials.

---

Q45. S3 multipart upload?
Answer:
- Upload large objects in parts; enables parallelism and resume on failure.

---

Q46. S3 lifecycle policies?
Answer:
- Transition objects between classes and expire/delete after rules/time.

---

Q47. S3 event notifications?
Answer:
- Trigger SNS/SQS/Lambda on object events (PUT, DELETE).

---

Q48. S3 object lock & versioning?
Answer:
- WORM compliance with legal/retention holds; versioning protects against deletes/overwrites.

---

Q49. EFS vs FSx vs EBS?
Answer:
- EFS: NFS for Linux, scalable, multi‑AZ. FSx: managed shared file systems (Windows, Lustre, NetApp ONTAP). EBS: single‑instance block storage.

---

Q50. CloudFront basics?
Answer:
- CDN caching content at edge; supports S3/HTTP origins, signed URLs/cookies, origin shield, Lambda@Edge/CloudFront Functions.

---

## Databases & Analytics

Q51. RDS vs Aurora?
Answer:
- RDS manages engines (MySQL, Postgres, etc.). Aurora is AWS‑built, compatible with MySQL/Postgres, higher performance/availability with 6‑way storage replication.

---

Q52. RDS read replica vs Multi‑AZ?
Answer:
- Read replica = scale reads; async. Multi‑AZ = HA with synchronous standby for failover (not for scaling).

---

Q53. Aurora Serverless v2?
Answer:
- On‑demand autoscaling capacity (ACUs). Good for variable workloads.

---

Q54. RDS Proxy?
Answer:
- Connection pooling for RDS/Aurora; reduces connection storm from Lambda/web apps.

---

Q55. DynamoDB core concepts?
Answer:
- Partition key (and optional sort key), items, partitions, WCU/RCU capacity, GSIs/LSIs, Streams, TTL.

---

Q56. DynamoDB consistency?
Answer:
- Eventually consistent reads by default; optional strongly consistent reads in single region; transactions supported.

---

Q57. DynamoDB GSIs vs LSIs?
Answer:
- GSI: separate partition key (and optional sort key), different throughput; LSI: same partition key, different sort key, limited to table creation.

---

Q58. DynamoDB DAX?
Answer:
- In‑memory cache to reduce read latency (microseconds).

---

Q59. DynamoDB Streams use cases?
Answer:
- Change data capture: trigger Lambda, replicate, audit, materialized views.

---

Q60. Athena & Glue?
Answer:
- Athena: serverless SQL over S3 using Glue Data Catalog. Glue: ETL, crawlers, Data Catalog, jobs, and workflows.

---

Q61. Redshift vs EMR vs OpenSearch?
Answer:
- Redshift: data warehouse (SQL/MPP). EMR: big data (Spark/Hadoop). OpenSearch: search/log analytics.

---

Q62. Kinesis vs MSK?
Answer:
- Kinesis (managed data streaming), MSK (managed Apache Kafka). Choose based on ecosystem and features required.

---

Q63. Lake Formation?
Answer:
- Centralized security/governance for data lakes on S3 + Glue; fine‑grained table/column access control.

---

Q64. S3 Select / Glacier Select?
Answer:
- Retrieve subsets of object data with SQL—cost/perf optimization.

---

Q65. Database migration options?
Answer:
- DMS for heterogeneous migration/replication; SCT for schema conversion.

---

## Messaging & Integration

Q66. SNS vs SQS vs EventBridge?
Answer:
- SNS: pub/sub fan‑out. SQS: decoupling queue (standard/fifo). EventBridge: event bus with routing rules/targets across SaaS/AWS services.

---

Q67. SQS Standard vs FIFO?
Answer:
- Standard: at‑least‑once, best‑effort order, high throughput. FIFO: exactly‑once processing and ordered within message groups (lower throughput).

---

Q68. Dead‑letter queues (DLQ)?
Answer:
- Store failed messages for later inspection/retry; configure redrive policy.

---

Q69. API Gateway REST vs HTTP vs WebSocket?
Answer:
- REST: features (transformations, authorizers, caching). HTTP: lightweight, cheaper. WebSocket: bidirectional. All integrate with Lambda/ALB/services.

---

Q70. Cognito basics?
Answer:
- User Pools (auth users), Identity Pools (federated identities for AWS creds). Supports hosted UI, MFA, SRP flows.

---

Q71. AppSync?
Answer:
- Managed GraphQL with resolvers to DynamoDB/Lambda/HTTP; supports real‑time subscriptions and caching.

---

Q72. Step Functions + EventBridge pattern?
Answer:
- Orchestrate long‑running workflows, trigger via events, fan‑out to services, and handle retries/backoff with JSON states.

---

Q73. S3 → Lambda → DynamoDB pipeline?
Answer:
- S3 event triggers Lambda to process file and write results to DynamoDB; use DLQ for failures and concurrency controls.

---

Q74. Parameter Store vs Secrets Manager?
Answer:
- Both store config/secrets. Secrets Manager adds rotation and rich integrations (databases). Parameter Store has free standard params and hierarchies.

---

Q75. KMS basics?
Answer:
- Managed keys (SSE‑KMS) for encryption; CMKs (KMS keys) with key policies & grants; envelope encryption via data keys.

---

## Security, Monitoring, & Governance

Q76. CloudTrail vs CloudWatch vs Config?
Answer:
- CloudTrail: API audit logs. CloudWatch: metrics/logs/alarms. Config: resource config history & compliance rules.

---

Q77. GuardDuty, Security Hub, Inspector, Macie?
Answer:
- GuardDuty: threat detection. Security Hub: findings aggregation/standards. Inspector: vuln scanning. Macie: PII discovery in S3.

---

Q78. WAF & Shield?
Answer:
- WAF: layer‑7 rule engine for ALB/API Gateway/CloudFront. Shield: DDoS protection (Standard/Advanced).

---

Q79. KMS key policy vs IAM policy?
Answer:
- KMS key policy is authoritative for key access; IAM policies must be granted via key policy or grants.

---

Q80. S3 Block Public Access?
Answer:
- Account/bucket setting to block ACL/policy public grants; recommended default on.

---

Q81. Encrypt everywhere pattern?
Answer:
- At rest (SSE‑KMS/EBS/EFS/FSx/RDS), in transit (TLS), and in use where possible; manage keys with KMS & rotation.

---

Q82. AWS Backup?
Answer:
- Centralized backup policies for EBS, RDS, DynamoDB, EFS, FSx; vaults with cross‑region copy, backup plans, and legal holds.

---

Q83. CloudWatch Logs Insights example?
Answer:
```sql
fields @timestamp, @message
| filter @message like /ERROR/
| sort @timestamp desc
| limit 20
```

---

Q84. X‑Ray?
Answer:
- Distributed tracing for apps (Lambda/EC2/ECS), visualize service maps, analyze latency and cold starts.

---

Q85. Config rules example use?
Answer:
- Ensure S3 buckets are private, EBS volumes encrypted, required tags exist; remediate via SSM Automation.

---

## DevOps & IaC

Q86. CloudFormation vs CDK vs SAM?
Answer:
- CFN: declarative YAML/JSON. CDK: code‑first that synthesizes to CFN. SAM: CFN extension focused on serverless.

---

Q87. StackSets?
Answer:
- Deploy CloudFormation stacks across multiple accounts/regions from a central admin account.

---

Q88. Drift detection?
Answer:
- Detect changes to resources outside IaC; keep stacks authoritative.

---

Q89. CodePipeline / CodeBuild / CodeDeploy?
Answer:
- Pipeline orchestrates CI/CD; Build compiles/tests; Deploy supports EC2/ASG, Lambda, ECS with blue/green or canary.

---

Q90. Blue/Green vs Canary?
Answer:
- Blue/Green swaps traffic between two environments. Canary shifts a small percentage and ramps up if healthy.

---

Q91. AMI baking?
Answer:
- Prebuild images (Packer/EC2 Image Builder) with dependencies for faster/consistent deploys.

---

Q92. Parameterize stacks securely?
Answer:
- Use SSM Parameter Store/Secrets Manager references; avoid hardcoding secrets in templates/environment.

---

Q93. Rollbacks & failure handling?
Answer:
- CFN automatic rollback on failure; retain data resources as needed; use change sets to preview.

---

Q94. CI for serverless with SAM?
Answer:
- `sam build`, `sam deploy --guided`, use stages per env, `sam local` for testing, and SAM policy templates for least privilege.

---

Q95. IaC best practices?
Answer:
- Modularity, versioning, tagging, least privilege, automated tests (cfn‑nag, checkov), and drift detection in CI.

---

## Cost Management

Q96. Trusted Advisor vs Compute Optimizer?
Answer:
- TA provides best‑practice checks for cost/security/perf. Compute Optimizer gives rightsizing/savings plan recommendations.

---

Q97. Cost Explorer & Budgets?
Answer:
- Analyze spend with filters/forecasts; set budgets and alerts on cost/usage/RI/SP coverage.

---

Q98. Savings Plans vs Reserved Instances?
Answer:
- Both commit to usage for discount. SPs are more flexible (instance family/region/OS with Compute SP). RIs apply to specific instance attributes.

---

Q99. Spot capacity rebalancing?
Answer:
- Receive interruption/rebalance recommendations to move workloads preemptively; combine with ASG warm pools.

---

Q100. S3 cost tips?
Answer:
- Lifecycle to IA/Glacier, Intelligent‑Tiering for unknown patterns, compress data, use S3 Select, and avoid small object proliferation where possible.

---

## Practical Snippets & CLI

Q101. Example S3 bucket policy (deny public).
Answer:
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Deny",
    "Principal": "*",
    "Action": "s3:*",
    "Resource": ["arn:aws:s3:::my-bucket","arn:aws:s3:::my-bucket/*"],
    "Condition": { "Bool": { "aws:SecureTransport": "false" } }
  }]
}
```

---

Q102. IAM least privilege policy (S3 read‑only prefix).
Answer:
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["s3:GetObject","s3:ListBucket"],
    "Resource": [
      "arn:aws:s3:::my-bucket",
      "arn:aws:s3:::my-bucket/app/*"
    ],
    "Condition": { "StringLike": { "s3:prefix": ["app/*"] } }
  }]
}
```

---

Q103. AWS CLI configure and profile usage.
Answer:
```bash
aws configure --profile prod
aws s3 ls --profile prod
```

---

Q104. Assume role with CLI.
Answer:
```bash
aws sts assume-role --role-arn arn:aws:iam::123456789012:role/Admin --role-session-name me
```

---

Q105. CloudWatch metric alarm (CLI outline).
Answer:
```bash
aws cloudwatch put-metric-alarm   --alarm-name "HighCPU"   --metric-name CPUUtilization   --namespace AWS/EC2 --statistic Average --period 60   --threshold 80 --comparison-operator GreaterThanThreshold   --dimensions Name=InstanceId,Value=i-123   --evaluation-periods 3 --alarm-actions arn:aws:sns:...
```

---

Q106. Create VPC with two subnets (CFN outline).
Answer:
```yaml
Resources:
  VPC:
    Type: AWS::EC2::VPC
    Properties: { CidrBlock: 10.0.0.0/16 }
  SubnetA:
    Type: AWS::EC2::Subnet
    Properties: { VpcId: !Ref VPC, CidrBlock: 10.0.1.0/24, AvailabilityZone: !Select [0, !GetAZs ""] }
  SubnetB:
    Type: AWS::EC2::Subnet
    Properties: { VpcId: !Ref VPC, CidrBlock: 10.0.2.0/24, AvailabilityZone: !Select [1, !GetAZs ""] }
```

---

Q107. S3 static website hosting steps?
Answer:
- Enable static website hosting, upload content, set public read (via OAC/CloudFront preferred), or use CloudFront with OAI/OAC for security.

---

Q108. ALB target group health check tuning?
Answer:
- Configure path, healthy/unhealthy thresholds, interval/timeout; use 200 OK responses and lightweight endpoints.

---

Q109. DynamoDB GSI creation (CLI).
Answer:
```bash
aws dynamodb update-table   --table-name Orders   --attribute-definitions AttributeName=status,AttributeType=S   --global-secondary-index-updates   '[{"Create":{"IndexName":"status-index","KeySchema":[{"AttributeName":"status","KeyType":"HASH"}],"Projection":{"ProjectionType":"ALL"},"ProvisionedThroughput":{"ReadCapacityUnits":5,"WriteCapacityUnits":5}}}]'
```

---

Q110. Lambda memory vs CPU?
Answer:
- CPU scales with memory; more memory = more CPU and network throughput; find sweet spot via profiling.

---

Q111. API Gateway throttling & caching?
Answer:
- Account and stage throttling limits; per‑method settings; enable cache for GETs; use WAF for protection.

---

Q112. RDS snapshot & PITR?
Answer:
- Automated backups allow PITR; manual snapshots for long‑term; copy snapshots across regions for DR.

---

Q113. Cross‑account S3 access?
Answer:
- Use bucket policy granting the other account’s role, or S3 Access Points; prefer role assumption + resource policies.

---

Q114. VPC Reachability Analyzer?
Answer:
- Tool to analyze network paths and pinpoint why a source can’t reach a destination (SG/NACL/route/ACL analysis).

---

Q115. SSM Parameter Store hierarchy & versioning?
Answer:
- Path‑based names (`/app/prod/db/password`), versions, labels; use permissions per path with IAM.

---

Q116. EventBridge vs CloudWatch Events?
Answer:
- EventBridge is the evolution with SaaS/event bus integrations, schema registry, and more routing features.

---

Q117. CloudFront signed URL vs signed cookie?
Answer:
- Signed URL for individual files; signed cookie for many paths under a domain.

---

Q118. ElastiCache: Redis vs Memcached?
Answer:
- Redis: persistence, replication, pub/sub, clustering. Memcached: simple, multi‑threaded, sharding at client side.

---

Q119. DR strategies on AWS?
Answer:
- Backup & Restore, Pilot Light, Warm Standby, Multi‑Site Active/Active—choose by RPO/RTO and cost.

---

Q120. Tagging strategy?
Answer:
- Standardize keys (Owner, Env, CostCenter, App), enforce with Tag Policies/Config, and drive cost allocation & governance.

---
