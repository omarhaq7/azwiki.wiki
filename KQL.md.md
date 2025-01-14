# General 

**Log Analytics tables**
* [Azure Monitor Log Analytics tables ](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/aacaudit)

**Deep Dive Content**
* [Extracting Nested Fields in Kusto 2.0](https://www.cloudsma.com/2024/01/extracting-nested-fields-in-kusto-2-0/)

# Queries
## General Examples
**General Resources**
* [awesome-kql](https://github.com/globalbao/awesome-kql/blob/master/README.md)
* [terenceluk-kusto](https://github.com/terenceluk/Azure/tree/main/Kusto%20KQL)

**Azure Firewall**
* [Azure-Firewall-Azure-Diagnostics.kusto](https://github.com/terenceluk/Azure/blob/main/Kusto%20KQL/Azure-Firewall-Azure-Diagnostics.kusto)

## Compute
**Leveraging VM Insights**
* [Azure VM Insights and Performance using KQL](https://charbelnemnom.com/get-azure-vm-insights-performance-using-kql/#Introduction)

**Log Analytics Tables for VMs**
* [VMComputer](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/VMComputer) **Note: requires dependency map to be enabled when turning on VM insights [vminsights-maps](https://learn.microsoft.com/en-us/azure/azure-monitor/vm/vminsights-maps)**
* [Compute Resource Type](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/microsoft-compute_virtualmachines)

# Storage
## Blob
```kql
AzureMetrics
| getschema
```


```kql
StorageBlobLogs
| where TimeGenerated > ago(7d)
| where Uri contains "test" and OperationName == "GetBlob"
| extend ClientLatencyMs = DurationMs - ServerLatencyMs
| project TimeGenerated, OperationName, DurationMs, ServerLatencyMs, ClientLatencyMs, Uri, ResponseBodySize, TlsVersion, AccessTier, SourceAccessTier, RehydratePriority
| summarize
    percentiles_array(ServerLatencyMs, 50, 90, 99),
    avg(ServerLatencyMs),
    avg(ClientLatencyMs),
    percentiles_array(ClientLatencyMs, 50, 90, 99),
    count(),
    sum(ResponseBodySize) by bin(TimeGenerated, 1m), TlsVersion, AccessTier, SourceAccessTier, RehydratePriority
| order by TimeGenerated asc
```


# Networking
## Application Gateway
```kql
AzureDiagnostics
| where ResourceProvider == "MICROSOFT.NETWORK" and Category == "ApplicationGatewayFirewallLog"
```

## Azure Web Application Firewall (WAF)
```kql
AzureDiagnostics
| where Category == "FrontDoorWebApplicationFirewallLog"
| order by TimeGenerated desc
| limit 100
```

# RBAC
`authorizationresources
| where type == "microsoft.authorization/roleassignments" and properties.principalId == <GUID>`