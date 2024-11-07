# Core Concepts
## Compute in AML
**Compute Instances**
* [Tutorial: Create resources you need to get started](https://learn.microsoft.com/en-us/azure/machine-learning/quickstart-create-resources?view=azureml-api-2#create-a-compute-instance)
* [What is an Azure Machine Learning compute instance?](https://learn.microsoft.com/en-us/azure/machine-learning/concept-compute-instance?view=azureml-api-2)

**SSH**
* [az ml compute connect-ssh](https://learn.microsoft.com/en-us/cli/azure/ml/compute?view=azure-cli-latest#az-ml-compute-connect-ssh)

**Compute Targets**
[What are compute targets in Azure Machine Learning?](https://learn.microsoft.com/en-us/azure/machine-learning/concept-compute-target?view=azureml-api-2#azure-machine-learning-compute-managed)

**AML Compute**
* [CLI (v2) compute cluster (AmlCompute) YAML schema](https://learn.microsoft.com/en-us/azure/machine-learning/reference-yaml-compute-aml?view=azureml-api-2)
* [AmlCompute Class](https://learn.microsoft.com/en-us/python/api/azureml-core/azureml.core.compute.amlcompute%28class%29?view=azure-ml-py)
* [az ml compute](https://learn.microsoft.com/en-us/cli/azure/ml/compute?view=azure-cli-latest#az-ml-compute-create)

## Security Recommendations
* [Azure Machine Learning best practices for enterprise security](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/azure-best-practices/ai-machine-learning-enterprise-security)

## Model Catalog
* [Model Catalog and Collections](https://learn.microsoft.com/en-us/azure/machine-learning/concept-model-catalog?view=azureml-api-2)

## Authentication in AML
* [Set up authentication for Azure Machine Learning resources and workflows](https://learn.microsoft.com/en-us/azure/machine-learning/how-to-setup-authentication?view=azureml-api-2&tabs=sdk#use-interactive-authentication)

## AML Base Images & Environments
* [What are Azure Machine Learning environments?](https://learn.microsoft.com/en-us/azure/machine-learning/concept-environments?view=azureml-api-2)
* [Azure Machine Learning base images](https://github.com/Azure/AzureML-Containers)

# Additional Resources
## Labs, guides and cheetsheets
* [Explore developer tools for workspace interaction](https://microsoftlearning.github.io/mslearn-azure-ml/Instructions/02-Explore-developer-tools.html#create-a-compute-instance-with-the-azure-cli)
* [AminSaied-AML](https://aminsaied.github.io/docs/category/azure-ml)
* [Python Cheat Sheet](https://azure.github.io/azureml-cheatsheets/docs/cheatsheets/python/v1/cheatsheet)


# Operations
## Troubleshooting
* [Troubleshooting environment issues](https://learn.microsoft.com/en-us/azure/machine-learning/how-to-troubleshoot-environments?view=azureml-api-2)

**Conda Issues**
* Issue: In some cases a customer might get a 429 licensing error when building their environment. The problem is that some dependencies are being downloaded from the default channel and that is blocker for some enterprises since they dont have a license. This can be addressed by using the conda-forge (which was already being used) and also a nodefaults channel, which forces to always use conda-forge.