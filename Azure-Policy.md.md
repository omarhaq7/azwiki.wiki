# Azure Policy

Azure Policy helps to enforce organizational standards and to assess compliance at scale.

## Overview and Best Practices

- **Overview of Microsoft cloud security benchmark** - [Microsoft Learn](https://learn.microsoft.com/en-us/security/benchmark/azure/overview)
- **Azure security baseline for Azure Policy** - [Microsoft Learn](https://learn.microsoft.com/en-us/security/benchmark/azure/baselines/azure-policy-security-baseline)

## Tools & Resources

- **List of built-in policies and initiatives** - [Azure Policy](https://learn.microsoft.com/en-us/azure/governance/policy/samples/built-in-policies)
- **Official Azure Policy GitHub repo** - [azure-policy](https://github.com/Azure/azure-policy)
- **Policy explorer tool** - [AzPolicyAdvertizer Pro](https://www.azadvertizer.net/)

## Remediation and Exemption

- **Remediate non-compliant resources** - [Azure Policy](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/remediation)
- **Details of the policy exemption structure** - [Microsoft Learn](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/exemption-structure)

## Policy-as-Code / Terraform

- **Manage Azure Policy with Terraform** - [Brendan Thompson](https://brendanthompson.com.au/articles/manage-azure-policy-with-terraform/)

## Azure Policy for AKS
* https://www.kristhecodingunicorn.com/post/aks-azure-policy/

## Enterprise-Scale Policies

- **Policies included in ALZ reference implementation** - [Azure/Enterprise-Scale Wiki](https://github.com/Azure/Enterprise-Scale/wiki/ALZ-Policies)

## Regulatory Compliance Controls
https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/security-controls-policy

## Automation
* To get around the policy scan delay you can trigger a policy scan via CLI ```az policy state trigger-scan ```
* Reference: https://learn.microsoft.com/en-us/cli/azure/policy/state?view=azure-cli-latest#az-policy-state-trigger-scan

### Scripts
https://github.com/guidemetothemoon/tech-utils/blob/main/scripts/azure-policy/Get-Policy-Assignments-In-Category.ps1

## Examples and Tools

- **AzurePolicyTestFramework** - [GitHub Repository](https://github.com/microsoft/AzurePolicyTestFramework)
- **Community policies** - [Azure/Community-Policy](https://github.com/Azure/Community-Policy)