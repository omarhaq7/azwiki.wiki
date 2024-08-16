# Azure Migrate
* [Create a project in a specific region](https://learn.microsoft.com/en-us/azure/migrate/create-manage-projects#create-a-project-in-a-specific-region)
<details>
<summary><b>Code Sample</b></summary>
`az rest --method PUT --uri "
https://management.azure.com/subscriptions/<replacewithyoursubscriptionID>/resourceGroups/<replacewithyourRG>/providers/Microsoft.Migrate/MigrateProjects/UbisoftMigrateProject?api-version=2018-09-01-preview"
--headers "Content-Type=application/json" --body '{\"location\": \"westeurope\", \"properties\": {}}'

{
  "etag": "\"9a0216e8-0000-0d00-0000-667ddf650000\"",
  "id": "/subscriptions/312b7a65-e06a-47d2-bf8e-91f774c65d6a/resourceGroups/ubimigrate-rg/providers/Microsoft.Migrate/migrateProjects/UbisoftMigrateProject",
  "location": "westeurope",
  "name": "UbisoftMigrateProject",
  "properties": {
    "lastSummaryRefreshedTime": "2024-06-27T21:53:40.9230664Z",
    "provisioningState": "Succeeded",
    "refreshSummaryState": "Completed",
    "registeredTools": [],
    "serviceEndpoint": "
https://969be5a4-0c02-4ec5-95cd-5e66e88ddfcc-isv.we.hub.privatelink.prod.migration.windowsazure.com/resources/969be5a4-0c02-4ec5-95cd-5e66e88ddfcc"
,
    "summary": {
      "databases": {
        "extendedSummary": {},
        "instanceType": "Databases",
        "lastSummaryRefreshedTime": "2024-06-27T21:53:40.9230664Z",
        "refreshSummaryState": "Completed"
      },
      "desktopVirtualization": {
        "extendedSummary": {},
        "instanceType": "DesktopVirtualization",
        "lastSummaryRefreshedTime": "2024-06-27T21:53:40.9230664Z",
        "refreshSummaryState": "Completed"
      },
      "servers": {
        "assessedCount": 0,
        "discoveredCount": 0,
        "extendedSummary": {
          "microsoftDiscoveredCount": "0",
          "microsoftMachinesCount": "0"
        },
        "instanceType": "Servers",
        "lastSummaryRefreshedTime": "2024-06-27T21:53:40.9230664Z",
        "migratedCount": 0,
        "refreshSummaryState": "Completed",
        "replicatingCount": 0,
        "testMigratedCount": 0
      },
      "webApplications": {
        "extendedSummary": {},
        "instanceType": "WebApplications",
        "lastSummaryRefreshedTime": "2024-06-27T21:53:41.0480681Z",
        "refreshSummaryState": "Completed"
      }
    }
  },
  "type": "Microsoft.Migrate/migrateProjects"
}`
</details>
