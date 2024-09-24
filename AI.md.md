# Azure AI Services
* [Available Azure AI services](https://learn.microsoft.com/en-us/azure/ai-services/what-are-ai-services#available-azure-ai-services)

## SDKs
**AML**
* [MachineLearningWorkspaceData Class](https://learn.microsoft.com/en-us/dotnet/api/azure.resourcemanager.machinelearning.machinelearningworkspacedata?view=azure-dotnet)

# Compute
## Compute in AML
**Compute Instances**
* [Tutorial: Create resources you need to get started](https://learn.microsoft.com/en-us/azure/machine-learning/quickstart-create-resources?view=azureml-api-2#create-a-compute-instance)
* [What is an Azure Machine Learning compute instance?](https://learn.microsoft.com/en-us/azure/machine-learning/concept-compute-instance?view=azureml-api-2)

**Compute Targets**
[What are compute targets in Azure Machine Learning?](https://learn.microsoft.com/en-us/azure/machine-learning/concept-compute-target?view=azureml-api-2#azure-machine-learning-compute-managed)

**AML Compute**
* [CLI (v2) compute cluster (AmlCompute) YAML schema](https://learn.microsoft.com/en-us/azure/machine-learning/reference-yaml-compute-aml?view=azureml-api-2)
* [AmlCompute Class](https://learn.microsoft.com/en-us/python/api/azureml-core/azureml.core.compute.amlcompute%28class%29?view=azure-ml-py)
* [az ml compute](https://learn.microsoft.com/en-us/cli/azure/ml/compute?view=azure-cli-latest#az-ml-compute-create)


# Networking in Azure AI Services
## General
* [Configure Azure AI services virtual networks](https://learn.microsoft.com/en-us/azure/ai-services/cognitive-services-virtual-networks?tabs=portal)

## OpenAI
* [Azure OpenAI Private Endpoints: Connecting Across VNET’s](https://techcommunity.microsoft.com/t5/azure-architecture-blog/azure-openai-private-endpoints-connecting-across-vnet-s/ba-p/3913325)
* [Securely use Azure OpenAI On Your Data](https://learn.microsoft.com/en-us/azure/ai-services/openai/how-to/use-your-data-securely#disable-public-network-access-1)

## Azure AI Search
* [Configure an IP firewall for Azure AI Search](https://learn.microsoft.com/en-us/azure/search/service-configure-firewall)


## AML Workspace
* [Workspace Managed Virtual Network Isolation](https://learn.microsoft.com/en-us/azure/machine-learning/how-to-managed-network?view=azureml-api-2&tabs=azure-cli)

**Managing Outbound Rules**
* [Manage outbound rules](https://learn.microsoft.com/en-us/azure/machine-learning/how-to-managed-network?view=azureml-api-2&tabs=azure-cli#manage-outbound-rules)

**Configure Image Builds**
* https://learn.microsoft.com/en-us/azure/machine-learning/how-to-managed-network?view=azureml-api-2&tabs=azure-cli#configure-image-builds

**Troubleshooting Connectivity Problems**
* [Troubleshoot private endpoint connection problems](https://learn.microsoft.com/en-us/azure/machine-learning/how-to-troubleshoot-secure-connection-workspace?view=azureml-api-2)

## Azure OpenAI & Azure AI Search
* [How do I make a secure connection from Azure OpenAI to an Azure Search instance?](https://stackoverflow.com/questions/77861840/how-do-i-make-a-secure-connection-from-azure-openai-to-an-azure-search-instance)
* [Apply Azure AI Search Private Endpoint Request for Azure OpenAI on Your Data](https://forms.office.com/pages/responsepage.aspx?id=v4j5cvGGr0GRqy180BHbRw_T3EIZ1KNCuv_1duLJBgpUMUcwV1Y5QjI3UTVTMkhSVUo3R09NNVQxSyQlQCN0PWcu)

## Tools & Resources
* https://github.com/unit-mesh/auto-dev

**General Repos for Data & AI use cases**
* https://github.com/mahes-a?tab=repositories

## Whitepapers
* https://arxiv.org/pdf/2403.08299.pdf

# Machine Learning
* [What are compute targets in Azure Machine Learning?](https://learn.microsoft.com/en-us/azure/machine-learning/concept-compute-target?view=azureml-api-1)
* [Computes](https://learn.microsoft.com/en-us/azure/machine-learning/concept-azure-machine-learning-architecture?view=azureml-api-1#compute-targets)
* [Manage and increase quotas and limits for resources with Azure Machine Learning](https://learn.microsoft.com/en-us/azure/machine-learning/how-to-manage-quotas?view=azureml-api-2)

## Networking in Machine Learning Studio
**Managed VNet**
* https://learn.microsoft.com/en-us/azure/machine-learning/how-to-managed-network?view=azureml-api-2&tabs=azure-cli#managed-virtual-network-architecture
* [Managed Virtual Network Architecture](https://learn.microsoft.com/en-us/azure/machine-learning/how-to-managed-network?view=azureml-api-2&tabs=azure-cli#managed-virtual-network-architecture)

> Note: The managed VNet is automatically provisioned when you create a compute instance. To reduce the wait time and avoid potential timeout errors, we recommend manually provisioning the managed network.
[Manually provision a managed VNet](https://learn.microsoft.com/en-us/azure/machine-learning/how-to-managed-network?view=azureml-api-2&tabs=azure-cli#manually-provision-a-managed-vnet)

**General Networking**
* [Secure Azure Machine Learning workspace resources using virtual networks (VNets)](https://learn.microsoft.com/en-us/azure/machine-learning/how-to-network-security-overview?view=azureml-api-2)
* [Limitations](https://learn.microsoft.com/en-us/azure/machine-learning/how-to-managed-network?view=azureml-api-2&tabs=portal#limitations)
[Secure Your Machine Learning Workspace with Virtual Network](https://techcommunity.microsoft.com/t5/azure-networking-blog/secure-your-machine-learning-workspace-with-virtual-network/ba-p/4041901)

**DNS & Private Endpoints**
* [Private endpoints that are currently supported](https://learn.microsoft.com/en-us/azure/machine-learning/how-to-managed-network?view=azureml-api-2&tabs=portal#private-endpoints)
* [How to use your workspace with a custom DNS server](https://learn.microsoft.com/en-us/azure/machine-learning/how-to-custom-dns?view=azureml-api-2&tabs=azure-portal#dns-on-premises)
* [Azure services DNS zone configuration for AI + Machine Learning](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-dns?view=azureml-api-2#ai--machine-learning)

**Accelerated Networking**
* You can SSH/RDP into the VM from ML Studio and verify if accelerated networking is enabled: 
https://learn.microsoft.com/en-us/azure/virtual-network/create-vm-accelerated-networking-cli?tabs=linux#confirm-that-accelerated-networking-is-enabled
<img width="507" alt="image" src="https://github.com/user-attachments/assets/2ef15b6a-ed53-4dae-ab0b-5dbc211f3773">

## Model Catalog
* https://learn.microsoft.com/en-us/azure/machine-learning/concept-model-catalog?view=azureml-api-2

## Compute Targets
* [Create or attach a compute target](https://learn.microsoft.com/en-us/azure/machine-learning/how-to-train-with-custom-image?view=azureml-api-1#create-or-attach-a-compute-target)

## AKS
* [Azure Machine Learning inference router and connectivity requirements](https://learn.microsoft.com/en-us/azure/machine-learning/how-to-kubernetes-inference-routing-azureml-fe?view=azureml-api-2#autoscaling)
* [Autoscaling](https://learn.microsoft.com/en-us/azure/machine-learning/how-to-kubernetes-inference-routing-azureml-fe?view=azureml-api-2#autoscaling)
* [Troubleshoot Kubernetes Compute](https://learn.microsoft.com/en-us/azure/machine-learning/how-to-troubleshoot-kubernetes-compute?view=azureml-api-2)

## Image Builds
> When the Azure Container Registry for your workspace is behind a virtual network, it can't be used to directly build Docker images. Instead, configure your workspace to use a compute cluster or compute instance to build images. Currently there isn't a way to set the image build compute from the Azure portal. Use the Azure CLI or Python SDK. [Configure image builds](https://learn.microsoft.com/en-us/azure/machine-learning/how-to-managed-network?view=azureml-api-2&tabs=portal#configure-image-builds)

## Automation / CLI
**Github Repos**
* [azureml-examples](https://github.com/Azure/azureml-examples/tree/main/cli/jobs)
**CLI**
* [az ml compute](https://learn.microsoft.com/en-us/cli/azure/ml/compute?view=azure-cli-latest)

