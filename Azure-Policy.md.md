# Azure Policy

Azure Policy helps to enforce organizational standards and to assess compliance at scale.

## Overview and Best Practices

**General**
- **Azure Policy Index** - [Azure Policy Index & Samples](https://learn.microsoft.com/en-us/azure/governance/policy/samples/)
* [Azure Policy Glossary](https://learn.microsoft.com/en-us/azure/governance/policy/policy-glossary?WT.mc_id=AZ-MVP-5004598)
- **Overview of Microsoft cloud security benchmark** - https://learn.microsoft.com/en-us/security/benchmark/azure/overview
- **Azure security baseline for Azure Policy** - https://learn.microsoft.com/en-us/security/benchmark/azure/baselines/azure-policy-security-baseline

## Key Concepts
**Overrides & Exemptions Explained**
* [Overrides & Exemptions Explained](https://www.azuregovernanceguard.com/?p=323)

**Remediation and Exemption**
- **Remediate non-compliant resources** - [Azure Policy](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/remediation)
- **Details of the policy exemption structure** - [Microsoft Learn](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/exemption-structure)

**Governing Policies (Monitoring & Alerting for Policy Changes)**
* [How do I govern my Governance (policies)](https://www.azuregovernanceguard.com/?p=412)

### Security policies in Defender for Cloud
Security standards in Defender for Cloud come from these sources:

* Microsoft cloud security benchmark (MCSB): The MCSB standard is applied by default when you onboard Defender for Cloud to a management group or subscription. Your [secure score](https://learn.microsoft.com/en-us/azure/defender-for-cloud/secure-score-security-controls) is based on assessment against some MCSB recommendations.

* Regulatory compliance standards: When you enable one or more [Defender for Cloud plans](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-cloud-introduction), you can add standards from a wide range of predefined regulatory compliance programs.

* Custom standards: You can create custom security standards in Defender for Cloud, and then add built-in and custom recommendations to those custom standards as needed.

References
* https://learn.microsoft.com/en-us/azure/defender-for-cloud/security-policy-concept

## Tools & Resources
**Top Tools**
- **Policy explorer tool** - [AzPolicyAdvertizer Pro](https://www.azadvertizer.net/)
- **Policy Alias explorer** - [azpolicyaliasesadvertizer](https://www.azadvertizer.net/azpolicyaliasesadvertizer_singlelinesx.html)

**General**
- **Curated list of Azure Policy resources, demos, videos and blogs** - [Awesome Azure Policy](https://github.com/globalbao/awesome-azure-policy)
- **List of built-in policies and initiatives** - [Azure Policy](https://learn.microsoft.com/en-us/azure/governance/policy/samples/built-in-policies)
- **Official Azure Policy GitHub repo** - [azure-policy](https://github.com/Azure/azure-policy)
- [AzurePolicyAutomator](https://github.com/msdirtbag/AzurePolicyAutomator)
- [Policy Testing](https://github.com/fawohlsc/azure-policy-testing)

**Learning Resources**
* [Video: Global Azure - Notes from the field: Policy-driven Governance](https://www.youtube.com/watch?v=Ukqux_TN8uw)
* [Video: John Savill Anatomy of Azure Policy](https://www.youtube.com/watch?v=4wGns611G4w)

## Policy Examples
* [Policy to block the creation of NSGs with rules that allow RDP or SSH access from the Internet](https://learn.microsoft.com/en-us/answers/questions/1374791/policy-to-block-the-creation-of-nsgs-with-rules-th?page=1)
* [Create NSG Rule](https://www.azadvertizer.net/azpolicyadvertizer/b3c42011-a92e-467a-9fe7-cad14c218451.html)
* [Deny inbound NSG Rule creation via Azure Policy](https://techcommunity.microsoft.com/t5/azure-infrastructure-blog/deny-inbound-nsg-rule-creation-via-azure-policy/ba-p/4241803)

**Network Specific**
* [Audit or Deny the creation of Private Link Private DNS Zones](https://www.azadvertizer.net/azpolicyadvertizer/Audit-PrivateLinkDnsZones.html)

**Tagging Specific Policies**
* [Assign policy definitions for tag compliance](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/tag-policies#policy-definitions)

# Azure Policy & RBAC
* [allowed-role-definitions](https://github.com/Azure/azure-policy/blob/master/samples/Authorization/allowed-role-definitions/azurepolicy.json)
* [Restrict azure role assignment only to group by azure policy](https://stackoverflow.com/questions/74731506/restrict-azure-role-assignment-only-to-group-by-azure-policy)

## Workshops
https://github.com/marckean/AzurePolicyWorkshop


## Policy Aliases
* [Azure Policy definition structure aliases](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/definition-structure-alias)
* `Get-AzPolicyAlias -ListAvailable`
* `(Get-AzPolicyAlias -NamespaceMatch 'compute').Aliases`
* To find aliases that can be used with the modify effect:`Get-AzPolicyAlias | Select-Object -ExpandProperty 'Aliases' | Where-Object { $_.DefaultMetadata.Attributes -eq 'Modifiable' }`


## Policy-as-Code / Terraform
* [Azure Policy as Code with Terraform Part 1](https://jloudon.com/cloud/Azure-Policy-as-Code-with-Terraform-Part-1/)
* [manage-azure-policy-with-terraform](https://brendanthompson.com/posts/2022/11/manage-azure-policy-with-terraform)
* [Creating and Deploying Azure Policy via Terraform](https://blog.johnfolberth.com/creating-and-deploying-azure-policy-via-terraform/)
* [terraform-azurerm-policy-initiative - BrendanThompson](https://github.com/BrendanThompson/terraform-azurerm-policy-initiative)
* [gettek-terraform-azurerm-policy-as-code](https://github.com/gettek/terraform-azurerm-policy-as-code)
* [globalbao/azure-policy-as-code](https://github.com/globalbao/azure-policy-as-code)
* [Deploy Microsoft Defender for Cloud via Terraform](https://techcommunity.microsoft.com/t5/microsoft-defender-for-cloud/deploy-microsoft-defender-for-cloud-via-terraform/ba-p/3563710)

## Azure Policy for ARC/Servers/Windows
* [Use Azure Policy to restrict extensions installation on Windows VMs](https://learn.microsoft.com/en-us/azure/virtual-machines/extensions/extensions-rmpolicy-howto-ps)
* [Azure Policy built-in definitions for Azure Arc-enabled servers](https://learn.microsoft.com/en-us/azure/azure-arc/servers/policy-reference)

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