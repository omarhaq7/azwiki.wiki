# Examples

**Azure Migrate**
* Create project in a specific region vs geographic region
`az rest --method PUT --uri "https://management.azure.com/subscriptions/<subID>/resourceGroups/migrate-rg/providers/Microsoft.Migrate/MigrateProjects/MigrateProject?api-version=2018-09-01-preview" --headers "Content-Type=application/json" --body '{\"location\": \"westeurope\", \"properties\": {}}'`
> Reference: [Migrate Projects](https://learn.microsoft.com/en-us/rest/api/migrate/projects/migrate-projects?view=rest-migrate-projects-2018-09-01-preview)