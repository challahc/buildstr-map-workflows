# AWS Licensing Models Calculator

**Purpose**: Compare BYOL (Bring Your Own License) vs. License Included options for database and OS licensing.

---

## SQL Server Licensing

### License Included (LI) - AWS Provides License

**Pricing included in RDS/EC2 instance cost**

| Edition | Use Case | RDS Premium |
|---------|----------|-------------|
| Express | Dev/test, small apps | Free tier eligible |
| Web | Web workloads | ~15% premium |
| Standard | Business apps | ~30% premium |
| Enterprise | Mission critical | ~50% premium |

**Example: db.m5.xlarge (4 vCPU, 16 GB)**

| Edition | On-Demand Monthly | Notes |
|---------|-------------------|-------|
| SQL Server Express | $[base] | Free edition |
| SQL Server Web | $[base + premium] | Web tier only |
| SQL Server Standard | $[base + premium] | Full features |
| SQL Server Enterprise | $[base + premium] | All features |

**Advantages**:
- No upfront license cost
- Flexible scaling
- AWS manages compliance
- Included in RDS

**Disadvantages**:
- Higher ongoing cost for heavy usage
- Can't use existing licenses
- Vendor lock-in

### BYOL (Bring Your Own License)

**You provide the license, AWS provides infrastructure**

**License Mobility Requirements**:
- Active Software Assurance (SA)
- License Mobility through SA benefit
- Reporting to Microsoft

**SQL Server Core Licensing**:

| Metric | Value |
|--------|-------|
| Minimum cores per instance | 4 cores |
| vCPU to core ratio | 1 vCPU = 1 license core |
| 2-core pack pricing | $[Microsoft price] |

**Calculator**:
```
Annual License Cost = (vCPUs / 2) x 2-core pack price x SA percentage

Example: 8 vCPU instance
= (8 / 2) x $[price] x 1.25 (SA)
= 4 x $[price] = $[total]/year
```

| Instance vCPUs | Core Packs Needed | Annual License | Monthly Effective |
|----------------|-------------------|----------------|-------------------|
| 4 | 2 | $[amt] | $[amt] |
| 8 | 4 | $[amt] | $[amt] |
| 16 | 8 | $[amt] | $[amt] |

**Comparison: 8 vCPU SQL Server Standard**

| Model | Monthly Cost | Annual Cost | Notes |
|-------|--------------|-------------|-------|
| License Included | $[amt] | $[amt] | All-in AWS cost |
| BYOL (new license) | $[instance] + $[license/12] | $[total] | Need to purchase |
| BYOL (existing) | $[instance] + $[SA/12] | $[total] | SA renewal only |

**Break-even**: BYOL better if running > [X] months/year

---

## Oracle Licensing

### License Included (LI)

**Available on RDS for Oracle**

| Edition | Monthly Premium |
|---------|-----------------|
| Standard Edition Two | ~$[premium] per vCPU |
| Enterprise Edition | Not available LI |

### BYOL

**Oracle licensing is complex - consult Oracle licensing specialist**

| Metric | Value |
|--------|-------|
| Processor metric | 2 vCPU = 1 processor license |
| Named User Plus | Min 25 per processor |
| SE2 socket limit | 2 sockets max |

**Dedicated Hosts for Oracle**:
- License by physical socket
- More predictable licensing
- Required for some Oracle features

---

## Windows Server Licensing

### License Included

**Included in EC2 Windows pricing**

| Instance Type | Linux Price | Windows Price | Windows Premium |
|---------------|-------------|---------------|-----------------|
| m5.large | $[amt]/hr | $[amt]/hr | ~$[amt]/hr |
| m5.xlarge | $[amt]/hr | $[amt]/hr | ~$[amt]/hr |

### BYOL (Dedicated Hosts/Instances)

**Requires Dedicated Hosts or Dedicated Instances**

| License Type | Coverage |
|--------------|----------|
| Windows Server Standard | 2 VMs per set of 16 cores |
| Windows Server Datacenter | Unlimited VMs per host |

**Dedicated Host Considerations**:
- Higher base cost ($[amt]/hr for host)
- Can run multiple VMs
- Better for high density workloads

---

## Red Hat Enterprise Linux (RHEL)

### License Included

**Cloud Access program**

| Instance Size | Hourly Premium |
|---------------|----------------|
| Small (< 4 vCPU) | ~$0.06/hr |
| Medium (4-8 vCPU) | ~$0.13/hr |
| Large (> 8 vCPU) | ~$0.13/hr |

### BYOL

**Red Hat Cloud Access**:
- Move existing subscriptions
- No AWS premium
- Red Hat support required

---

## Comparison Calculator

### Input Your Workload

| Parameter | Value |
|-----------|-------|
| Database Engine | [SQL Server/Oracle/MySQL] |
| Edition | [Standard/Enterprise] |
| Instance Type | [e.g., m5.xlarge] |
| vCPUs | [n] |
| Hours/Month | [730 or actual] |
| Existing License? | [Yes/No] |
| Software Assurance? | [Yes/No] |

### Cost Comparison

| Cost Component | License Included | BYOL (New) | BYOL (Existing) |
|----------------|------------------|------------|-----------------|
| EC2/RDS Instance | $[amt]/mo | $[amt]/mo | $[amt]/mo |
| License Cost | Included | $[amt]/mo | $0 (owned) |
| SA/Maintenance | Included | $[amt]/mo | $[amt]/mo |
| **Total Monthly** | **$[amt]** | **$[amt]** | **$[amt]** |
| **Total Annual** | **$[amt]** | **$[amt]** | **$[amt]** |

### Recommendation

**Recommended Model**: [License Included / BYOL]

**Rationale**:
- [Reason 1]
- [Reason 2]
- [Reason 3]

**Break-even Analysis**:
- BYOL better if: [conditions]
- LI better if: [conditions]

---

## Decision Framework

### Choose License Included When:

- [ ] No existing licenses
- [ ] Variable/unpredictable usage
- [ ] Short-term workloads
- [ ] Want AWS to manage compliance
- [ ] Using Reserved Instances for savings

### Choose BYOL When:

- [ ] Have existing licenses with SA
- [ ] High, consistent utilization
- [ ] Long-term commitment
- [ ] Need specific editions (Oracle EE)
- [ ] Using Dedicated Hosts anyway

---

## Important Notes

1. **License Compliance**: BYOL requires careful tracking
2. **Mobility Rights**: Not all licenses have cloud mobility
3. **Audit Risk**: Ensure proper documentation
4. **Hybrid**: Can mix LI and BYOL in same account
5. **Renewals**: Factor in SA/maintenance renewals

---

## References

- [AWS BYOL](https://aws.amazon.com/windows/resources/licensing/)
- [SQL Server Licensing Guide](https://download.microsoft.com/download/...)
- [Oracle Cloud Licensing](https://www.oracle.com/cloud/iaas/pricing/)
- [Red Hat Cloud Access](https://www.redhat.com/en/technologies/cloud-computing/cloud-access)
