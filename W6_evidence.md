# W6 Evidence Pack - GreenCart

## 1. Cover

| Field | Value |
| --- | --- |
| Project | GreenCart |
| Week | W6 - Cost, Observability, and Self-Healing Security |
| Group ID | `G2` |
| Owner | `huynhbahuan@gmail.com` |

## 2. Redeployed Architecture Summary

GreenCart is an e-commerce grocery application with a React/Vite frontend and an Express/MongoDB backend. For W6, the frontend is redeployed as static files on S3 and served through CloudFront. The backend runs on EC2 instances in private subnets behind an Application Load Balancer. The backend reads runtime configuration and secrets from AWS Systems Manager Parameter Store instead of a local `.env` file.

The W6 operational surface focuses on cost visibility, automated cost control, CloudWatch observability, and a self-healing security guard. MongoDB Atlas, Cloudinary, and Stripe remain external managed services. GreenCart uses AWS-native controls around the redeployed AWS stack: tags, Cost Explorer, Budgets, Lambda automation, EventBridge, CloudWatch, CloudTrail, S3 Block Public Access, and Security Groups.

| Layer | Current Design |
| --- | --- |
| Frontend | S3 static hosting behind CloudFront |
| Runtime frontend config | `public/config.js`, allowing backend URL updates without rebuilding React |
| Backend | Node.js/Express API on EC2 private subnet, port `4000` |
| Backend scaling | Auto Scaling Group with Launch Template and AMI-based deployment |
| Load balancing | Public ALB forwarding to Target Group on `/health` and port `4000` |
| Secrets | SSM Parameter Store path `/greencart/dev` |
| Database | MongoDB Atlas, reached outbound from backend through NAT Gateway |
| Media/payment | Cloudinary and Stripe |
| Observability | CloudWatch custom metrics, CloudWatch Agent logs, alarms, Logs Insights |
| Cost control | Cost Guard Lambda, EventBridge daily schedule, Budget/SNS path |
| Security self-healing | Security Guard Lambda revoking public SSH/RDP ingress |

![alt text](architecture_diagram.png)

### Cost Gate

W6 has a hard cost ceiling of **USD 150**. This evidence pack uses AWS Budgets, Cost Explorer, resource tags, and automated stop/remediation controls to keep the account under that cap.

![alt text](image.png)

---

## 3. MH-COST-V - Cost Visibility & Attribution

### 3.1 Tagging Strategy

GreenCart uses four required cost allocation tags on every billable resource redeployed for W6: `Owner`, `Environment`, `CostCenter`, and `Application`. Values are standardized as `Environment=dev` and `Application=GreenCart` to avoid case-sensitive mismatches in Cost Explorer. Compute resources that must remain online use `keep=true` so the Cost Guard Lambda does not stop production demo infrastructure. Temporary EC2 resources used for cost-control testing intentionally omit `keep=true` so the automated guard can stop them during the demo.

Billable resources covered by this strategy include S3, CloudFront, NAT Gateway, Elastic IP, EC2, EBS volumes, AMI snapshots, ALB, ASG-launched instances, Lambda functions, CloudWatch logs/alarms, EventBridge schedules, and SNS topics. Non-billable governance resources such as VPC, subnets, security groups, IAM roles, and SSM parameters are tagged when supported for audit consistency but are not the main Cost Explorer attribution target.

Allowed tag values:

| Tag key | Allowed value |
| --- | --- |
| `Owner` | `huynhbahuan@gmail.com` |
| `Environment` | `dev` |
| `CostCenter` | `G2` |
| `Application` | `GreenCart` |
| `keep` | `true` for resources that must not be stopped by Cost Guard |

### 3.2 Tagged Billable Resources

| Resource type | GreenCart resource | Required evidence |
| --- | --- | --- |
| S3 | Frontend bucket | Tags with all four required keys |
| CloudFront | `d1e83zzsdbff9g.cloudfront.net` distribution | Tags if supported by console |
| NAT Gateway | GreenCart NAT gateway | Tags with all four required keys |
| Elastic IP | NAT Gateway EIP | Tags with all four required keys |
| EC2 | Backend instance or ASG-launched instance | Four tags + `keep=true` |
| EBS | Backend root volume | Four tags + `keep=true` |
| AMI/Snapshot | Backend AMI and EBS snapshot | Four tags |
| ALB | Backend Application Load Balancer | Four tags |
| ASG | `greencart-backend-asg` | Four tags + `keep=true`, propagated |
| Lambda | `greencart-cost-guard`, `greencart-sg-self-heal` | Four tags |
| EventBridge | Cost/security schedules/rules | Four tags if supported |
| SNS | `greencart-budget-alerts` | Four tags |
| CloudWatch | Log groups/alarms/dashboard | Four tags if supported |

`Application`.
![alt text](image-1.png)
![alt text](image-2.png)
![alt text](image-3.png)


### 3.3 Cost Allocation Tags Activated

The following user-defined cost allocation tags are activated in the Billing console:

| Tag key | Status |
| --- | --- |
| `Owner` | `Active` |
| `Environment` | `Active` |
| `CostCenter` | `Active` |
| `Application` | `Active` |
| `keep` | `Active` if available |

![alt text](image-4.png)

### 3.4 Cost Monitoring Tool

Configured tool: **AWS Budgets**

| Setting | Value |
| --- | --- |
| Budget name | `greencart-w6-150-budget` |
| Budget type | Cost budget |
| Period | Monthly |
| Amount | USD 150 |
| Alerts | 80% actual, 100% forecasted |
| Notification path | Email and/or SNS topic `greencart-budget-alerts` |

![alt text](image-5.png)

### 3.5 Baseline Cost Breakdown

Cost Explorer configuration:

| Setting | Value |
| --- | --- |
| Date range | Month-to-date or Last 7 days |
| Granularity | Daily |
| Group by | Service |
| Filter | `Tag: Application = GreenCart` or `Tag: CostCenter = G2` |

If tag filters are not yet visible, the team captured active cost allocation tags and an account-level Service breakdown. AWS billing/tag data can lag 8-24 hours.

![alt text](image.png)

For GreenCart W6, the current total AWS cost is USD 1.37 across 5 AWS services. Based on Cost Explorer, the main cost contributors are EC2-Other and Elastic Load Balancing (ALB), while S3, CloudFront, and EC2 Instances account for only a small portion of the overall spend.

At the time of observation, no significant NAT Gateway charges were recorded. The Application Load Balancer contributes to the cost because it continuously routes traffic to the backend Auto Scaling Group. EC2-related costs are primarily associated with storage, networking, and supporting infrastructure rather than compute usage itself.

To remain within the USD 150 budget cap, the team keeps the Auto Scaling Group at a minimal desired capacity, uses cost-effective gp3 EBS volumes, removes unused resources, and continuously monitors spending through AWS Budgets and Cost Explorer.

MH-COST-V status: Complete.

---

## 4. MH-COST-A - Cost Control & Action

### 4.1 Automated Cost Guard Lambda

GreenCart uses a Lambda function named `greencart-cost-guard`. The function scans running EC2 instances and stops GreenCart EC2 resources that are missing `keep=true`. This project does not use RDS, so the Cost Guard is intentionally EC2-only.

Repository files:

| File | Purpose |
| --- | --- |
| `aws/cost-guard/lambda_function.py` | Lambda implementation |
| `aws/cost-guard/iam-policy-ec2-only.json` | Least-privilege IAM policy |

Lambda environment variables:

| Key | Value |
| --- | --- |
| `APPLICATION_TAG_KEY` | `Application` |
| `APPLICATION_TAG_VALUE` | `GreenCart` |
| `KEEP_TAG_KEY` | `keep` |
| `KEEP_TAG_VALUE` | `true` |

![alt text](image-6.png)

### 4.2 Least-Privilege IAM Role

IAM role: `greencart-cost-guard-role`

Required permissions:

- `ec2:DescribeInstances`
- `ec2:StopInstances`
- CloudWatch Logs write permissions

![alt text](image-7.png)

### 4.3 Daily EventBridge Schedule

Schedule name: `greencart-cost-guard-daily`

| Setting | Value |
| --- | --- |
| Pattern | Daily cron |
| Timezone | `Asia/Ho_Chi_Minh` if available, otherwise UTC equivalent |
| Target | Lambda `greencart-cost-guard` |
| Payload | `{"source":"eventbridge-scheduler","reason":"daily-cost-guard"}` |

![alt text](image-8.png)
![alt text](image-9.png)

### 4.4 Demonstrated Stop Action

Demo target: EC2 instance with:

| Tag | Value |
| --- | --- |
| `Application` | `GreenCart` |
| `Owner` | `huynhbahuan@gmail.com` |
| `Environment` | `dev` |
| `CostCenter` | `G2` |
| `keep` | intentionally missing |

Expected result:

```text
Before: EC2 instance state = running
Lambda runs
After: EC2 instance state = stopped
CloudTrail shows StopInstances by greencart-cost-guard-role
```

![alt text](image-10.png)

![alt text](image-11.png)

![alt text](image-12.png)

![alt text](image-13.png)
![alt text](image-14.png)

### 4.5 Budget -> SNS -> Lambda Path

AWS Budget: `greencart-w6-150-budget`  
SNS topic: `greencart-budget-alerts`  
Lambda subscription: `greencart-cost-guard`

My also demonstrates the cost-driven path by publishing a manual test message to the SNS topic. Because AWS Budgets and Cost Explorer cost data can lag, the manual SNS publish proves the wiring inside the W6 demo window.

![alt text](image-15.png)
![alt text](image-17.png)
![alt text](image-16.png)


### 4.6 Cost Data Latency ADR

### ADR - Budget Trigger Latency

AWS Budgets and Cost Explorer cost data can lag approximately 8-24 hours. Because this W6 account is short-lived, the real budget threshold may not fire during the demo window. GreenCart therefore uses a daily EventBridge Scheduler to invoke the Cost Guard Lambda for immediate cleanup, and the Budgets -> SNS -> Lambda path is tested with a manual SNS publish. In production, both paths are kept: scheduled enforcement for predictable cleanup and Budgets for spend-threshold escalation.

MH-COST-A status: `Complete`

---

## 5. MH-OBS - CloudWatch Observability

### 5.1 Application Custom Metrics

GreenCart publishes application-layer custom metrics through the AWS CloudWatch `PutMetricData` API from the backend.

Namespace:

```text
GreenCart/Operations
```

Custom metrics:

| Metric | Meaning |
| --- | --- |
| `ApiLatencyMs` | Express request latency |
| `Api5xxCount` | Backend 5xx error count |
| `MongoQueryLatencyMs` | MongoDB product list query latency |
| `OrderPlacedCount` | COD orders created |
| `OrderPlacementLatencyMs` | COD order placement latency |

Code reference:

```text
server/configs/cloudwatch.js
server/server.js
server/controllers/productController.js
server/controllers/orderController.js
```

PutMetricData snippet from the application:

```js
await cloudWatchClient.send(
  new PutMetricDataCommand({
    Namespace: namespace,
    MetricData: [
      {
        MetricName: metricName,
        Unit: unit,
        Value: metricValue,
        Timestamp: new Date(),
        Dimensions: metricDimensions,
      },
    ],
  })
);
```

![alt text](image-18.png)
![alt text](image-19.png)

### 5.2 CloudWatch Dashboard

Dashboard name:

```text
greencart-observability-dashboard
```

Required widgets:

| Widget | Metric type | Metric |
| --- | --- | --- |
| Custom app metric | Custom | `MongoQueryLatencyMs` or `ApiLatencyMs` |
| Infrastructure metric 1 | Standard | ALB `TargetResponseTime` or `RequestCount` |
| Infrastructure metric 2 | Standard | EC2 `CPUUtilization` or CWAgent `mem_used_percent` |

![alt text](image-20.png)

### 5.3 CloudWatch Alarm

Alarm name:

```text
greencart-backend-cpu-high
```

Example configuration:

| Setting | Value |
| --- | --- |
| Metric | EC2 `CPUUtilization` |
| Statistic | Average |
| Period | 5 minutes |
| Threshold | Greater than 80 |
| Datapoints | 1 out of 1 |
| Missing data | Treat missing data as not breaching |
| Action | SNS topic `greencart-ops-alerts` |
| Required state | `OK` or `ALARM`, not `INSUFFICIENT_DATA` |

![alt text](image-21.png)

### 5.4 Logs Insights Saved Query

Log group:

```text
/greencart/backend/app
```

Saved query name:

```text
W6-GreenCart-API
```

Query:

```sql
fields @timestamp, @message
| sort @timestamp desc
| limit 20
```

![alt text](image-22.png)

### 5.5 CloudWatch Agent

CloudWatch Agent runs on the backend EC2 instance to send PM2 logs and host metrics.

Expected log group:

```text
/greencart/backend/app
```

Expected host metric:

```text
CWAgent mem_used_percent
```

![alt text](image-23.png)

MH-OBS status: `Complete`

---

## 6. MH-SEC - Self-Healing Security Guard

### 6.1 Security Guard Lambda

GreenCart uses a Lambda function named `greencart-sg-self-heal`. It detects public administrative ingress on the backend security group and automatically removes the unsafe rule.

Repository files:

| File | Purpose |
| --- | --- |
| `aws/security-guard/lambda_function.py` | Lambda implementation |
| `aws/security-guard/iam-policy.json` | Least-privilege IAM policy |

Lambda environment variables:

| Key | Value |
| --- | --- |
| `APPLICATION_TAG_KEY` | `Application` |
| `APPLICATION_TAG_VALUE` | `GreenCart` |
| `SECURITY_GROUP_IDS` | `<backend-sg-id>` |
| `BLOCKED_PORTS` | `22,3389` |
| `BLOCKED_CIDRS` | `0.0.0.0/0,::/0` |

![alt text](image-24.png)

### 6.2 Least-Privilege IAM Role

IAM role: `greencart-sg-self-heal-role`

Required permissions:

- `ec2:DescribeSecurityGroups`
- `ec2:DescribeSecurityGroupRules`
- `ec2:RevokeSecurityGroupIngress`
- CloudWatch Logs write permissions

![alt text](image-25.png)

### 6.3 EventBridge Trigger

Rule name:

```text
greencart-sg-self-heal-rule
```

Event pattern:

```json
{
  "source": ["aws.ec2"],
  "detail-type": ["AWS API Call via CloudTrail"],
  "detail": {
    "eventSource": ["ec2.amazonaws.com"],
    "eventName": ["AuthorizeSecurityGroupIngress"]
  }
}
```

Target:

```text
Lambda greencart-sg-self-heal
```

![alt text](image-26.png)
![alt text](image-27.png)

### 6.4 Demonstrated Detect -> Fix Loop

Misconfiguration created for demo:

```text
Backend security group allows SSH TCP 22 from 0.0.0.0/0
```

Expected self-healing result:

```text
Lambda detects the unsafe rule and calls RevokeSecurityGroupIngress.
The public SSH rule is removed automatically.
```

![alt text](image-31.png)

![alt text](image-32.png)

![alt text](image-33.png)


![alt text](image-34.png)
![alt text](image-35.png)


### 6.5 Security Threat Paragraph

The GreenCart Security Guard remediates accidental public administrative ingress on the backend security group. If TCP 22, 3389 or 4000 is opened to `0.0.0.0/0`, the backend compute layer becomes exposed to internet-wide scanning and credential brute-force attempts. Even though the backend instances are intended to sit in private subnets, leaving public administrative ingress in the security group increases blast radius during future network changes. The Lambda detects the unsafe ingress rule and removes it automatically with `RevokeSecurityGroupIngress`.

### 6.6 Security-Cost Trade-Off Statement

The self-healing guard uses EventBridge and Lambda, which are usage-based and effectively near-zero cost for this W6 workload because it only runs on rare security group change events and optional daily scans. S3 Block Public Access has no additional cost. The small operational cost is justified because the control automatically removes high-risk administrative exposure before it can become a persistent attack path.

MH-SEC status: `Complete`

---

## 7. Project Recap

GreenCart is a grocery e-commerce application with a customer shopping flow, seller/admin management, product catalog, cart, order placement, Cloudinary image storage, Stripe payment integration, and MongoDB Atlas persistence. The W6 redeployment keeps the application domain intact while changing the operational posture from a simple deployment to a cloud-managed workload with cost attribution, automated cost action, observability, and self-healing security remediation.

Key architecture and design decisions carried forward:

- React/Vite frontend is compiled to static assets and served through S3 + CloudFront.
- Runtime frontend backend URL is read from `public/config.js`, avoiding a rebuild when the backend URL changes.
- Backend secrets are moved from `.env` to AWS Systems Manager Parameter Store.
- Backend runs behind an ALB and can be managed through an Auto Scaling Group.
- MongoDB Atlas remains the database to avoid risky W6 migration, while database-layer observability is handled by custom backend metrics such as `MongoQueryLatencyMs`.
- W6 automation uses Lambda + EventBridge patterns for both cost control and security remediation.

![alt text](image-28.png)
![alt text](image-29.png)
![alt text](image-30.png)

---