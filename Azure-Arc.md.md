Multicloud Connector
* [What is Multicloud connector enabled by Azure Arc](https://learn.microsoft.com/en-us/azure/azure-arc/multicloud-connector/overview#pricing)


## Extensions
[VM Extensions](https://learn.microsoft.com/en-us/azure/azure-arc/servers/manage-vm-extensions)

## Agent Security
* https://learn.microsoft.com/en-us/azure/azure-arc/servers/security-overview

## Monitoring Agent
[Why do I need to install the Azure Arc Connected Machine agent to use Azure Monitor Agent?](https://learn.microsoft.com/en-us/azure/azure-monitor/agents/agents-overview#why-do-i-need-to-install-the-azure-arc-connected-machine-agent-to-use-azure-monitor-agent)

## Security
**Agent Security**
* [agent-security-and-permissions](https://learn.microsoft.com/en-us/azure/azure-arc/servers/security-overview#agent-security-and-permissions)

**Field Notes**
* [Azure Arc-enabled SQL Server data collection and reporting - SQL Server | Microsoft Learn](https://nam06.safelinks.protection.outlook.com/?url=https%3A%2F%2Flearn.microsoft.com%2Fen-us%2Fsql%2Fsql-server%2Fazure-arc%2Fdata-collection%3Fview%3Dsql-server-ver16&data=05%7C01%7Comarhaq%40microsoft.com%7C330a1b93d37f4a3311a108db782be6e4%7C72f988bf86f141af91ab2d7cd011db47%7C1%7C0%7C638235902173918240%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000%7C%7C%7C&sdata=RZH%2FopnNK1X%2BNUQr%2By%2FsTE0PXXy%2F78Wqp%2FwHRHF50Tg%3D&reserved=0) (has all the details about the type of data we collect and export to Azure)

* Arc agent is running as a Windows service on the box. Its nothing something that runs somewhere in cloud and connects to the SQL Server.