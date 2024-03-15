# Tenant and Subscription Management

Managing Azure tenants and subscriptions is crucial for the organization of resources, access management, and billing within the Azure ecosystem.

## Subscription Creation

Creating Azure subscriptions can be done programmatically or through the Azure portal. Different methods are suitable for different scenarios, such as for Enterprise Agreements or for individual developers and test environments.

### Programmatic Creation
- **Azure Enterprise Agreement Subscriptions**: Subscriptions under an Enterprise Agreement can be created using the latest APIs provided by Microsoft.
  - [Programmatically create Azure Enterprise Agreement subscriptions with the latest APIs](https://learn.microsoft.com/en-us/azure/cost-management-billing/manage/programmatically-create-subscription-enterprise-agreement?tabs=rest)
  - [Terraform `azurerm_subscription` resource](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/subscription)

### Enterprise Agreement (EA) Roles
- Understanding the administrative roles within an Enterprise Agreement is important for managing subscriptions and billing.
  - [Understand admin roles for Enterprise Agreements in Azure](https://learn.microsoft.com/en-us/azure/cost-management-billing/manage/ea-portal-administration)

### General Notes
- An EA account owner is no longer required to have an email address; they just need to be an Entra ID user. Activation can be done directly in the Azure portal.

## Subscription Types

Azure offers a variety of subscription types to cater to different organizational needs, from enterprise-scale to individual use cases.

### General Terminology
- [Subscriptions, licenses, accounts, and tenants for Microsoft's cloud offerings](https://learn.microsoft.com/en-us/microsoft-365/enterprise/subscriptions-licenses-accounts-and-tenants-for-microsoft-cloud-offerings)

### Enterprise Dev/Test
- [Enterprise Dev/Test Offer Details](https://azure.microsoft.com/en-us/pricing/offers/ms-azr-0148p/): Different from the monthly credit for Visual Studio subscribers, this provides a reduced rate for enterprise-scale development and testing.

### Visual Studio Dev/Test Benefits
- [Start using individual Azure Dev/Test credit](https://learn.microsoft.com/en-us/azure/devtest/offer/start-using-individual-credit)
- [Azure Dev/Test eligible credits in subscriptions - Visual Studio Subscription](https://learn.microsoft.com/en-us/azure/devtest/offer/concepts-security-governance-devtest)

## Governance

Effective governance of Azure subscriptions is necessary to maintain compliance and control over the cloud environment.

### Subscription Governance
- [Block users from creating Azure subscriptions](https://stackoverflow.com/questions/how-block-user-from-creating-azure-subscription)
- [Visual Studio Subscription Support](https://visualstudio.microsoft.com/support/)

## GitHub Repositories
- [Azure Governance Best Practices](https://github.com/Azure/azure-policy): This repository contains examples and best practices for implementing Azure Policy to manage and govern your subscriptions and resources.
