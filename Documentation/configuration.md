# Azure Company Infrastructure – Configuration Documentation

## 1. Project Overview

This document describes the Azure resources and configurations implemented in the Company Infrastructure learning project.

| Property | Details |
|---|---|
| Cloud Platform | Microsoft Azure |
| Resource Group | Company-Infrastructure-RG |
| Project Type | Learning / Hands-on |
| Operating System | Ubuntu 24.04 LTS |

## 2. Virtual Network Configuration

| Component | Configuration |
|---|---|
| Virtual Network | Company-VNet-ISC |
| Address Space | 10.1.0.0/16 |
| Application Subnet | 10.1.0.0/24 |
| Database Subnet | 10.1.1.0/24 |

Separate subnets were configured to logically isolate application and database workloads.

## 3. Application Virtual Machine

| Property | Configuration |
|---|---|
| Name | Application-Server-VM |
| OS | Ubuntu 24.04 |
| Private IP | 10.1.0.4 |
| VM Size | Standard B2s_v2 |
| vCPU | 2 |
| Memory | 8 GiB |
| Web Server | Nginx |
| Database Client | MySQL Client |

Purpose:
- Host the application-side environment.
- Run the Nginx web server.
- Connect to the remote MySQL database using its private IP.

## 4. Database Virtual Machine

| Property | Configuration |
|---|---|
| Name | Database-server-vm365 |
| OS | Ubuntu 24.04 |
| Private IP | 10.1.1.4 |
| VM Size | Standard B2als_v2 |
| Database Engine | MySQL Server 8.0 |
| Public IP | None |

Purpose:
- Host the MySQL database server.
- Store the project database.
- Accept permitted database connections from the application subnet.

## 5. MySQL Configuration

| Setting | Value |
|---|---|
| Database Name | companydb |
| Database User | appuser |
| Allowed Client Host | 10.1.0.4 |
| Port | TCP 3306 |
| Bind Address | 10.1.1.4 |

The MySQL user was granted privileges on `companydb` rather than global privileges across all databases.

## 6. Network Security Configuration

The Database Network Security Group includes:

| Rule | Priority | Protocol | Port | Source | Action |
|---|---:|---|---:|---|---|
| Allow MySQL from App | 100 | TCP | 3306 | 10.1.0.0/24 | Allow |
| Deny MySQL from Other VNet Sources | 110 | TCP | 3306 | VirtualNetwork | Deny |

The application subnet is permitted to reach the database service. Other VNet sources are denied access to MySQL by the configured rule.

SSH administration rules were also configured during troubleshooting. Temporary rules should be reviewed and removed when no longer required.

## 7. Azure Storage

| Property | Value |
|---|---|
| Storage Account | companyinfralab2026 |
| Blob Container | company-documents |
| Sample Blob | company-policy.txt |

Purpose: Store sample company documents using Azure Blob Storage.

## 8. Azure Monitor

An Azure Monitor CPU alert was configured for the Application VM.

| Setting | Value |
|---|---|
| Metric | CPU Percentage |
| Threshold | Greater than 80% |
| Severity | 3 |
| Action Group | Company-IT-Alert-Group |

## 9. Azure RBAC

| Property | Observed Configuration |
|---|---|
| Assigned User | Toldi Pooja |
| Role | Owner |
| Scope | Subscription |
| Resource Group Access | Inherited |
| Condition | None |

This role assignment was reviewed through the resource group's Access control (IAM) page.

## 10. Connectivity and Database Validation

The following operations were successfully completed:

1. Tested TCP connectivity from the Application VM to `10.1.1.4:3306`.
2. Authenticated to MySQL using `appuser`.
3. Created the `connection_test` table.
4. Inserted a test record.
5. Retrieved the inserted record using SELECT.

**Validation result:** Successful private application-to-database connectivity and database read/write operations.

## 11. Cost Management

Both virtual machines were deallocated after testing.

Deallocating virtual machines reduces compute charges, but storage, public IPs and other retained resources may still incur costs.

## 12. Documentation Note

This document records the project configuration based on the implementation and test results. Resource settings should be rechecked in Azure before any future redeployment.
