# Common Monitoring & Alerting Scenarios
https://github.com/peterbax117/azure-sas-token-expiration-alert

# Azure Monitor
## Supported Metrics
* [Supported metrics and log categories by resource type](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/supported-metrics/metrics-index#supported-metrics-and-log-categories-by-resource-type)

## Data Collection Rules
* https://learn.microsoft.com/en-us/azure/azure-monitor/agents/data-collection-rule-azure-monitor-agent?tabs=portal

## Monitoring Agent
### General
* https://learn.microsoft.com/en-us/azure/azure-monitor/agents/azure-monitor-agent-manage?tabs=azure-portal
* [Revolutionizing log collection with Azure Monitor Agent](https://techcommunity.microsoft.com/t5/microsoft-sentinel-blog/revolutionizing-log-collection-with-azure-monitor-agent/ba-p/4218129)

### MMA Retirement
* https://learn.microsoft.com/en-us/azure/azure-monitor/agents/azure-monitor-agent-migration
* https://learn.microsoft.com/en-us/azure/azure-monitor/agents/azure-monitor-agent-migration-tools
* https://learn.microsoft.com/en-us/azure/azure-monitor/agents/azure-monitor-agent-mma-removal-tool?tabs=single-tenant%2Cdiscovery
* https://github.com/ElanShudnow/AzureCode/blob/main/PowerShell/AzAMAAutoUpgrade/README.md
* https://www.youtube.com/watch?v=1_CnIolKAVY

**Services Hub On-demand Assessments**
> Cases where you might using on-demand assessments through the services hub. 
* https://learn.microsoft.com/en-us/services-hub/unified/health/migration

**Removal Utility**
* https://github.com/azsk/AzTS-docs/tree/main/TemplateFiles 
* https://github.com/azsk/AzTS-docs/tree/main/MMA%20Removal%20Utility#readme

* https://techcommunity.microsoft.com/t5/core-infrastructure-and-security/migrating-from-the-azure-mma-to-ama-agent/ba-p/4027227
* https://techcommunity.microsoft.com/t5/core-infrastructure-and-security/azure-mma-agent-bulk-removal/ba-p/3980631 (legacy agent)

## Action Groups
**General**
* https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/action-groups

**WebHooks**
* https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/action-groups#configure-authentication-for-secure-webhook




# OpenTelemetry
- Overview of OpenTelemetry: https://opentelemetry.io/docs/what-is-opentelemetry/

- Really good blog post on Microsoft’s investment in OpenTelmetry (we are one of the top contributors to the project). There is also some info on AKS integration around automatic instrumentation: [Making Azure the Best Place to Observe Your Apps with OpenTelemetry (microsoft.com)](https://techcommunity.microsoft.com/t5/azure-observability-blog/making-azure-the-best-place-to-observe-your-apps-with/ba-p/3995896)

- Private preview sign up for upcoming features: [OpenTelemetry Early Adopter Community (office.com)](https://forms.office.com/Pages/ResponsePage.aspx?id=v4j5cvGGr0GRqy180BHbR8h1sI6P7qJKh_zPVwIHgD1UNEVZOThDR05JV1JRQkxERFRZRlFLSjZDVi4u)

- Cost optimization techniques for using OpenTelemetry: [Optimizing Cost using the Azure Monitor OpenTelemetry Distro - Microsoft Community Hub](https://techcommunity.microsoft.com/t5/azure-observability-blog/optimizing-cost-using-the-azure-monitor-opentelemetry-distro/ba-p/4115870)

- Example of a reference architecture with AKS and OpenTelmetry: [Monitor a microservices application in AKS - Azure Architecture Center | Microsoft Learn](https://learn.microsoft.com/en-us/azure/architecture/microservices/logging-monitoring)

- OpenTelemetry Distro (support for .NET, Node.js, Python, and Java): [Enable Azure Monitor OpenTelemetry for .NET, Java, Node.js, and Python applications - Azure Monitor | Microsoft Learn](https://learn.microsoft.com/en-us/azure/azure-monitor/app/opentelemetry-enable?tabs=aspnetcore)

