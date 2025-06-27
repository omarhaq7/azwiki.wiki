# GitHub
## Repo Setup & AuthN
* ```git remote set-url origin https://<username>:<PAT>/<reponame>```

## Authentication
**General**
* [Types of GitHub accounts](https://docs.github.com/en/enterprise-cloud@latest/get-started/learning-about-github/types-of-github-accounts#enterprise-managed-users)
* [Preventing unauthorized access](https://docs.github.com/en/enterprise-cloud@latest/authentication/keeping-your-account-and-data-secure/preventing-unauthorized-access)
* [About Enterprise Managed Users](https://docs.github.com/en/enterprise-cloud@latest/admin/managing-iam/understanding-iam-for-enterprises/about-enterprise-managed-users)

**SAML & SSO**
* [About authentication with SAML single sign-on](https://docs.github.com/en/enterprise-cloud@latest/authentication/authenticating-with-saml-single-sign-on/about-authentication-with-saml-single-sign-on)

**OIDC**
* [Azure access from GitHub and GitLab pipelines - without secrets](https://techcommunity.microsoft.com/t5/fasttrack-for-azure/azure-access-from-github-and-gitlab-pipelines-without-secrets/ba-p/3858885)
* [Passwordless deployments to the cloud](https://github.blog/2023-01-11-passwordless-deployments-to-the-cloud/)
* [Avoid Static Credentials in Your GitHub Workflows](https://medium.com/kpmg-uk-engineering/avoid-static-credentials-in-your-github-workflows-880304d77c23)

> Note: [Federated identity credentials support for wildcards - not supported](https://github.com/Azure/azure-workload-identity/issues/373)

**Conditional Access**
* [About support for your IdP's Conditional Access Policy](https://docs.github.com/en/enterprise-cloud@latest/admin/identity-and-access-management/configuring-authentication-for-enterprise-managed-users/about-support-for-your-idps-conditional-access-policy)


# SDKs & REST APIs
## REST API Specifications
* https://github.com/Azure/azure-rest-api-specs/tree/2405b7ed0c5c9170995121e0b436504657688b7c/specification
* [azure-rest-api-specs](https://github.com/Azure/azure-rest-api-specs)
* [specifications](https://github.com/Azure/azure-rest-api-specs/tree/2405b7ed0c5c9170995121e0b436504657688b7c/specification)

**AKS Example**
* [AKS Example for Maintenance](https://github.com/Azure/azure-rest-api-specs/blob/2405b7ed0c5c9170995121e0b436504657688b7c/specification/containerservice/resource-manager/Microsoft.ContainerService/aks/preview/2023-08-02-preview/managedClusters.json#L4003)

## SDKs & Code Samples
* [Azure developer documentation](https://learn.microsoft.com/en-us/azure/developer/)

**Python**
* [python-azure-sdk-overview](https://learn.microsoft.com/en-us/azure/developer/python/sdk/azure-sdk-overview)
* [python code samples](https://github.com/Azure-Samples/azure-samples-python-management/tree/main/samples)
- https://github.com/manicminer/hamilton (light weight package for GO / GraphAPI)

**JavaScript**
* [Azure SDK for JavaScript](https://azure.github.io/azure-sdk-for-js/)

## Postman
- [Postman Configuration Example on Azure](https://github.com/microsoft/MTC_AzurePolicySamples/tree/master/Lab1#lab-1--configure-services-and-use-postman)

# Utils
**General Utilites**
[yq (lightweight and portable command-line YAML, JSON and XML processor)](https://github.com/mikefarah/yq/#install) 

# Azure DevOps
## Variable Groups
https://learn.microsoft.com/en-us/azure/devops/pipelines/library/variable-groups?view=azure-devops&tabs=yaml#link-secrets-from-an-azure-key-vault

## Tasks
https://github.com/microsoft/azure-pipelines-terraform/tree/main/Tasks/TerraformTask/TerraformTaskV4
https://github.com/microsoft/azure-pipelines-terraform/tree/main/Tasks/TerraformInstaller/TerraformInstallerV1

# Azure Developer CLI
* [AZD Template Library](https://azure.github.io/awesome-azd/)
* https://learn.microsoft.com/en-us/azure/developer/azure-developer-cli/
* https://learn.microsoft.com/en-us/azure/developer/azure-developer-cli/make-azd-compatible

# DevBox & Dev Environments
* https://devportal.microsoft.com/
[Why choose Microsoft Dev Box?](https://techcommunity.microsoft.com/t5/fasttrack-for-azure/why-choose-microsoft-dev-box/ba-p/3726909)
* [Accelerate developer onboarding with the configuration-as-code customization in Microsoft Dev Box](https://techcommunity.microsoft.com/t5/microsoft-developer-community/accelerate-developer-onboarding-with-the-configuration-as-code/ba-p/4062416)

**GitHub Repos**
* [Dev Center Examples by Microsoft](https://github.com/microsoft/devcenter-examples/tree/main)
* [Deploy a Dev Box service with customized image](https://github.com/luxu-ms/Devbox-ADE-Infra/tree/customized-image?tab=readme-ov-file)
* https://github.com/ahelland/azure-dev-center