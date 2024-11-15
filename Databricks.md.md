# Core Concepts
## Unity Catalog
* https://techcommunity.microsoft.com/t5/fasttrack-for-azure/working-with-unity-catalog-in-azure-databricks/ba-p/3693781
* https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/best-practices

## Spark Fundementals
[Understanding Apache Spark: The Simple Guide to SparkContext vs SparkSession](https://medium.com/@remisharoon/understanding-apache-spark-the-simple-guide-to-sparkcontext-vs-sparksession-d5c79439bd49)

## Workspace Organization
* https://www.databricks.com/blog/2022/03/10/functional-workspace-organization-on-databricks.html
* https://learn.microsoft.com/en-us/azure/databricks/getting-started/concepts#accounts-and-workspaces
* https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/no-isolation-shared
* https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/
* https://learn.microsoft.com/en-us/azure/databricks/admin/
* https://community.databricks.com/t5/data-engineering/relationship-between-databricks-account-and-azure-resources/td-p/9068

## Compute Instances & Sizing
**General**
* https://azure.microsoft.com/en-us/pricing/details/databricks/#instances
* https://learn.microsoft.com/en-us/azure/databricks/cheat-sheet/compute
* https://learn.microsoft.com/en-us/azure/databricks/compute/cluster-config-best-practices#--compute-sizing-examples

**Using Spot Instances**
* [Leverage Unused Compute Capacity for Data + AI With Azure Spot Instances and Azure Databricks](https://www.databricks.com/blog/2021/05/25/leverage-unused-compute-capacity-for-data-ai-with-azure-spot-instances-and-azure-databricks.html)

**Cobalt & ARM Instances**
* [Announcing Azure Cobalt 100 VMs: Powering the Future of Azure Databricks](https://www.databricks.com/blog/announcing-azure-cobalt-100-vms-powering-future-azure-databricks)

## Data Connectivity
[Connect to Amazon S3](https://learn.microsoft.com/en-us/azure/databricks/connect/storage/amazon-s3)

## Cost Management & Billing
* [Pricing system table reference](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/pricing)
* [Best practices for cost optimization](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/cost-optimization/best-practices)

# Networking
## General
https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/on-prem-network

### Control Plane
https://learn.microsoft.com/en-us/azure/databricks/resources/supported-regions#--ip-addresses-and-domains

### Private Endpoints
* https://techcommunity.microsoft.com/t5/azure-architecture-blog/scale-azure-databricks-secure-network-access-to-azure-data-lake/ba-p/4005179

### Worker Nodes
> :bulb:**Note:**
> 
> Azure Databricks launches worker nodes with two private IP addresses each. The node’s primary private IP address hosts Azure Databricks internal traffic. The secondary private IP address is used by the Spark container for intra-cluster communication. This model allows Azure Databricks to provide isolation between multiple compute in the same workspace. More details: https://learn.microsoft.com/en-us/azure/databricks/compute/configure#worker-node-ip-addresses

### Network Troubleshooting
* https://techcommunity.microsoft.com/t5/analytics-on-azure-blog/how-to-capture-tcp-dump-from-azure-databricks-notebook/ba-p/3958590
* https://techcommunity.microsoft.com/t5/azure-paas-blog/custom-dns-server-issues-while-connecting-from-databricks-to/ba-p/3762570

# Security & Platform Administration
* https://learn.microsoft.com/en-us/azure/databricks/cheat-sheet/administration
* https://cms.databricks.com/sites/default/files/2023-03/Azure-Databricks-Security-Best-Practices-and-Threat-Model.pdf
* https://community.snowflake.com/s/article/How-to-turn-off-OCSP-checking-in-Snowflake-client-drivers

## User Management
https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/users

## MSAL & Databricks SDK
[Azure Databricks API Made Easy: Using Azure Service Principal](https://medium.com/datalex/azure-databricks-api-made-easy-using-azure-service-principal-886eafe8d645)

## KeyVault & Secrets Management
**General**
* https://learn.microsoft.com/en-us/azure/databricks/security/secrets/secret-scopes
[Setting up Databricks Secrets with Azure Key Vault](https://www.grahamhindle.com/post/setting-up-databricks-secrets-with-azure-key-vault)

**Service Principals**
* [Manage service principals](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/service-principals)

**dbutils**
* https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-utils#--secrets-utility-dbutilssecrets
* https://docs.databricks.com/en/dev-tools/databricks-utils.html (what is used underneath for secret scopes)

**Misc**
* https://stackoverflow.com/questions/71414233/create-azure-key-vault-backed-secret-scope-in-databricks-with-aad-token
* https://learn.microsoft.com/en-us/answers/questions/768885/cannot-create-azure-key-vault-backed-databricks-se
* https://learn.microsoft.com/en-us/azure/databricks/release-notes/product/2023/april#create-an-azure-key-vault-backed-secret-scope-with-a-service-principal

# Storage & Tiering

* https://learn.microsoft.com/en-us/azure/databricks/delta/history#--configure-data-retention-for-time-travel
* https://www.databricks.com/blog/announcing-general-availability-predictive-optimization

**Vacuum**
* https://learn.microsoft.com/en-us/azure/databricks/delta/vacuum
* https://kb.databricks.com/delta/vacuum-best-practices-on-delta-lake

**Tiering**
* https://learn.microsoft.com/en-us/azure/databricks/optimizations/archive-delta

**ADLS & Managed Identity**
Steps to how to set up manage identity to authenticate to ADLS:
* Create an ADLS account to be use only for metastore in one region. Create a conatiner, call it metadata.
* Create Access Connector for Databricks through portal. Use same region as ADLS. [Use Azure managed identities in Unity Catalog to access storage - Azure Databricks | Microsoft Learn](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/azure-managed-identities)
* Give access connector Storage Data Contributor access to ADLS. If ADLS is through a firewall, add Microsoft.Databricks/accessConnectors in Resource instances to connect through the network.
* Create the metastore in Unity Catalog through the Databricks Account: [Create a Unity Catalog metastore - Azure Databricks | Microsoft Learn](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/create-metastore)
* Create credential through Catalog explorer, you need a name and connector id.
* Create external location through Catalog explorer, you need credential name, [Create an external location - Azure Databricks | Microsoft Learn](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/external-locations)
* Make sure ADF managed identity is a contributor in Databricks workspace. Then, give read/write files priviledges to external location.
* To read/write just point to adls path, no need for spark config

# Monitoring & Logging
## Logging & Diagnostics

**Diagnostic logs**
* [Diagnostic log reference](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs)

**DBFS events**
* [DBFS events](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs#dbfs)
* [Use audit logging to monitor activity](https://learn.microsoft.com/en-us/azure/databricks/dbfs/dbfs-root#use-audit-logging-to-monitor-activity)

# Automation
## Terraform
* https://techcommunity.microsoft.com/t5/fasttrack-for-azure/integrating-terraform-and-azure-devops-to-manage-azure/ba-p/3295414
* https://medium.com/@sanghaviguptaa/setting-up-azure-databricks-workspace-with-vnet-injection-using-terraform-53fd15f4efd7

## Labs
* https://github.com/mahes-a/Azure-Databricks-Data-Engineering-and-Governance/tree/main
- https://github.com/mddazure/databricks-lab

## Usage & Analytics
https://docs.databricks.com/en/_extras/notebooks/source/usage-delivery-analysis-dashboard.html

# Reference Architectures
* [Machine Learning at Scale with Databricks and Kubernetes](https://techcommunity.microsoft.com/t5/ai-machine-learning-blog/machine-learning-at-scale-with-databricks-and-kubernetes/ba-p/3056539)