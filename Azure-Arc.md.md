# Architecture & Key Components
## Arc Architecture
* [Reference Architecture](https://learn.microsoft.com/en-us/azure/architecture/hybrid/azure-arc-hybrid-config)

## Multicloud Connector
* [What is Multicloud connector enabled by Azure Arc](https://learn.microsoft.com/en-us/azure/azure-arc/multicloud-connector/overview#pricing)

## Extensions
[VM Extensions](https://learn.microsoft.com/en-us/azure/azure-arc/servers/manage-vm-extensions)

## Agent Security
* https://learn.microsoft.com/en-us/azure/azure-arc/servers/security-overview

## Monitoring & Logging
* [Deployment options for Azure Monitor agent on Azure Arc-enabled servers](https://learn.microsoft.com/en-us/azure/azure-arc/servers/concept-log-analytics-extension-deployment)

* [Why do I need to install the Azure Arc Connected Machine agent to use Azure Monitor Agent?](https://learn.microsoft.com/en-us/azure/azure-monitor/agents/agents-overview#why-do-i-need-to-install-the-azure-arc-connected-machine-agent-to-use-azure-monitor-agent)

**Logging**
[Upload logs to Azure Monitor (Arc-enabled data services)](https://learn.microsoft.com/en-us/azure/azure-arc/data/upload-logs?tabs=linux)

## Security
**General**
* [Onboard to Azure Arc with Security in Mind](https://techcommunity.microsoft.com/t5/security-compliance-and-identity/onboard-to-azure-arc-with-security-in-mind/ba-p/4114267)

**Remote Access**
* [Configuration and remote access](https://learn.microsoft.com/en-us/azure/azure-arc/servers/security-machine-configuration#windows-admin-center)

**Agent Security**
* [agent-security-and-permissions](https://learn.microsoft.com/en-us/azure/azure-arc/servers/security-overview#agent-security-and-permissions)

## IAM
* [Identity and access management for Azure Arc-enabled servers](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/scenarios/hybrid/arc-enabled-servers/eslz-identity-and-access-management)

**Required Roles & Permissions**
* [Azure Connected Machine Onboarding](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/management-and-governance#azure-connected-machine-onboarding)
* [Azure Connected Machine Resource Administrator](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/management-and-governance#azure-connected-machine-resource-administrator)
* **Patching Specific** [Scheduled Patching Contributor](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/management-and-governance#scheduled-patching-contributor)

* [Roles and permissions in Azure Update Manager](https://learn.microsoft.com/en-us/azure/update-manager/roles-permissions#scheduled-patching-maintenance-configuration-related-permissions)

## Governance & Patch Management
**Patching**
* [Automate your patching using Azure Arc and Azure Automation](https://techcommunity.microsoft.com/t5/manufacturing/automate-your-patching-using-azure-arc-and-azure-automation/ba-p/3214141)
* [Patch management for your hybrid resources](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/scenarios/hybrid/arc-enabled-servers/eslz-management-and-monitoring-arc-server#patch-management-for-your-hybrid-resources)

**Azure Machine Configuration**
* [Understanding Azure Machine Configuration](https://learn.microsoft.com/en-us/azure/governance/machine-configuration/overview)
[How to develop a custom machine configuration package](https://learn.microsoft.com/en-us/azure/governance/machine-configuration/how-to/develop-custom-package/overview)

**SQL Specific**
* [Automated Patching for SQL Server on Azure virtual machines](https://learn.microsoft.com/en-us/azure/azure-sql/virtual-machines/windows/automated-patching?view=azuresql)

## Misc
**Field Notes**
* [Azure Arc-enabled SQL Server data collection and reporting - SQL Server | Microsoft Learn](https://nam06.safelinks.protection.outlook.com/?url=https%3A%2F%2Flearn.microsoft.com%2Fen-us%2Fsql%2Fsql-server%2Fazure-arc%2Fdata-collection%3Fview%3Dsql-server-ver16&data=05%7C01%7Comarhaq%40microsoft.com%7C330a1b93d37f4a3311a108db782be6e4%7C72f988bf86f141af91ab2d7cd011db47%7C1%7C0%7C638235902173918240%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000%7C%7C%7C&sdata=RZH%2FopnNK1X%2BNUQr%2By%2FsTE0PXXy%2F78Wqp%2FwHRHF50Tg%3D&reserved=0) (has all the details about the type of data we collect and export to Azure)

* Arc agent is running as a Windows service on the box. Its nothing something that runs somewhere in cloud and connects to the SQL Server.