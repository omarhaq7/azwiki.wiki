# Entra ID
## Blogs
**General Blogs**
* https://entra.news/
* https://techcommunity.microsoft.com/t5/microsoft-security-experts-blog/welcome-to-the-microsoft-defender-experts-ninja-hub/ba-p/4061509

**Mapping AWS IAM Concepts to Azure**
* [Mapping AWS IAM concepts to similar ones in Azure](https://techcommunity.microsoft.com/t5/fasttrack-for-azure/mapping-aws-iam-concepts-to-similar-ones-in-azure/ba-p/3612216)

## User Management
* [Convert external users to internal users](https://learn.microsoft.com/en-us/entra/identity/users/convert-external-users-internal)

## Entra ID Overview & Deep Dive Docs
* https://learn.microsoft.com/en-us/entra/architecture/secure-fundamentals
* https://charbelnemnom.com/mastering-microsoft-entra-id/#google_vignette

## External Collaboration (External ID)
**Security Best Practices**
* [Allow or block B2B collaboration with organizations](https://learn.microsoft.com/en-us/entra/external-id/allow-deny-list#set-the-allow-or-blocklist-policy-in-the-portal)

## Smart Lockout
* [Protect user accounts from attacks with Microsoft Entra smart lockout](https://learn.microsoft.com/en-us/entra/identity/authentication/howto-password-smart-lockout)

# Managed Identities & Workload Identities
## Overview & Key Concepts
**General**
* [What are managed identities for Azure resources?](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview#managed-identity-types)
* https://www.cloud-architekt.net/entra-workload-id-introduction-and-delegation/
[Connecting from your application to resources without handling credentials](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview-for-developers?tabs=dotnet)

*System vs User-assigned**
* [Choosing system or user-assigned managed identities](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/managed-identity-best-practice-recommendations#choosing-system-or-user-assigned-managed-identities)

**User-assigned**
[Manage user-assigned managed identities](Choosing system or user-assigned managed identities)

**Deep Dives & Trainings**
[https://www.youtube.com/watch?v=rC1TV0_sIrM](https://www.youtube.com/watch?v=rC1TV0_sIrM)

**Signing in using Managed Identities**
* [Sign into Azure with a managed identity using the Azure CLI](https://learn.microsoft.com/en-us/cli/azure/authenticate-azure-cli-managed-identity)

## MSAL & Managed Identities
* [Using Managed Identities with MSAL](https://learn.microsoft.com/en-us/entra/msal/python/advanced/managed-identity)

## Service Principals and App Registrations
* [Convert single-tenant app to multitenant on Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity-platform/howto-convert-app-to-be-multi-tenant)
* [Troubleshoot common problems adding or removing an application to Microsoft Entra ID](https://learn.microsoft.com/en-us/troubleshoot/azure/entra/entra-id/app-integration/troubleshoot-adding-apps#i-want-to-delete-an-application-but-the-delete-button-is-disabled)
* [Unable to delete an application due to disabled Delete button](https://learn.microsoft.com/en-us/troubleshoot/azure/entra/entra-id/app-integration/unable-delete-app)
* [Application and service principal objects in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity-platform/app-objects-and-service-principals?tabs=browser)
* [Plan your line of business application registration strategy](https://learn.microsoft.com/en-us/training/modules/implement-app-registration/2-plan-your-line-business-application-registration-strategy)
* [App Registration vs Enterprise Applications](https://learn.microsoft.com/en-us/answers/questions/270680/app-registration-vs-enterprise-applications)


## Best Practices / Governance
* https://learn.microsoft.com/en-us/entra/architecture/secure-best-practices
* https://learn.microsoft.com/en-us/entra/fundamentals/users-default-permissions#restrict-member-users-default-permissions
* https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/tenant-restrictions
* https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/design-area/resource-org-subscriptions#tenant-transfer-restriction-design-considerations
* https://learn.microsoft.com/en-us/azure/cost-management-billing/manage/manage-azure-subscription-policy#available-subscription-policy-settings

### MFA Enforcement
* https://learn.microsoft.com/en-us/azure/defender-for-cloud/multi-factor-authentication-enforcement

Misc Items
* [Microsoft Entra identity management and access management for AWS](https://learn.microsoft.com/en-us/azure/architecture/reference-architectures/aws/aws-azure-ad-security)

## Entra ID Workbooks
* https://emsroute.com/2023/07/06/ca-policy-gap-analyzer-workbook-01/

# Conditional Access
## Tools
* https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-report-only
* https://learn.microsoft.com/en-us/entra/identity/conditional-access/what-if-tool
## Common Policies
* https://learn.microsoft.com/en-us/entra/identity/conditional-access/howto-conditional-access-policy-compliant-device

**Conditional access for workload identities**
* https://learn.microsoft.com/en-us/entra/identity/conditional-access/workload-identity

# RBAC
## Fundamentals
[Azure Authorization – The Basics](https://journeyofthegeek.com/2024/05/10/azure-authorization-azure-rbac-delegation/)
## Roles
* [Azure RBAC documentation](https://learn.microsoft.com/en-us/azure/role-based-access-control/)
* https://learn.microsoft.com/en-us/azure/role-based-access-control/rbac-and-directory-admin-roles
## RBAC Conditions
* [Delegate Azure role assignment management to others with conditions](https://learn.microsoft.com/en-us/azure/role-based-access-control/delegate-role-assignments-portal?tabs=template)
* [Azure Authorization – Azure RBAC Delegation](https://journeyofthegeek.com/2024/05/10/azure-authorization-azure-rbac-delegation/)
## Emergency / Break Glass
* https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/security-emergency-access

## PIM
**PIM Automation**
* [Microsoft.Authorization roleEligibilityScheduleRequests](https://learn.microsoft.com/en-us/azure/templates/microsoft.authorization/2020-10-01-preview/roleeligibilityschedulerequests?pivots=deployment-language-arm-template)
* [Assigning PIM Azure RBAC permissions using Terraform and ARM template](https://goodworkaround.com/2021/10/14/assigning-pim-azure-rbac-permissions-using-terraform-and-arm-template/)

## Classic Administrators
https://learn.microsoft.com/en-us/azure/role-based-access-control/classic-administrators?tabs=azure-resource-graph#list-classic-administrators

# Application IAM Using Entra
## App Roles & API Protection
* [Add app roles to your application and receive them in the token](https://learn.microsoft.com/en-us/entra/identity-platform/howto-add-app-roles-in-apps)
* [Protected web API: App registration](https://learn.microsoft.com/en-us/entra/identity-platform/scenario-protected-web-api-app-registration)

## Group Claims for Applications
* [Configure group claims for applications by using Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-fed-group-claims)

# Global Secure Access 
[What is Global Secure Access](https://learn.microsoft.com/en-us/entra/global-secure-access/overview-what-is-global-secure-access)

# Cybersecurity 
* [Hunting in Azure subscriptions](https://techcommunity.microsoft.com/t5/microsoft-security-experts-blog/hunting-in-azure-subscriptions/ba-p/4125875)
* [Token tactics: How to prevent, detect, and respond to cloud token theft](https://www.microsoft.com/en-us/security/blog/2022/11/16/token-tactics-how-to-prevent-detect-and-respond-to-cloud-token-theft/)