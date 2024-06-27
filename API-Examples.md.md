# Examples

**Azure Migrate**
* Create project in a specific region vs geographic region
`az rest --method PUT --uri "https://management.azure.com/subscriptions/312b7a65-e06a-47d2-bf8e-91f774c65d6a/resourceGroups/ubimigrate-rg/providers/Microsoft.Migrate/MigrateProjects/UbisoftMigrateProject?api-version=2018-09-01-preview" --headers "Content-Type=application/json" --body '{\"location\": \"westeurope\", \"properties\": {}}'`