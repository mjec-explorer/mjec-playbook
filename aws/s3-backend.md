# Terraform Remote State — S3 + DynamoDB

## Overview

Stores `terraform.tfstate` in S3 instead of locally. Requires manual setup before `terraform init` — the backend must exist before Terraform can use it.

**Components:**
- S3 bucket — stores and versions the state file
- DynamoDB table — prevents concurrent applies from corrupting state
- Encryption + Block Public Access — secures the bucket

---

## Setup

### 1. Create S3 bucket

```bash
aws s3api create-bucket \
  --bucket <your-tfstate-bucket> \
  --region <region> \
  --create-bucket-configuration LocationConstraint=<region>
```

> `LocationConstraint` required for all regions except `us-east-1`

---

### 2. Enable versioning

```bash
aws s3api put-bucket-versioning \
  --bucket <your-tfstate-bucket> \
  --versioning-configuration Status=Enabled
```

---

### 3. Enable encryption

```bash
aws s3api put-bucket-encryption \
  --bucket <your-tfstate-bucket> \
  --server-side-encryption-configuration \
  '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"AES256"}}]}'
```

> `AES256` — AWS-managed key, sufficient for non-production.
> For production use a customer-managed KMS key for full auditability and key revocation.

---

### 4. Block Public Access

```bash
aws s3api put-public-access-block \
  --bucket <your-tfstate-bucket> \
  --public-access-block-configuration \
  "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true"
```

---

### 5. Create DynamoDB lock table

```bash
aws dynamodb create-table \
  --table-name <lock-table> \
  --attribute-definitions AttributeName=LockID,AttributeType=S \
  --key-schema AttributeName=LockID,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST \
  --region <region>
```

---

## Verify

```bash
aws s3api get-bucket-versioning \
  --bucket <your-tfstate-bucket>

aws s3api get-bucket-encryption \
  --bucket <your-tfstate-bucket>

aws s3api get-public-access-block \
  --bucket <your-tfstate-bucket>

aws dynamodb describe-table \
  --table-name <lock-table> \
  --region <region> \
  --query 'Table.TableStatus'
```

---

## backend.tf

```hcl
terraform {
  backend "s3" {
    bucket         = "<your-tfstate-bucket>"
    key            = "devopslab/terraform.tfstate"
    region         = "<region>"
    dynamodb_table = "<lock-table>"
    encrypt        = true
  }
}
```

---

## Troubleshooting

| Error | Cause | Fix |
|-------|-------|-----|
| `NoSuchBucket` | Bucket missing or wrong region | Verify with `aws s3 ls` |
| `LocationConstraint` error | Missing required flag outside `us-east-1` | Add `--create-bucket-configuration LocationConstraint=<region>` |
| `Error acquiring state lock` | Previous apply crashed, lock not released | Run `terraform force-unlock <LOCK_ID>` |

**Find stuck lock:**
```bash
aws dynamodb scan \
  --table-name <lock-table> \
  --region <region>
```

