# Helpful Resources
**General Resources**
* https://techcommunity.microsoft.com/t5/azure-governance-and-management/azure-monitor-availability-alerts-using-resource-graph-queries/ba-p/4096469
* https://techcommunity.microsoft.com/t5/microsoft-entra-blog/microsoft-graph-activity-logs-is-now-generally-available/ba-p/4094535

**Change Management**
* [View resource changes in the Azure portal](https://learn.microsoft.com/en-us/azure/governance/resource-graph/changes/view-resource-changes)
* [Change Actor](https://techcommunity.microsoft.com/t5/azure-governance-and-management/announcing-the-general-availability-of-change-actor/ba-p/4171801)

## Azure Advisor
- https://learn.microsoft.com/en-us/azure/advisor/advisor-azure-resource-graph

## Sample queries for tags
* https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/resource-graph-samples?tabs=azure-cli#sample-queries-for-tags

**Resource Graph Examples & Sample Queries**
* [Azure Resource Graph sample queries by category](https://learn.microsoft.com/en-us/azure/governance/resource-graph/samples/samples-by-category?tabs=azure-cli)
* [AzureResourceGraph-Examples](https://github.com/scautomation/AzureResourceGraph-Examples/tree/master)


# Azure Resource Graph Queries - Change Actor
```kql
resourcechanges  
| extend changeTime = todatetime(properties.changeAttributes.timestamp),   
changeType = tostring(properties.changeType), changedBy = tostring(properties.changeAttributes.changedBy),  
changedByType = properties.changeAttributes.changedByType,  
clientType = tostring(properties.changeAttributes.clientType)  
| where changeTime > ago(7d)  
| project changeType, changedBy, changedByType, clientType  
| summarize count() by changedBy, changeType, clientType  
| order by count_ desc  
```

**List resource container changes with details on who, what, and when**
```kql
resourcechanges
| extend operation = tostring(properties.changeAttributes.operation), changeType = tostring(properties.changeType), changedBy = tostring(properties.changeAttributes.changedBy)
| project changeType, changedBy, operation
| summarize count() by changedBy, operation
| order by count_ desc
```
**List resource container changes with details on who, what, and when**
```kql
resourcecontainerchanges
| extend changeTime = todatetime(properties.changeAttributes.timestamp), targetResourceId = tostring(properties.targetResourceId), operation = tostring(properties.changeAttributes.operation), changeType = tostring(properties.changeType), changedBy = tostring(properties.changeAttributes.changedBy), changedByType = properties.changeAttributes.changedByType, clientType = tostring(properties.changeAttributes.clientType)
| project changeTime, changeType, changedBy, changedByType, clientType, operation, targetResourceId
| order by changeTime desc
```

# Azure Resource Graph Queries - Compute

## List Running VMs with OS, Extensions, Tags and Disk Details

```kql
Resources
| where type == 'microsoft.compute/virtualmachines'
| extend powerState = tostring(properties.extended.instanceView.powerState.code),
          os = properties.storageProfile.osDisk.osType,
          sourceImagePublisher = properties.storageProfile.imageReference.publisher,
          sourceImageOffer = properties.storageProfile.imageReference.offer,
          sourceImagePlan = properties.storageProfile.imageReference.sku,
          dataDisks = properties.storageProfile.dataDisks,
          tags = tags
| where tolower(powerState) == 'powerstate/running'
| project vmName = name,
          vmLocation = location,
          vmResourceGroup = resourceGroup,
          os,
          sourceImagePublisher,
          sourceImageOffer,
          sourceImagePlan,
          numberOfDataDisks = array_length(dataDisks),
          osDiskCaching = properties.storageProfile.osDisk.caching,
          osDiskId = tostring(properties.storageProfile.osDisk.managedDisk.id),
          tags,
          powerState
| join kind=leftouter (
    Resources
    | where type == 'microsoft.compute/disks'
    | project osDiskId = id,
              osDiskSku = sku.name
) on osDiskId
| join kind=leftouter (
    Resources
    | where type == 'microsoft.compute/virtualmachines/extensions'
    | summarize vmExtensions = make_list(name) by vmName = extract(".+/virtualMachines/(.*?)/extensions", 1, id)
) on vmName
| project vmName, vmLocation, vmResourceGroup, os, sourceImagePublisher, sourceImageOffer, sourceImagePlan, numberOfDataDisks, osDiskCaching, osDiskSku, vmExtensions, tags, powerState
```

## List VM SKUs and include subscription, resource group and region
```kql
Resources
| where type == 'microsoft.compute/virtualmachines'
| summarize VMSizeCounts = count() by 
    VMSize = tostring(properties.hardwareProfile.vmSize), 
    subscriptionId, 
    resourceGroup = resourceGroup,
    location
| order by VMSizeCounts desc
```

## List VM SKUs and include subscription, resource group, region and include power state
```kql
Resources
| where type == "microsoft.compute/virtualmachines"
| extend VMSize = tostring(properties.hardwareProfile.vmSize),
        powerState = tostring(properties.extended.instanceView.powerState.code),
        location = location,
        resourceGroup = resourceGroup
| where powerState in ("PowerState/running", "PowerState/stopped")
| summarize CountByRegion = count() by VMSize, location, powerState, resourceGroup
| order by CountByRegion desc
```

## Search for a specific vm size (adjust the contains)
```kql
Resources
| where type == 'microsoft.compute/virtualmachines'
| where tostring(properties.hardwareProfile.vmSize) contains 'A10_v5' //adjust as needed
| extend OS = properties.storageProfile.osDisk.osType, 
          VMSize = properties.hardwareProfile.vmSize,
          DataDisksCount = array_length(properties.storageProfile.dataDisks),
          VNet = properties.networkProfile.networkInterfaces[0].id
| project name, resourceGroup, subscriptionId, location, OS, VMSize, DataDisksCount, VNet
```
## Search for specific vm size and include power state
```kql
Resources
| where type == "microsoft.compute/virtualmachines"
| extend VMSize = tostring(properties.hardwareProfile.vmSize),
        powerState = tostring(properties.extended.instanceView.powerState.code),
        location = location,
        resourceGroup = resourceGroup
| where VMSize contains 'A10_v5' and powerState in ("PowerState/running", "PowerState/stopped")
| summarize CountByRegion = count() by VMSize, location, powerState, resourceGroup
| order by CountByRegion desc
```

## List VMs in a failed state
```kql
Resources
| where type == "microsoft.compute/virtualmachines"
| where properties.provisioningState == "Failed" 
| project name, type, location, properties.provisioningState
```

## List total number of VMs and core counts
```kql
Resources
| where type == 'microsoft.compute/virtualmachines'
| where properties.extended.instanceView.powerState.code == "PowerState/running"
| extend vmSize = tostring(properties.hardwareProfile.vmSize)
| extend vmSizeNumber = toint(extract("\\d+", 0, vmSize))
| summarize Count = count(), Cores = sum(vmSizeNumber) by vmSize
| extend VMCounts = Count, TotalVMCores = Cores
| union (
    Resources
    | where type == 'microsoft.compute/virtualmachines'
    | where properties.extended.instanceView.powerState.code == "PowerState/running"
    | extend vmSizeNumber = toint(extract("\\d+", 0, tostring(properties.hardwareProfile.vmSize)))
    | summarize VMCounts = count(), TotalVMCores = sum(vmSizeNumber)
    | extend vmSize = "Total"
)
| project vmSize, VMCounts, TotalVMCores
```

## List total number of VMs and core counts by subscription
```kql
Resources
| where type == 'microsoft.compute/virtualmachines' and subscriptionId == ''
| extend vmSize = tostring(properties.hardwareProfile.vmSize)
| extend vmSizeNumber = toint(extract("\\d+", 0, vmSize))
| summarize Count = count(), Cores = sum(vmSizeNumber) by vmSize
| extend VMCounts = Count, TotalVMCores = Cores
| union (
    Resources
    | where type == 'microsoft.compute/virtualmachines' and subscriptionId == ''
    | extend vmSizeNumber = toint(extract("\\d+", 0, tostring(properties.hardwareProfile.vmSize)))
    | summarize VMCounts = count(), TotalVMCores = sum(vmSizeNumber)
    | extend vmSize = "Total"
)
| project vmSize, VMCounts, TotalVMCores
```

## List total number of VMs and core counts by region
```kql
Resources
| where type == 'microsoft.compute/virtualmachines' and subscriptionId == 'd34c87dd-a190-4047-b882-9303bbd901e6'
| extend vmSize = tostring(properties.hardwareProfile.vmSize)
| extend vmSizeNumber = toint(extract("\\d+", 0, vmSize))
| summarize Count = count(), Cores = sum(vmSizeNumber) by vmSize, location
| extend VMCounts = Count, TotalVMCores = Cores
| union (
    Resources
    | where type == 'microsoft.compute/virtualmachines' and subscriptionId == 'd34c87dd-a190-4047-b882-9303bbd901e6'
    | extend vmSizeNumber = toint(extract("\\d+", 0, tostring(properties.hardwareProfile.vmSize)))
    | summarize VMCounts = count(), TotalVMCores = sum(vmSizeNumber) by location
    | extend vmSize = "Total"
)
| project location, vmSize, VMCounts, TotalVMCores
| order by location asc, vmSize asc
```

## Summary of stopped/start VMs
```kql
Resources
| where type == "microsoft.compute/virtualmachines"
| extend powerState = tostring(properties.extended.instanceView.powerState.code)
| where powerState in ("PowerState/running", "PowerState/stopped")
| summarize CountByRegion = count() by location, powerState
| union (
    Resources
    | where type == "microsoft.compute/virtualmachines"
    | extend powerState = tostring(properties.extended.instanceView.powerState.code)
    | where powerState in ("PowerState/running", "PowerState/stopped")
    | summarize TotalCount = count() by powerState
)
| project location, powerState, CountByRegion, TotalC
```

## List running VMs with os disk cache setting and disk sku
```kql
Resources
| where type == 'microsoft.compute/virtualmachines'
| extend powerState = tostring(properties.extended.instanceView.powerState.code)
| where tolower(powerState) == 'powerstate/running'
| project vmName = name,
          vmLocation = location,
          vmResourceGroup = resourceGroup,
          osDiskCaching = properties.storageProfile.osDisk.caching,
          osDiskId = tostring(properties.storageProfile.osDisk.managedDisk.id),
          powerState
| join kind=leftouter (
    Resources
    | where type == 'microsoft.compute/disks'
    | project osDiskId = id,
              osDiskSku = sku.name
) on osDiskId
| project vmName, vmLocation, vmResourceGroup, osDiskCaching, osDiskSku, powerState
```

## Get all public IP addresses and try to find any association with a VM and an NSG
**NOTE** Adjust location to identify for a particular region or remove all together.
```kql
// Get all public IP addresses and try to find any association with a VM and an NSG
Resources
| where type == "microsoft.network/publicipaddresses" and location == "canadacentral"
| extend PublicIP = tostring(properties.ipAddress)
| extend PublicIPAddressId = id
| project PublicIPAddressId, PublicIPName = name, PublicIP, ipSku = tostring(sku.name), ipTier = tostring(sku.tier), location, PublicIPResourceGroup = resourceGroup
| join kind=leftouter (
    Resources
    | where type == "microsoft.network/networkinterfaces"
    | extend PublicIPAddressId = tostring(properties.ipConfigurations[0].properties.publicIPAddress.id)
    | extend PrivateIPAddress = tostring(properties.ipConfigurations[0].properties.privateIPAddress)
    | extend NetworkSecurityGroupId = tostring(properties.networkSecurityGroup.id)
    | project NetworkInterfaceId = id, PublicIPAddressId, PrivateIPAddress, NetworkSecurityGroupId, VMId = tostring(properties.virtualMachine.id)
    | join kind=leftouter (
        Resources
        | where type == "microsoft.compute/virtualmachines"
        | project VMId = id, VMName = name
    ) on $left.VMId == $right.VMId
    | project PublicIPAddressId, PrivateIPAddress, NetworkSecurityGroupId, VMName
) on $left.PublicIPAddressId == $right.PublicIPAddressId
| join kind=leftouter (
    Resources
    | where type == "microsoft.network/networksecuritygroups"
    | project NetworkSecurityGroupId = id, NSGName = name
) on $left.NetworkSecurityGroupId == $right.NetworkSecurityGroupId
| project PublicIPAddressId, PublicIPName, PublicIP, ipSku, ipTier, location, PublicIPResourceGroup, VMName, PrivateIPAddress, NSGName
| order by location asc
```

# Quota & AHUB usage
## Quota usage for VMs
```kql
QuotaResources 
| where type =~ 'microsoft.compute/locations/usages' 
| where isnotempty(properties) 
| mv-expand propertyJson = properties.value 
| extend usage = propertyJson.currentValue, 
         quota = propertyJson.['limit'], 
         quotaLocalizedName = tostring(propertyJson.['name'].localizedValue),
         quotaName = tostring(propertyJson.['name'].value) 
| extend usagePercent = toint(usage) * 100 / toint(quota) 
| project-away properties
| where usagePercent > 80
| join kind=leftouter (ResourceContainers | where type=='microsoft.resources/subscriptions' | project subscriptionName=name, subscriptionId) on subscriptionId
| project subscriptionId, subscriptionName, location, usage, quota, quotaName, quotaLocalizedName, usagePercent
```

## Azure Hybrid Use Benefit (AHUB)
**List VMs by Subscription**
```kql
resources
| where type =~ 'microsoft.compute/virtualmachines'
    and tostring(properties.storageProfile.imageReference.publisher) =~ 'MicrosoftWindowsServer'
    and tostring(properties.['licenseType']) == 'Windows_Server'
| extend SubscriptionId = tostring(split(id, '/')[2]), ResourceGroup = tostring(split(id, '/')[4])
| summarize Count=count() by SubscriptionId, ResourceGroup, VMSize = tostring(properties.hardwareProfile.vmSize)
| project SubscriptionId, ResourceGroup, VMSize, Count
| order by SubscriptionId, ResourceGroup, VMSize
```
**Summarize by core count**
```kql
resources
| where type =~ 'microsoft.compute/virtualmachines'
    and tostring(properties.storageProfile.imageReference.publisher) =~ 'MicrosoftWindowsServer'
    and tostring(properties.licenseType) == 'Windows_Server'
| extend SubscriptionId = tostring(split(id, '/')[2]), 
         ResourceGroup = tostring(split(id, '/')[4]), 
         VMSize = tostring(properties.hardwareProfile.vmSize)
| extend Cores = case(
    VMSize == "Standard_B2ms", 2,
    VMSize == "Standard_B4ms", 4,
    VMSize == "Standard_B12ms", 12,
    VMSize == "Standard_D2s_v5", 2,
    VMSize == "Standard_D4s_v5", 4,
    VMSize == "Standard_D4ds_v5", 4,
    VMSize == "Standard_D8s_v5", 8,
    VMSize == "Standard_D16s_v5", 16,
    VMSize == "Standard_D32s_v5", 32,
    VMSize == "Standard_E4s_v3", 4,
    VMSize == "Standard_E8s_v3", 8,
    VMSize == "Standard_E16s_v3", 16,
    VMSize == "Standard_E32s_v3", 32,
    0)  // Default to 0 if no match
| summarize VMCount = count(), TotalCores = sum(Cores) by SubscriptionId, ResourceGroup, VMSize, Cores
| project SubscriptionId, ResourceGroup, VMSize, Cores, VMCount, TotalCores
| order by SubscriptionId, ResourceGroup, VMSize
```

# Azure Resource Graph Queries - Health Events
## List VMs affected by Live Migrations or Provisioning Failures
```kql
HealthResources
| where type == "microsoft.resourcehealth/resourceannotations"
| where properties.category in ('Unplanned', 'Error', 'Degraded', 'Incident', 'Other') or properties.context != 'Customer Initiated'
| project ResourceId = tolower(tostring(properties.targetResourceId)), HealthEvent = tostring(properties.reason), Region = location, OccurredTime = tostring(properties.occurredTime)
| extend VMName = tostring(split(ResourceId, "/")[8])
| project VMName, ResourceId, Region, HealthEvent, OccurredTime
| summarize count() by VMName, HealthEvent, Region, OccurredTime
| order by ['count_'] desc
```


## Summary of VMs affected by Live Migrations or Provisioning Failures
```kql
HealthResources
| where type == "microsoft.resourcehealth/resourceannotations"
| where  properties.category == 'Unplanned' and  properties.context != 'Customer Initiated'
| project ResourceId = tolower(tostring(properties.targetResourceId)), Annotation = tostring(properties.reason)
| join (
    HealthResources
    | where type == 'microsoft.resourcehealth/availabilitystatuses'
    | project ResourceId = tolower(tostring(properties.targetResourceId)), AvailabilityState = tostring(properties.availabilityState)) on ResourceId
| project ResourceId, AvailabilityState, Annotation
| summarize count() by Annotation
| order by ['count_'] desc
```

# Azure Resource Graph Queries - Azure Compute Gallery

## List images and include image definition, compute gallery name, region and replica

```kql
Resources
| where type == 'microsoft.compute/galleries/images/versions'
| extend id_parts = split(id, '/')
| extend galleryName = tostring(id_parts[8])
        , imageDefinitionName = tostring(id_parts[10])
        , versionName = tostring(id_parts[12])
| mv-expand targetRegion = properties.publishingProfile.targetRegions
| extend publishDate = properties.publishingProfile.publishedDate
        , replicaCount = toint(targetRegion.regionalReplicaCount)
| project galleryName
        , imageDefinitionName
        , versionName
        , publishDate
        , region = tostring(targetRegion.name)
        , storageSku = tostring(targetRegion.storageAccountType)
        , replicaCount
| order by galleryName asc, imageDefinitionName asc, versionName asc
```


## Summary of images by region

```kql
Resources
| where type == 'microsoft.compute/galleries/images/versions'
| mv-expand targetRegion = properties.publishingProfile.targetRegions
| extend region = tostring(targetRegion.name)
| summarize imageCount = count() by region
| order by imageCount desc
```

# Azure Resource Graph Queries - Networking

## List All VNets, Subnets and NSG Associations

```kql
Resources
| where type =~ 'microsoft.network/virtualnetworks'
| project vnetId = id, vnetName = name, resourceGroup, location, subnets = properties.subnets
| mv-expand subnets
| extend subnetName = subnets.name, subnetId = subnets.id, nsgId = tostring(subnets.properties.networkSecurityGroup.id)
| project vnetName, vnetId, resourceGroup, location, subnetName, subnetId, nsgId
```

## Identify Unassociated NSGs in Azure Virtual Network Subnets

```kql
Resources
| where type =~ 'microsoft.network/virtualnetworks'
| project vnetId = id, vnetName = name, resourceGroupName = resourceGroup, location, subnets = properties.subnets
| mv-expand subnets
| extend subnetName = subnets.name, subnetId = subnets.id, nsgId = tostring(subnets.properties.networkSecurityGroup.id)
| where isempty(nsgId)
| project vnetName, vnetId, resourceGroupName, location, subnetName, subnetId, nsgId
```

## Identify VMs without accelerated networking enabled

```kql
Resources
| where type =~ 'microsoft.compute/virtualmachines'
| where properties.extended.instanceView.powerState.code == 'PowerState/running'
| extend nicIds = properties.networkProfile.networkInterfaces
| mv-expand nicIds
| join kind=inner (
    Resources
    | where type =~ 'microsoft.network/networkinterfaces'
    | extend vmId = tostring(properties.virtualMachine.id)
    | project id, vmId, acceleratedNetworking = tostring(properties.enableAcceleratedNetworking)
) on $left.id == $right.vmId
| project vmName = name, location, acceleratedNetworking
```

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

# Azure Firewall
```kql
networkresourcechanges
| where properties contains "microsoft.network/firewallpolicies/rulecollectiongroups"
| where properties contains "properties.ruleCollections"`
```

