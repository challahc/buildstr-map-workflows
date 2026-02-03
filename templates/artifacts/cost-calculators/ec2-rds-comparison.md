# EC2 vs RDS Cost Comparison Calculator

**Purpose**: Compare costs between self-managed databases on EC2 and AWS managed RDS.

---

## When to Use This Calculator

Use this to evaluate:
- SQL Server on EC2 vs. RDS for SQL Server
- MySQL/PostgreSQL on EC2 vs. RDS or Aurora
- Oracle on EC2 vs. RDS for Oracle

---

## Input: Current EC2 Database Costs

### Compute

| Component | Value |
|-----------|-------|
| Instance Type | [e.g., m5.xlarge] |
| vCPU | [n] |
| Memory (GiB) | [n] |
| Monthly On-Demand Price | $[amt] |
| Hours/Month | 730 (24x7) |

**Monthly Compute Cost**: $[amt]

### Storage

| Component | Value |
|-----------|-------|
| EBS Type | [gp3/io2] |
| Size (GB) | [n] |
| IOPS (if io2) | [n] |
| Price per GB/month | $[amt] |
| Price per IOPS/month | $[amt] |

**Monthly Storage Cost**: $[amt]

### Licensing (if applicable)

| License | Model | Annual Cost | Monthly Cost |
|---------|-------|-------------|--------------|
| SQL Server | BYOL/LI | $[amt] | $[amt] |
| Windows Server | Included/BYOL | $[amt] | $[amt] |

**Monthly License Cost**: $[amt]

### Operations

| Task | Hours/Month | Rate | Monthly Cost |
|------|-------------|------|--------------|
| Patching | [n] | $[rate] | $[amt] |
| Backups | [n] | $[rate] | $[amt] |
| Monitoring | [n] | $[rate] | $[amt] |
| HA Management | [n] | $[rate] | $[amt] |

**Monthly Operations Cost**: $[amt]

### EC2 Database Total

| Category | Monthly Cost |
|----------|--------------|
| Compute | $[amt] |
| Storage | $[amt] |
| Licensing | $[amt] |
| Operations | $[amt] |
| **TOTAL** | **$[amt]** |

---

## Input: RDS Database Costs

### Compute

| Component | Value |
|-----------|-------|
| Instance Class | [e.g., db.m5.xlarge] |
| vCPU | [n] |
| Memory (GiB) | [n] |
| Multi-AZ | [Yes/No] |
| Monthly On-Demand Price | $[amt] |

**Monthly Compute Cost**: $[amt]

*Note: Multi-AZ approximately doubles compute cost*

### Storage

| Component | Value |
|-----------|-------|
| Storage Type | [gp3/io1] |
| Size (GB) | [n] |
| Provisioned IOPS | [n] |
| Storage Price/GB | $[amt] |
| IOPS Price | $[amt] |

**Monthly Storage Cost**: $[amt]

### Licensing

| License | Model | Monthly Cost |
|---------|-------|--------------|
| SQL Server | [License Included/BYOL] | $[amt] |

*License Included adds to instance cost*
*BYOL requires existing license*

**Monthly License Cost**: $[amt] (if BYOL, $0 to AWS)

### Backup Storage

| Component | Value |
|-----------|-------|
| Backup Retention | [days] |
| Estimated Backup Size | [GB] |
| Price per GB | $0.095 |

**Monthly Backup Cost**: $[amt]

### Operations

| Task | Hours/Month | Notes |
|------|-------------|-------|
| Patching | 0 | Managed by AWS |
| Backups | 0 | Automated |
| Monitoring | 0 | CloudWatch included |
| HA Management | 0 | Multi-AZ automated |

**Monthly Operations Cost**: $0 (managed service)

### RDS Total

| Category | Monthly Cost |
|----------|--------------|
| Compute | $[amt] |
| Storage | $[amt] |
| Licensing | $[amt] |
| Backup Storage | $[amt] |
| Operations | $0 |
| **TOTAL** | **$[amt]** |

---

## Comparison Summary

| Category | EC2 | RDS | Difference |
|----------|-----|-----|------------|
| Compute | $[amt] | $[amt] | $[+/-] |
| Storage | $[amt] | $[amt] | $[+/-] |
| Licensing | $[amt] | $[amt] | $[+/-] |
| Backup | $[amt] | $[amt] | $[+/-] |
| Operations | $[amt] | $0 | $[+/-] |
| **TOTAL** | **$[amt]** | **$[amt]** | **$[+/-]** |

**Monthly Savings**: $[amt] ([%])
**Annual Savings**: $[amt]

---

## Non-Cost Considerations

### RDS Advantages

| Benefit | Value |
|---------|-------|
| Automated backups | Point-in-time recovery |
| Automated patching | Reduced maintenance |
| Multi-AZ failover | < 60 second failover |
| Read replicas | Easy scaling |
| CloudWatch integration | Built-in monitoring |
| Security | Automated encryption |

### EC2 Advantages

| Benefit | Value |
|---------|-------|
| Full OS access | Custom configurations |
| Instance flexibility | Any instance type |
| Custom HA | Your own HA solution |
| Storage flexibility | Any EBS type |
| Licensing | Full BYOL flexibility |

---

## Reserved Instance / Savings Plan Impact

### EC2

| Term | Upfront | Monthly Effective | Savings vs. On-Demand |
|------|---------|-------------------|----------------------|
| On-Demand | $0 | $[amt] | - |
| 1yr Reserved (No Upfront) | $0 | $[amt] | [%] |
| 1yr Reserved (All Upfront) | $[amt] | $[amt] | [%] |
| 3yr Reserved (All Upfront) | $[amt] | $[amt] | [%] |

### RDS

| Term | Upfront | Monthly Effective | Savings vs. On-Demand |
|------|---------|-------------------|----------------------|
| On-Demand | $0 | $[amt] | - |
| 1yr Reserved (No Upfront) | $0 | $[amt] | [%] |
| 1yr Reserved (All Upfront) | $[amt] | $[amt] | [%] |
| 3yr Reserved (All Upfront) | $[amt] | $[amt] | [%] |

---

## Recommendation

**Recommended Option**: [EC2 / RDS]

**Rationale**:
- [Reason 1]
- [Reason 2]
- [Reason 3]

**Monthly Cost**: $[amt]
**Annual Cost**: $[amt]

---

## References

- [AWS RDS Pricing](https://aws.amazon.com/rds/pricing/)
- [AWS EC2 Pricing](https://aws.amazon.com/ec2/pricing/)
- [AWS Pricing Calculator](https://calculator.aws/)
