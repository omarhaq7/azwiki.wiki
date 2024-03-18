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
```
## List all storage accounts with Blob public access (anonymous access) is enabled
```kql
Resources
| where type == 'microsoft.storage/storageaccounts'
| where properties.allowBlobPublicAccess == true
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
```
## List all storage accounts with no network rules
```kql
resources
| where type =~ 'microsoft.storage/storageAccounts'
| extend networkACLs_defaultAction=parse_json(properties.networkAcls).defaultAction
| where networkACLs_defaultAction =~ 'allow'
```


