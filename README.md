# Azure Company Infrastructure

A hands-on cloud infrastructure project built using Microsoft Azure. This project demonstrates virtual networking, Linux administration, private database connectivity, network security, access management, cloud storage and monitoring.

## Project Overview

The objective was to design and implement a simulated company infrastructure with separate application and database servers connected through a private Azure network.

**Project type:** Learning / Hands-on Cloud Project  
**Cloud Platform:** Microsoft Azure  
**Operating System:** Ubuntu 24.04 LTS  
**Database:** MySQL 8.0

## Architecture Diagram

<img src="./Azure%20Project%20Architecture.png" alt="Azure Project Architecture" width="900">

## Technologies Used

- Microsoft Azure
- Azure Virtual Network and Subnets
- Azure Virtual Machines
- Network Security Groups (NSGs)
- Azure RBAC
- Azure Storage
- Azure Monitor
- Ubuntu Linux
- Nginx
- MySQL

## Infrastructure Configuration

| Component | Configuration |
|---|---|
| Resource Group | Company-Infrastructure-RG |
| Virtual Network | Company-VNet-ISC |
| Address Space | 10.1.0.0/16 |
| Application Subnet | 10.1.0.0/24 |
| Database Subnet | 10.1.1.0/24 |
| Application VM | Application-Server-VM |
| Application Private IP | 10.1.0.4 |
| Database VM | Database-server-vm365 |
| Database Private IP | 10.1.1.4 |
| Database | companydb |
| Storage Account | companyinfralab2026 |

## Implementation

### 1. Virtual Networking
- Created an Azure Virtual Network.
- Configured separate application and database subnets.
- Used private IP addressing for internal communication.

### 2. Application Server
- Provisioned an Ubuntu 24.04 virtual machine.
- Installed and configured Nginx.
- Installed the MySQL client.
- Used the VM to test private database connectivity.

### 3. Database Server
- Provisioned a separate Ubuntu 24.04 virtual machine.
- Installed MySQL Server 8.0.
- Configured MySQL to listen on its private IP.
- Created the `companydb` database and `appuser`.

### 4. Network Security
- Configured Network Security Groups.
- Allowed application subnet traffic to access MySQL on TCP port 3306.
- Configured a deny rule for other VNet sources accessing MySQL.
- Kept the database VM without a public IP address.

### 5. Identity and Access Management
- Reviewed Azure RBAC assignments.
- Verified the Owner role at subscription scope, inherited by the resource group.
- Configured MySQL user permissions for the `companydb` database.

### 6. Azure Storage
- Created a storage account.
- Created the `company-documents` blob container.
- Uploaded a sample company policy file.

### 7. Monitoring
- Configured an Azure Monitor CPU alert for the application VM.
- Configured an 80% CPU threshold with severity 3.

## Database Connectivity Testing

Verified private connectivity from the Application VM to the Database VM.

**Connection command:**

```bash
mysql -h 10.1.1.4 -u appuser -p companydb
```

**Validation performed:**
- Successfully authenticated to MySQL.
- Created a `connection_test` table.
- Inserted a test record.
- Retrieved the inserted record using a SELECT query.

**Result:** Successful application-to-database connection and read/write validation.

## Troubleshooting

Resolved and documented:
- Windows SSH private-key permission issue.
- MySQL authentication failure.
- SSH timeout when attempting to access the private database VM directly.
- Database connectivity and read/write testing.

Detailed troubleshooting documentation will be included in the `Documentation` folder.

## Security Practices

- Private application-to-database communication.
- Database VM without a public IP.
- Network Security Group traffic restrictions.
- MySQL user-level database permissions.
- Azure RBAC role assignment review.

## Cost Management

Both virtual machines were deallocated after testing to reduce compute costs.

## Skills Demonstrated

- Azure Infrastructure Fundamentals
- Virtual Networking and Subnetting
- Linux Virtual Machine Administration
- Network Security Groups
- Azure RBAC
- MySQL Administration
- Private Database Connectivity
- Azure Blob Storage
- Azure Monitor
- Cloud Troubleshooting

## Project Outcome

Successfully implemented and tested a two-tier Azure infrastructure with private application-to-database communication, database read/write operations, network security controls, access management, storage and monitoring.

This is a hands-on learning project and not a production deployment.
