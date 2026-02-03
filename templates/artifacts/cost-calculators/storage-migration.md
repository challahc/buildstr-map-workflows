# Storage Migration Cost Calculator

**Purpose**: Calculate storage costs for migrating from on-premises or EC2 to various AWS storage services.

---

## Current Storage Inventory

| Storage Type | Size (TB) | IOPS Required | Throughput (MB/s) | Use Case |
|--------------|-----------|---------------|-------------------|----------|
| [Type 1] | [n] | [n] | [n] | [Use case] |
| [Type 2] | [n] | [n] | [n] | [Use case] |
| **Total** | **[n]** | | | |

---

## EBS Volume Options

### General Purpose SSD (gp3)

**Best for**: Boot volumes, dev/test, general workloads

| Specification | Value |
|---------------|-------|
| Baseline IOPS | 3,000 |
| Baseline Throughput | 125 MB/s |
| Max IOPS | 16,000 |
| Max Throughput | 1,000 MB/s |
| Max Size | 16 TB |

**Pricing** (us-east-1):
| Component | Price |
|-----------|-------|
| Storage | $0.08/GB-month |
| Additional IOPS (> 3,000) | $0.005/IOPS-month |
| Additional Throughput (> 125 MB/s) | $0.04/MB/s-month |

**Calculator**:
```
Monthly Cost = (Size GB x $0.08) + ((IOPS - 3000) x $0.005) + ((Throughput - 125) x $0.04)
```

| Volume | Size (GB) | IOPS | Throughput | Monthly Cost |
|--------|-----------|------|------------|--------------|
| [Vol 1] | [n] | [n] | [n] | $[amt] |
| [Vol 2] | [n] | [n] | [n] | $[amt] |

### Provisioned IOPS SSD (io2)

**Best for**: Critical databases, high IOPS requirements

| Specification | Value |
|---------------|-------|
| Max IOPS | 64,000 |
| Max Throughput | 1,000 MB/s |
| Max Size | 16 TB |
| IOPS:GB Ratio | 500:1 |
| Durability | 99.999% |

**Pricing** (us-east-1):
| Component | Price |
|-----------|-------|
| Storage | $0.125/GB-month |
| IOPS | $0.065/IOPS-month |

**Calculator**:
```
Monthly Cost = (Size GB x $0.125) + (IOPS x $0.065)
```

| Volume | Size (GB) | IOPS | Monthly Cost |
|--------|-----------|------|--------------|
| [Vol 1] | [n] | [n] | $[amt] |

### Throughput Optimized HDD (st1)

**Best for**: Big data, data warehouses, log processing

| Specification | Value |
|---------------|-------|
| Throughput | 500 MB/s max |
| IOPS | 500 max |
| Min Size | 125 GB |
| Max Size | 16 TB |

**Pricing**: $0.045/GB-month

### Cold HDD (sc1)

**Best for**: Infrequently accessed data

| Specification | Value |
|---------------|-------|
| Throughput | 250 MB/s max |
| IOPS | 250 max |
| Min Size | 125 GB |
| Max Size | 16 TB |

**Pricing**: $0.015/GB-month

---

## S3 Storage Options

### S3 Standard

**Best for**: Frequently accessed data

| Component | Price |
|-----------|-------|
| Storage | $0.023/GB-month |
| PUT/COPY/POST | $0.005/1000 requests |
| GET/SELECT | $0.0004/1000 requests |
| Data Transfer Out | $0.09/GB (first 10TB) |

### S3 Standard-IA

**Best for**: Infrequent access, but rapid retrieval needed

| Component | Price |
|-----------|-------|
| Storage | $0.0125/GB-month |
| Retrieval | $0.01/GB |
| Min storage duration | 30 days |
| Min object size | 128 KB |

### S3 Glacier Instant Retrieval

**Best for**: Archive with millisecond access

| Component | Price |
|-----------|-------|
| Storage | $0.004/GB-month |
| Retrieval | $0.03/GB |
| Min storage duration | 90 days |

### S3 Glacier Deep Archive

**Best for**: Long-term archive, 12+ hour retrieval OK

| Component | Price |
|-----------|-------|
| Storage | $0.00099/GB-month |
| Retrieval (Standard) | $0.02/GB + 12 hours |
| Min storage duration | 180 days |

### S3 Intelligent-Tiering

**Best for**: Unknown or changing access patterns

| Component | Price |
|-----------|-------|
| Frequent Access | $0.023/GB-month |
| Infrequent Access | $0.0125/GB-month |
| Archive Instant | $0.004/GB-month |
| Monitoring fee | $0.0025/1000 objects |

---

## EFS (Elastic File System)

**Best for**: Shared file storage, Linux workloads

| Storage Class | Price |
|---------------|-------|
| Standard | $0.30/GB-month |
| Standard-IA | $0.016/GB-month |
| One Zone | $0.16/GB-month |
| One Zone-IA | $0.0133/GB-month |

**Throughput Modes**:
- Bursting: Included
- Provisioned: $6.00/MB/s-month

---

## FSx Options

### FSx for Windows File Server

**Best for**: Windows file shares, SMB

| Component | Price |
|-----------|-------|
| SSD Storage | $0.13/GB-month |
| HDD Storage | $0.013/GB-month |
| Throughput | $2.20/MB/s-month |
| Backup | $0.05/GB-month |

### FSx for NetApp ONTAP

**Best for**: Multi-protocol (NFS, SMB, iSCSI)

| Component | Price |
|-----------|-------|
| SSD Primary | $0.125/GB-month |
| Capacity Pool | $0.02/GB-month |

---

## Cost Comparison Template

| Data Type | Current Cost | EBS | S3 | EFS/FSx | Recommended |
|-----------|--------------|-----|----|---------| ------------|
| Database | $[amt] | $[amt] | N/A | N/A | EBS io2 |
| File shares | $[amt] | $[amt] | N/A | $[amt] | FSx |
| Archive | $[amt] | N/A | $[amt] | N/A | S3 Glacier |
| Backups | $[amt] | $[amt] | $[amt] | N/A | S3 |
| **Total** | **$[amt]** | **$[amt]** | **$[amt]** | **$[amt]** | |

---

## Data Transfer Costs

### One-Time Migration

| Transfer Type | Volume | Price | Cost |
|---------------|--------|-------|------|
| AWS DMS | [TB] | $0.00/GB | $0 |
| Snowball | [TB] | $300/device + $0.03/GB | $[amt] |
| Direct Transfer | [TB] | Internet egress | $[amt] |

### Ongoing Transfer

| Direction | Monthly Volume | Price | Monthly Cost |
|-----------|----------------|-------|--------------|
| In to AWS | [TB] | $0.00/GB | $0 |
| Out from AWS | [TB] | $0.09/GB | $[amt] |
| Between AZs | [TB] | $0.01/GB | $[amt] |
| Between Regions | [TB] | $0.02/GB | $[amt] |

---

## Recommendation Summary

| Storage Type | Recommended Service | Size | Monthly Cost | Annual Cost |
|--------------|---------------------|------|--------------|-------------|
| [Type 1] | [Service] | [TB] | $[amt] | $[amt] |
| [Type 2] | [Service] | [TB] | $[amt] | $[amt] |
| **Total** | | **[TB]** | **$[amt]** | **$[amt]** |

**Current Annual Cost**: $[amt]
**Target Annual Cost**: $[amt]
**Annual Savings**: $[amt] ([%])

---

## References

- [EBS Pricing](https://aws.amazon.com/ebs/pricing/)
- [S3 Pricing](https://aws.amazon.com/s3/pricing/)
- [EFS Pricing](https://aws.amazon.com/efs/pricing/)
- [FSx Pricing](https://aws.amazon.com/fsx/pricing/)
