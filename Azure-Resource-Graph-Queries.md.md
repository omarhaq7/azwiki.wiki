# Azure Resource Graph Queries - Storage

## List properties of Azure Storage Accounts

```kql
Resources
| where type == 'microsoft.storage/storageaccounts'
| project 
    resourceGroup, 
    location, 
    name, 
    kind, 
    sku = properties.sku.name, 
    accessTier = properties.accessTier, 
    httpsOnly = properties.supportsHttpsTrafficOnly, 
    networkAcls = properties.networkAcls, 
    allowBlobPublicAccess = properties.allowBlobPublicAccess, 
    minimumTlsVersion = properties.minimumTlsVersion,
    publicNetworkAccess = properties.publicNetworkAccess

