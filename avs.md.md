# General
## Repos / Community Hub
* https://github.com/Azure/Enterprise-Scale-for-AVS/tree/main
* [Azure VMware Solution GitHub Repository is now live! - Microsoft Community Hub](https://techcommunity.microsoft.com/t5/azure-migration-and/azure-vmware-solution-github-repository-is-now-live/ba-p/3667413)
* [Landing Zone Accelerator for Microsoft Azure VMware Solution - Cloud Adoption Framework | Microsoft Learn](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/scenarios/azure-vmware/enterprise-scale-landing-zone)
* [Azure/azure-vmware-solution: This repository contains prescriptive architectural approaches and tools for customers & partners using the Azure VMware Solution service. (github.com)](https://github.com/Azure/azure-vmware-solution)
* [Azure VMware Solution for Partners - Documents - All Documents (sharepoint.com)](https://microsoft.sharepoint.com/teams/AVSUSGPS/Shared%20Documents/Forms/AllItems.aspx?FolderCTID=0x0120000639492C443802428EEC2647DB6974D2&viewid=cf4cdbe6%2D49ca%2D4918%2Dabf7%2D09dbf566ff16)

- https://www.avshub.io/
- https://avs.ms/ (outdated)

## Automation
[Az.VMware Module | Microsoft Learn](https://learn.microsoft.com/en-us/powershell/module/az.vmware/?view=azps-11.3.0&viewFallbackFrom=azps-9.0.1)
[az vmware | Microsoft Learn](https://learn.microsoft.com/en-us/cli/azure/vmware?view=azure-cli-latest)

## Region Availability / AZ Mapping / SKU by Region
* [Azure Region Availability Zone (AZ) to SKU mapping table](https://learn.microsoft.com/en-us/azure/azure-vmware/architecture-private-clouds#azure-region-availability-zone-az-to-sku-mapping-table) (Use this table to see AVS SKUs by region and AZ support by region)

## Pricing
[Pricing - Azure VMware Solution | Microsoft Azure](https://azure.microsoft.com/en-us/pricing/details/azure-vmware/)

## Training / Labs
[Azure VMware Solution Hands-on Labs | VMware](https://vmc.techzone.vmware.com/avs-hol)
[Course Catalog - VMware Hands-on Labs](https://labs.hol.vmware.com/HOL/catalog)

# Architecture
## Networking

**General**
* [Azure VMware Solution landing zone accelerator network design guide](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/scenarios/azure-vmware/network-design-guide-intro)
* https://github.com/Azure/Enterprise-Scale-for-AVS/tree/main/BrownField/Networking
* https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/scenarios/azure-vmware/network-design-guide-intro
* [Azure VMware Solution networking - Azure Solution Ideas | Microsoft Learn](https://learn.microsoft.com/en-us/azure/architecture/solution-ideas/articles/azure-vmware-solution-foundation-networking#architecture)
* [Concept - Internet connectivity design considerations - Azure VMware Solution | Microsoft Learn](https://learn.microsoft.com/en-us/azure/azure-vmware/concepts-design-public-internet-access)
* [Configure a site-to-site VPN in vWAN for Azure VMware Solution - Azure VMware Solution | Microsoft Learn](https://learn.microsoft.com/en-us/azure/azure-vmware/configure-site-to-site-vpn-gateway)

**Internet Connectivity**
* [Internet connectivity design considerations](https://learn.microsoft.com/en-us/azure/azure-vmware/architecture-design-public-internet-access)

**Checklist**
* [Networking planning checklist for Azure VMware Solution](https://learn.microsoft.com/en-us/azure/azure-vmware/tutorial-network-checklist)

**VWAN Scenarios**
* [Dual-region deployments using Secure Virtual WAN Hub with Routing-Intent without Global Reach](https://techcommunity.microsoft.com/t5/itops-talk-blog/dual-region-deployments-using-secure-virtual-wan-hub-with/ba-p/4172591)

**VWAN with Routing Intent**
* [Transit connectivity between ExpressRoute circuits with routing intent](https://learn.microsoft.com/en-us/azure/virtual-wan/how-to-routing-policies#expressroute)

> ⚠️ **Important:** 
>
> ![image](https://github.com/user-attachments/assets/8debeba3-a273-4f4d-aa58-dab50fbb8247)

## Authentication
* [Concepts - Identity and access - Azure VMware Solution | Microsoft Learn](https://learn.microsoft.com/en-us/azure/azure-vmware/concepts-identity)
* [vSphere 8.0 Update 2: Federated Authentication with Azure Active Directory | VMware](https://core.vmware.com/resource/vCenterAzureADFederation?check_logged_in=1#Intro)
* [Windows smart card sign-in using Microsoft Entra certificate-based authentication - Microsoft Entra ID | Microsoft Learn](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-certificate-based-authentication-smartcard)

## HCX
* [Install and activate VMware HCX in Azure VMware Solution - Azure VMware Solution | Microsoft Learn](https://learn.microsoft.com/en-us/azure/azure-vmware/install-vmware-hcx)

## Add ons
* [Microsoft.AVS/privateClouds/addons - Bicep, ARM template & Terraform AzAPI reference | Microsoft Learn](https://learn.microsoft.com/en-us/azure/templates/microsoft.avs/privateclouds/addons?pivots=deployment-language-arm-template)

# BCDR
- [Disaster recovery solutions for Azure VMware Solution virtual machines (VMs)](https://learn.microsoft.com/en-us/azure/azure-vmware/ecosystem-disaster-recovery-vms)
- [BCDR for AVS](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/scenarios/azure-vmware/eslz-business-continuity-and-disaster-recovery)
- [Which DR Solution is Right for You?](https://core.vmware.com/blog/which-dr-solution-right-you)
- [Deploy disaster recovery with VMware Site Recovery Manager - Azure VMware Solution | Microsoft Learn](https://learn.microsoft.com/en-us/azure/azure-vmware/disaster-recovery-using-vmware-site-recovery-manager)

## SRM
[VMware Site Recovery Manager (SRM)](https://www.avshub.io/workshop-guide/module-3/)

## HCX (not recommended for large deployments)
[Using VMware Cloud Disaster Recovery and HCX Stretched Networks](https://vmc.techzone.vmware.com/resource/using-vmware-cloud-disaster-recovery-and-hcx-stretched-networks#executive-overview)

## ANF
- [Protecting Azure VMware Solution VMs and datastores on Azure NetApp Files with Cloud Backup for VMs](https://techcommunity.microsoft.com/t5/azure-architecture-blog/protecting-azure-vmware-solution-vms-and-datastores-on-azure/ba-p/3894887)
- [Cloud Backup for Virtual Machines](https://learn.microsoft.com/en-us/azure/azure-vmware/install-cloud-backup-virtual-machines)

## Partner Solutions
[Disaster Recovery with ANF and JetStream](https://docs.netapp.com/us-en/netapp-solutions/ehc/azure-native-dr-jetstream.html)
[White Paper: DR with ANF, JetStream DR and AVS](https://jetstreamsoft.com/portal/jetstream-knowledge-base/disaster-recovery-with-azure-netapp-files-jetstream-dr-and-avs-azure-vmware-solution/)
[Azure VMware and Zerto IT Resilience Solution](https://content.zerto.com/ws-cloud-azure/benefits-of-zerto-on-azure-vmware-solution_ds_op_pdf)

# Migration
## Assessments
[Create and manage projects - Azure Migrate | Microsoft Learn](https://learn.microsoft.com/en-us/azure/migrate/create-manage-projects)
[Azure VMware Solution assessment calculations in Azure Migrate - Azure Migrate | Microsoft Learn](https://learn.microsoft.com/en-us/azure/migrate/concepts-azure-vmware-solution-assessment-calculation?bc=%2Fazure%2Fcloud-adoption-framework%2F_bread%2Ftoc.json&toc=%2Fazure%2Fcloud-adoption-framework%2Fscenarios%2Fazure-vmware%2Ftoc.json)
https://learn.microsoft.com/en-us/azure/migrate/concepts-azure-vmware-solution-assessment-calculation?bc=%2Fazure%2Fcloud-adoption-framework%2F_bread%2Ftoc.json&toc=%2Fazure%2Fcloud-adoption-framework%2Fscenarios%2Fazure-vmware%2Ftoc.json#whats-in-an-azure-vmware-solution-assessment 
https://learn.microsoft.com/en-us/azure/migrate/tutorial-discover-import (CSV option)
Collected data
https://learn.microsoft.com/en-us/azure/migrate/discovered-metadata#collected-metadata-for-vmware-servers 
[Azure VMware Solution assessment calculations in Azure Migrate - Azure Migrate | Microsoft Learn](https://learn.microsoft.com/en-us/azure/migrate/concepts-azure-vmware-solution-assessment-calculation#whats-in-an-azure-vmware-solution-assessment)
Agent & Agentless
[Set up agentless dependency analysis in Azure Migrate - Azure Migrate | Microsoft Learn](https://learn.microsoft.com/en-us/azure/migrate/how-to-create-group-machine-dependencies-agentless)
[Set up agent-based dependency analysis in Azure Migrate - Azure Migrate | Microsoft Learn](https://learn.microsoft.com/en-us/azure/migrate/how-to-create-group-machine-dependencies)

[Build a business case or assess servers using an imported CSV file - Azure Migrate | Microsoft Learn](https://learn.microsoft.com/en-us/azure/migrate/tutorial-discover-import)
https://learn.microsoft.com/en-us/azure/migrate/how-to-set-up-appliance-vmware (OVA template)

## Partners
[Azure VMware Solution (AVS) Migration | RiverMeadow](https://www.rivermeadow.com/migrating-to-vmware-on-azure)