# Tailwind Traders – Azure Application Migration Plan

**Course:** CST 8913 – Cloud Migration  
**Lab:** Week 11 – Application Migration  
**Student:** ____________________  
**Date:** ____________________

---

# Scenario Overview

Tailwind Traders is preparing to migrate a **3-tier on-premises application** to Microsoft Azure.

## Application Components

- **WEB01, WEB02** – Frontend web servers (VMware)
- **APP01** – API/Application server (VMware)
- **SQL01** – SQL Server 2017 (Physical server)
- **LB01** – Internal Load Balancer
- Additional components:
  - Nightly backups
  - Firewall rules
  - Strict 1-hour downtime window

---

# Task 1 – Set Up Tooling for Discovery

## Discovery Method

**Selected Approach:** Hybrid discovery (Agentless + Agent-based)

- **Agentless discovery**
  - VMware servers (WEB01, WEB02, APP01)
  - Faster deployment
  - No software installation required

- **Agent-based discovery**
  - Physical SQL server (SQL01)
  - Required for deeper dependency and performance monitoring

---

## Number of Appliances

**One Azure Migrate appliance**

**Reason:**
- All systems located in the same datacenter/network
- Single appliance can discover VMware workloads
- Agents handle physical server analysis

---

## Required Credentials

### Software Inventory
- Windows administrator credentials
- WMI access
- Remote registry permissions

### SQL Discovery
- SQL read-only account
- Access to instances and databases

### Dependency Mapping
- Administrative credentials (agentless)
- Log Analytics workspace connection (agent-based)

---

## Discovery Best Practices

1. Run discovery for at least **one month** to gather performance metrics.
2. Verify collected data appears in Azure Migrate dashboards.
3. Coordinate credential preparation with infrastructure and DBA teams.

---

# Task 2 – Perform Assessment Planning

## Assessment Type

**Production assessment**

Reason:
- Application is business critical.
- Strict uptime requirements exist.

---

## Target Region and Performance History

- **Target Region:** Canada Central
- **Performance History:** 1 month

---

## Sizing Method

**Performance-based sizing**

**Reason:**
- Uses real utilization metrics
- Prevents overprovisioning
- Optimizes Azure cost

---

## Assessment Parameters

| Parameter | Selection | Reason |
|---|---|---|
| Comfort Factor | 1.3x | Handles performance spikes |
| Pricing Model | Pay-as-you-go | Flexibility during migration |
| Licensing Model | Azure Hybrid Benefit | Reuse existing licenses |

---

# Task 3 – Dependency Analysis

## Application Components

- WEB01
- WEB02
- APP01
- SQL01
- LB01
- Backup services
- Firewall
- DNS services

---

## Identified Dependencies

| Source | Destination | Port | Protocol | Purpose |
|---|---|---|---|---|
| Users | LB01 | 443 | HTTPS | Web access |
| LB01 | WEB servers | 80/443 | HTTP/HTTPS | Traffic routing |
| WEB01/02 | APP01 | 443 | HTTPS | API communication |
| APP01 | SQL01 | 1433 | TCP | Database queries |
| SQL01 | Backup Server | 445 | SMB | Nightly backups |
| Servers | Domain Controller | 389 | LDAP | Authentication |
| Servers | DNS | 53 | TCP/UDP | Name resolution |
| Monitoring | All servers | 443 | HTTPS | Monitoring agents |

---

## Noise to Filter Out

- System processes
- Internet update services
- Antivirus update endpoints
- Telemetry traffic

---

## Business Requirements

| Category | Details |
|---|---|
| Business Criticality | High |
| Downtime Window | Maximum 1 hour |
| Data Classification | Confidential |
| Licensing Dependencies | SQL licensing tied to host |
| Patching | Monthly updates |
| Firewall/IP | Static IP requirements |
| Monitoring | Existing monitoring integration |

---

# Task 4 – Validate Assessment Results

## Recommended VM Sizes

| Server | Azure VM Size |
|---|---|
| WEB01 / WEB02 | Standard B2ms |
| APP01 | Standard D4s v5 |
| SQL01 | Standard E8s v5 |

---

## Components Requiring Optimization

| On-Prem Component | Azure Replacement |
|---|---|
| LB01 | Azure Application Gateway |
| Physical SQL Server | Azure SQL Managed Instance |
| Backup System | Azure Backup |
| Firewall | Azure NSG + Azure Firewall |

---

## Dependency Validation

All dependencies validated:

WEB → APP → SQL communication chain confirmed.

---

## SLA and Downtime Validation

Azure availability and migration wave strategy support the **1-hour downtime requirement**.

---

## SQL Migration Options

| Option | Description | Suitability |
|---|---|---|
| Rehost | SQL VM in Azure | Fast migration |
| Azure SQL Managed Instance | Managed PaaS SQL | Recommended |
| Azure SQL Database | Fully managed DB | Requires app refactoring |

**Recommended Option:** Azure SQL Managed Instance

---

# Task 5 – Migration Runbook

## Pre-Migration Tasks

- Complete discovery and assessment
- Validate dependencies
- Configure Azure networking
- Create VNets and subnets
- Configure identity and access
- Enable Azure Backup
- Perform test migrations

---

## Migration Steps

### Order of Migration
1. WEB Tier
2. APP Tier
3. SQL Tier

### Execution
- Enable replication via Azure Migrate
- Perform test migration
- Schedule cutover
- Stop on-prem workloads
- Execute failover

---

## DNS Updates

- Update DNS records to Azure IP addresses
- Reduce DNS TTL before migration

---

## Connection String Updates

- Update database hostname references
- Modify application configuration files

---

## Load Balancer Configuration

- Deploy Azure Application Gateway
- Configure health probes
- Enable SSL termination

---

## SQL Migration

- Validate backups
- Perform compatibility checks
- Use Azure Database Migration Service

---

## Post-Migration Validation Checklist

- Application accessibility verified
- Database connectivity validated
- Backup jobs operational
- Monitoring enabled
- Performance validated

---

## Back-Out Plan

If migration fails:

1. Restore DNS records
2. Restart on-premises servers
3. Restore database backup
4. Redirect traffic back on-premises

Recovery target: **< 1 hour**

---

# Task 6 – Migration Waves

## Migration Strategy

Migration waves reduce risk by respecting dependencies and validating each layer.

---

## Final Migration Waves

| Wave | Servers | Reason |
|---|---|---|
| Wave 1 | WEB01, WEB02 | Stateless and easy rollback |
| Wave 2 | APP01 | Depends on web tier |
| Wave 3 | SQL01 | Highest risk component |

---

# Conclusion

Using Azure Migrate methodology:

- Discovery completed using hybrid tooling
- Performance-based assessments optimized sizing
- Dependencies validated successfully
- Migration waves minimize risk
- Downtime requirements satisfied

Tailwind Traders can migrate its 3-tier application securely and efficiently to Azure.

---
