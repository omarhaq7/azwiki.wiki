# Azure Storage
**Azure Storage Comparison**
* [Azure Storage Overview & Comparison](https://learn.microsoft.com/en-us/azure/storage/common/storage-introduction?toc=%2Fazure%2Fstorage%2Fblobs%2Ftoc.json&bc=%2Fazure%2Fstorage%2Fblobs%2Fbreadcrumb%2Ftoc.json)

# Azure Blob Storage
## General
[Blob Storage feature support in Azure Storage accounts](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-feature-support-in-storage-accounts)

**Redundancy**
[https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy?toc=%2Fazure%2Fstorage%2Fblobs%2Ftoc.json](https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy?toc=%2Fazure%2Fstorage%2Fblobs%2Ftoc.json)

**Blob Storage Feature Support**
* [Blob Storage feature support in Azure Storage accounts](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-feature-support-in-storage-accounts)

## Performance & Scalability
* [Scalability and performance targets for standard storage accounts](https://learn.microsoft.com/en-us/azure/storage/common/scalability-targets-standard-account?toc=%2Fazure%2Fstorage%2Fblobs%2Ftoc.json&bc=%2Fazure%2Fstorage%2Fblobs%2Fbreadcrumb%2Ftoc.json#scale-targets-for-standard-storage-accounts)
* [Scale targets for standard storage accounts](https://learn.microsoft.com/en-us/azure/storage/common/scalability-targets-standard-account#scale-targets-for-standard-storage-accounts)

## Disaster Recovery
[Azure storage disaster recovery planning and failover](https://learn.microsoft.com/en-us/azure/storage/common/storage-disaster-recovery-guidance?toc=%2Fazure%2Fstorage%2Fblobs%2Ftoc.json&bc=%2Fazure%2Fstorage%2Fblobs%2Fbreadcrumb%2Ftoc.json)
### Customer Managed Failover
[How customer-managed storage account failover works](https://learn.microsoft.com/en-us/azure/storage/common/storage-failover-customer-managed-unplanned?tabs=grs-ra-grs)
### Microsoft Managed Failover
[Microsoft-managed failover](https://learn.microsoft.com/en-us/azure/storage/common/storage-disaster-recovery-guidance?toc=%2Fazure%2Fstorage%2Fblobs%2Ftoc.json&bc=%2Fazure%2Fstorage%2Fblobs%2Fbreadcrumb%2Ftoc.json#microsoft-managed-failover)

## Monitoring, Reporting, Status Messages, Operations
* [blob-inventory-report-analytics](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blob-inventory-report-analytics)
* [blob-inventory](https://learn.microsoft.com/en-us/azure/storage/blobs/blob-inventory)

**Operations & Status Messages
* [Storage Analytics logged operations and status messages](https://learn.microsoft.com/en-us/rest/api/storageservices/storage-analytics-logged-operations-and-status-messages)

## REST API
**Operations on Blobs**
* [Operations on blobs](https://learn.microsoft.com/en-us/rest/api/storageservices/operations-on-blobs)

## Cost Optimization
* [Map each REST operation to a price](https://learn.microsoft.com/en-us/azure/storage/blobs/map-rest-apis-transaction-categories#operation-type-of-each-blob-storage-rest-operation)
* [Estimating Pricing for Azure Block Blob Deployments](https://azure.github.io/Storage/docs/application-and-user-data/code-samples/estimate-block-blob/)
* [Estimate the cost of archiving data](https://learn.microsoft.com/en-us/azure/storage/blobs/archive-cost-estimation)
* [Estimation scenario template](https://view.officeapps.live.com/op/view.aspx?src=https%3A%2F%2Fazure.github.io%2FStorage%2Fdocs%2Fbackup-and-archive%2Fazure-archive-storage-cost-estimation%2Fazure-archive-storage-cost-estimation.xlsx&wdOrigin=BROWSELINK)
* [Estimate the cost of using Azure Blob Storage](https://learn.microsoft.com/en-us/azure/storage/blobs/blob-storage-estimate-costs)

## Blob Security
* https://learn.microsoft.com/en-us/azure/storage/common/infrastructure-encryption-enable?tabs=portal
**Immutable Blobs**
* [immutable-blobs](https://techcommunity.microsoft.com/t5/core-infrastructure-and-security/immutable-blobs-inside-azure-storage-worm/ba-p/3843611)

# Archiving Lifecycle & Access Tiers
## General Best Practices
* [olafwrieden-azure-data-archiving-practices](https://github.com/olafwrieden/azure-data-archiving-practices)

## Lifecycle Policies
* [Configure a lifecycle management policy](https://learn.microsoft.com/en-us/azure/storage/blobs/lifecycle-management-policy-configure?tabs=azure-portal)
* [Optimize costs by automatically managing the data lifecycle](https://learn.microsoft.com/en-us/azure/storage/blobs/lifecycle-management-overview)

## Tiering & Lifecycle Policies
* [Best practices for using blob access tiers](https://learn.microsoft.com/en-us/azure/storage/blobs/access-tiers-best-practices)
* [Set Blob Tier](https://learn.microsoft.com/en-us/rest/api/storageservices/set-blob-tier?tabs=microsoft-entra-id)
* [Archive blobs on upload](https://learn.microsoft.com/en-us/azure/storage/blobs/archive-blob?tabs=azure-portal#archive-blobs-on-upload)
* * [Best practices for using blob access tiers](https://learn.microsoft.com/en-us/azure/storage/blobs/access-tiers-best-practices)

# ADLS
## Best Practices
[Best practices for using Azure Data Lake Storage Gen2](https://learn.microsoft.com/en-us/azure/storage/blobs/data-lake-storage-best-practices)

# Storage Migration
## General
* [Azure Storage migration overview](https://learn.microsoft.com/en-us/azure/storage/common/storage-migration-overview?toc=%2Fazure%2Fstorage%2Fblobs%2Ftoc.json&bc=%2Fazure%2Fstorage%2Fblobs%2Fbreadcrumb%2Ftoc.json)

**Migration Tools**
* [Migration tools comparison](https://learn.microsoft.com/en-us/azure/storage/solution-integration/validated-partners/data-management/migration-tools-comparison#overview-comparison)

**Storage Solution Decision Tree**
* https://learn.microsoft.com/en-us/azure/storage/common/storage-migration-overview?toc=%2Fazure%2Fstorage%2Fblobs%2Ftoc.json&bc=%2Fazure%2Fstorage%2Fblobs%2Fbreadcrumb%2Ftoc.json#choose-a-target-storage-service

![image](https://github.com/user-attachments/assets/a43b8e69-989a-4048-84cc-80522b09cfa9)

## Data Transfer Tools
* [Choose an Azure solution for data transfer](https://learn.microsoft.com/en-us/azure/storage/common/storage-choose-data-transfer-solution?toc=%2Fazure%2Fstorage%2Fblobs%2Ftoc.json&bc=%2Fazure%2Fstorage%2Fblobs%2Fbreadcrumb%2Ftoc.json)
[Azure Storage Mover](https://learn.microsoft.com/en-us/azure/storage-mover/)

**Express Route Local**
* [ExpressRoute Local](https://learn.microsoft.com/en-us/azure/expressroute/expressroute-faqs#what-is-expressroute-local)

**Azure Databox**
* [Azure Data Box for data transfer](https://azure.microsoft.com/en-us/products/databox/data/)

**Azure Databox Gateway**
* [What is Azure Data Box Gateway?](https://learn.microsoft.com/en-us/azure/databox-gateway/data-box-gateway-overview)
* [Networking port requirements for Databox Gateway](https://learn.microsoft.com/en-us/azure/databox-gateway/data-box-gateway-system-requirements#networking-port-requirements)

**Storage Mover & Data Box**
* [Using Azure Storage Mover and Azure Data Box](https://learn.microsoft.com/en-us/azure/storage-mover/service-overview#using-azure-storage-mover-and-azure-data-box)


# Azure Files & Azure NetApp Files
## Security
* [secure-azure-file-shares-entra-private-access](https://charbelnemnom.com/secure-azure-file-shares-entra-private-access/)

# Elastic SAN
* https://learn.microsoft.com/en-us/powershell/module/mpio/?view=windowsserver2022-ps (Note: ESAN uses MPIO interface for performance/availability)