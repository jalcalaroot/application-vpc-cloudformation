# Four-Tier Application VPC (CloudFormation)

CloudFormation template that builds a three-AZ VPC split into four subnet tiers (public, compute, data, transit), with NACLs, gateway/interface VPC endpoints and VPC Flow Logs to CloudWatch.

> **Status:** legacy reference template (2026), not actively maintained. Review and update before deploying.

## Architecture

Template: `application-vpc-latest.yml`

- VPC with DNS support/hostnames and an Internet Gateway
- 12 subnets across 3 AZs: Public (`/25`, auto-assign public IP), Compute (`/23`), Data (`/23`), Transit (`/25`)
- One route table per tier; only the public route table has a `0.0.0.0/0` route (to the IGW). **No NAT gateway** is created, so compute/data/transit subnets have no internet egress
- Two NACLs (public and private): allow all in/out, but deny inbound TCP 22 and 3389 from `0.0.0.0/0`
- Gateway endpoints for S3 and DynamoDB (public, compute and data route tables)
- Interface endpoints for SSM, SSM Messages and API Gateway (`execute-api`) in the compute subnets, with a security group allowing TCP 443
- VPC Flow Logs (ALL traffic, 60s aggregation) to a CloudWatch Logs group, with an IAM role for delivery
- Outputs/exports: VPC ID and CIDR, subnet lists per tier, route tables, NACLs, default SG, log group

```
            IGW
             |
 [Public A|B|C] --> public RT (0.0.0.0/0 -> IGW)
 [Compute A|B|C]  --> compute RT (local + S3/DynamoDB endpoints) + SSM/API GW endpoints
 [Data A|B|C]     --> data RT (local + S3/DynamoDB endpoints)
 [Transit A|B|C]  --> transit RT (local only)
```

## Parameters

| Name | Purpose | Default |
|------|---------|---------|
| `VPCCIDR` | VPC CIDR block | `10.120.32.0/20` |
| `Subnet{A,B,C}ComputeCidrBlock` | Compute subnet CIDRs | `10.120.46.0/23`, `.44.0/23`, `.42.0/23` |
| `Subnet{A,B,C}DataCidrBlock` | Data subnet CIDRs | `10.120.40.0/23`, `.38.0/23`, `.36.0/23` |
| `Subnet{A,B,C}PublicCidrBlock` | Public subnet CIDRs | `10.120.35.128/25`, `.35.0/25`, `.34.128/25` |
| `Subnet{A,B,C}TransitCidrBlock` | Transit subnet CIDRs | `10.120.34.0/25`, `.33.128/25`, `.33.0/25` |
| `VpcName` | Name/tenant prefix used in tags, exports and IAM role name | (required) |
| `LogRetention` | Flow log retention in days | `30` |

## Deploy

```bash
aws cloudformation deploy \
  --stack-name <STACK_NAME> \
  --template-file application-vpc-latest.yml \
  --parameter-overrides VpcName=<VPC_NAME> \
  --capabilities CAPABILITY_NAMED_IAM
```

`CAPABILITY_NAMED_IAM` is required because the flow log role has a fixed `RoleName`. Exports are named after `VpcName`, so it must be unique per region.

## Security notes

- The VPC endpoint security group allows TCP 443 from `0.0.0.0/0` (reachable only from inside the VPC, but consider limiting it to the VPC CIDR).
- NACLs are otherwise allow-all in both directions; only inbound SSH/RDP is denied.
- The flow log role policy uses `Resource: '*'` (and lists `logs:CreateLogStream` twice); scope it to the log group.
- The log group is not encrypted with a customer-managed KMS key.

## Cleanup

```bash
aws cloudformation delete-stack --stack-name <STACK_NAME>
```

Stacks that import this stack's exports must be deleted first. The flow log group is deleted with the stack.

## License

MIT — see [LICENSE](LICENSE).
