# Azure Networking Resources on GitHub

Below is a curated list of repositories related to Azure networking that could prove invaluable for cloud solutions architects.

## General Networking Repositories
These repositories offer a range of content from starting guides to advanced networking designs and implementations.

- [Daniel Mauser - dmauser](https://github.com/dmauser): A collection of networking labs and examples, great as a starting point.
- [Collection of Terraform Codes - kaysalawu](https://github.com/kaysalawu/azure-network-terraform): Terraform codes for Azure network topologies like Virtual WAN, hub-and-spoke models, and more.
- [Marc de Droog - mddazure](https://github.com/mddazure): Various Azure networking resources and tools.
- [Azure Networking Design and Architectures - nehalineogi](https://github.com/nehalineogi/azure-networking): Designs and code for complex Azure networking scenarios.
- [Cynthia Treger](https://github.com/cynthiatreger)
- [Azure Terraform Modules](https://github.com/Azure/terraform-azurerm-azuread): Official Terraform modules for Azure resources.
- [Network Segmentation IaC Samples - erjosito](https://github.com/erjosito/segmentation-iac): Infrastructure as Code samples for Azure network segmentation.
- [Azure Network Security Resources - Azure](https://github.com/Azure/Azure-Network-Security): Official resources for improving network security in Azure.
- [Cross-Solution Network Designs - nehalineogi](https://github.com/nehalineogi/azure-cross-solution-network-architectures): Network designs involving Azure PaaS and on-premise connectivity.
- [Azure Testbed Deployment - poomnupong](https://github.com/poomnupong/azure-cat01): Deploying common Azure testbeds using GitHub Actions.

## Global Black Belt (GBB) Repositories
Resources and examples provided by Azure's Global Black Belts, which are specialized in high-complexity scenarios.

- [Adam Stuart - adstuart](https://github.com/adstuart)
- [Daniele Gaiulli - Danieleg82](https://github.com/Danieleg82)
- [Cynthia Treger - cynthiatreger](https://github.com/cynthiatreger)
- [Marc de Droog - mddazure](https://github.com/mddazure)

## Quick Reference Articles (most commonly used)
* [Private Endpoint DNS Integration Scenarios](https://github.com/dmauser/PrivateLink/tree/master/DNS-Integration-Scenarios#private-endpoint-dns-integration-scenarios)

# Networking in Azure

## Foundational Concepts
Understand the basics of Azure network topology and best practices to get started with Azure networking.

- [Define an Azure network topology - Cloud Adoption Framework](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/azure-setup-guide/network-topology-and-connectivity)
- [Ten Azure networking tips that may simplify your life - Microsoft Community Hub](https://techcommunity.microsoft.com/t5/azure-networking-blog/bg-p/AzureNetworkingBlog)
* [Azure Virtual Networks Do Not Exist](https://aidanfinn.com/?p=23909)

## IP Management
* [How to add a new CIDR to an existing Virtual Network](https://microsoft.github.io/AzureTipsAndTricks/blog/blog/tip224.html)
* [Create, change, or delete a virtual network](https://learn.microsoft.com/en-us/azure/virtual-network/manage-virtual-network#add-or-remove-an-address-range)
* [Configuring Azure virtual network subnets with CIDR notation](https://techcommunity.microsoft.com/t5/itops-talk-blog/configuring-azure-virtual-network-subnets-with-cidr-notation/ba-p/2047809)

## DNS & Private Endpoints 
* [Azure DNS Private resolver deep dive - Alexis Plantin Blog](https://alexisplantin.fr/dns-private-resolver/)
* [DNS in Microsoft Azure – Private DNS in B2B Scenarios](https://journeyofthegeek.com/2024/12/03/dns-in-microsoft-azure-private-dns-in-b2b-scenarios/)
[Name resolution for resources in Azure virtual networks](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-name-resolution-for-vms-and-role-instances?tabs=redhat)

**Private Endpoints**
**How Private Link / Endpoints Work**
* [Private Link reality bites](https://blog.cloudtrooper.net/category/privatelink/privatelinkrealitybites/)

**Network Policies for Private Endpoints**
* [Manage network policies for private endpoints](https://learn.microsoft.com/en-us/azure/private-link/disable-private-endpoint-network-policy?tabs=network-policy-portal)

**Private DNS Zones**
* [Azure Private Endpoint private DNS zone values](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-dns?view=azureml-api-2)

These repositories delve into the management of Azure Private Endpoints and DNS Zones, offering strategies for various network topologies.
* [Private Endpoint DNS Integration Scenarios](https://github.com/dmauser/PrivateLink/tree/master/DNS-Integration-Scenarios#private-endpoint-dns-integration-scenarios)
- [Private Endpoint Topologies - paolosalvatori](https://github.com/paolosalvatori/private-endpoints-topologies): Managing Azure Private Endpoints in complex network topologies.

## Scenarios
* [Azure network patterns for beyond 500 Spokes Virtual Networks](https://github.com/adstuart/azure-vnet-beyond-500-spokes?tab=readme-ov-file#azure-network-patterns-for-beyond-500-spokes-virtual-networks)

## Virtual Networks and Service Tags
Learn about Azure Virtual Networks and how to use service tags to simplify network security group management.

- [Azure service tags overview](https://learn.microsoft.com/en-us/azure/virtual-network/service-tags-overview)
- **Internet**:
  - The IP address space that's outside the virtual network and reachable by the public internet.
  - The address range includes the Azure-owned public IP address space.
* [Azure IP Ranges and Service Tags – Public Cloud](https://www.microsoft.com/en-us/download/details.aspx?id=56519)

## Best Practices Guides
Discover guidelines for setting up networking for workloads migrated to Azure and securing your Azure Virtual WAN.

- [Best practices for network security - Microsoft Azure](https://learn.microsoft.com/en-us/azure/best-practices-network-security)
- [Best practices to secure your Azure Virtual WAN - Microsoft Community Hub](https://techcommunity.microsoft.com/t5/azure-networking-blog/bg-p/AzureNetworkingBlog)

## Public IPs & Routing Preference
**Routing Preference**
[What is routing preference?](https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/routing-preference-overview)
* [Configure routing preference for a public IP address](https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/routing-preference-portal?tabs=azurecli)
* [IpTag](https://learn.microsoft.com/en-us/azure/templates/microsoft.network/publicipaddresses?pivots=deployment-language-arm-template#iptag-1)
> Note: Routing preference needs to be set in the IpTag property.
> [Quickstart: Create a public IP address using a Resource Manager template](https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/create-public-ip-template#routing-preference)
* [Domain-name-label-scope](https://review.learn.microsoft.com/en-us/azure/virtual-network/ip-services/public-ip-addresses?branch=main&branchFallbackFrom=pr-en-us-268827#domain-name-label-scope-preview)

## Routing
- https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/routing-preference-overview

# ExpressRoute
## General
Deep dive into Azure ExpressRoute features, pricing, and how to establish private connectivity to Azure services.
* [Microsoft Azure ExpressRoute Overview Cheat Sheet](https://techcommunity.microsoft.com/t5/azure-networking-blog/microsoft-azure-expressroute-overview-cheat-sheet/ba-p/4110389) **[Downloadable Cheat Sheet](https://github.com/omarhaq7/azwiki/files/15343513/AzureNetworking-ExRCheatSheet-v1-2.pdf)**
- [FAQ - Azure ExpressRoute](https://learn.microsoft.com/en-us/azure/expressroute/expressroute-faqs)
- [Configure ExpressRoute Direct: CLI](https://learn.microsoft.com/en-us/azure/expressroute/how-to-expressroute-direct-cli)
- [ExpressRoute Demystified](https://marckean.com/2018/09/03/azure-expressroute-demystified/) 
* [expressroute metro](https://learn.microsoft.com/en-us/azure/expressroute/metro)

## ExpressRoute Resilency
* https://techcommunity.microsoft.com/t5/azure-networking-blog/understanding-expressroute-private-peering-to-address/ba-p/4081850
* [Benefits of ExpressRoute cross-connections (bow-tie) in standard Hub&Spoke vs. VirtualWAN-based environments](https://github.com/Danieleg82/Exr-Bowtie)
* [Designing for disaster recovery with ExpressRoute private peering](https://learn.microsoft.com/en-us/azure/expressroute/designing-for-disaster-recovery-with-expressroute-privatepeering)

## ExpressRoute Design Patterns & Routing
* https://techcommunity.microsoft.com/t5/azure-networking-blog/expressroute-msee-hairpin-design-considerations/ba-p/4101161

## ExpressRoute Operations
* [Modifying an ExpressRoute circuit](https://learn.microsoft.com/en-us/azure/expressroute/expressroute-howto-circuit-portal-resource-manager?pivots=expressroute-current#modify)
> Going from premium to standard SKU is supported. However, before making the changes verify you are not using any of the premium features (e.g. global peering higher route table limits 4k vs 10k for premium) otherwise the operation will fail. 

## ExpressRoute Gateways
- [ExpressRoute virtual network gateways](https://learn.microsoft.com/en-us/azure/expressroute/expressroute-about-virtual-network-gateways)

# Firewall and Network Security
Explore Azure Firewall features, NAT behaviors, and how to implement network security groups.

- [Azure Firewall Tips from the Field - Microsoft Community Hub](https://techcommunity.microsoft.com/t5/azure-networking-blog/bg-p/AzureNetworkingBlog)

## VPN Gateway and NAT Gateway
Configure BGP for VPN Gateway and understand the supported metrics for NAT Gateway.

- [Configure BGP for VPN Gateway: Portal - Azure VPN Gateway](https://learn.microsoft.com/en-us/azure/vpn-gateway/bgp-howto)

# Azure Virtual Network Manager
Understand how to use Azure Virtual Network Manager to secure, connect, and simplify network resources.

## General
**Overview Docs**
* [Hub-spoke network topology in Azure](https://learn.microsoft.com/en-us/azure/architecture/networking/architecture/hub-spoke?tabs=cli)

**Security Admin Rules**
* [Securing your Azure Networks with AVNM Security Admin Rules and VNet Flow Logs](https://techcommunity.microsoft.com/t5/azure-networking-blog/securing-your-azure-networks-with-avnm-security-admin-rules-and/ba-p/4062349)

**IP Address Management**
* [Optimize Azure Landing Zone with Azure Virtual Network Manager IP Address Management](https://techcommunity.microsoft.com/t5/azure-networking-blog/optimize-azure-landing-zone-with-azure-virtual-network-manager/ba-p/4262040)

## Key Concepts
**Peering**
* [Virtual network peering in AVNM](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-peering-overview)

**Deployments**
* [Deployments & Deployment Latency](https://learn.microsoft.com/en-us/azure/virtual-network-manager/concept-deployments#deployment)

## Labs & Demos
* [mddazure-avnm-demo](https://github.com/mddazure/avnm-demo)
* [kaysal-network-manager](https://github.com/kaysalawu/azure-network-terraform/tree/main/3-network-manager)
* [vWAN-and-AVNM-For-Red-Blue](https://github.com/Danieleg82/vWAN-and-AVNM-For-Red-Blue)
* [PieterbasNagengast-Azure-HubSpoke-LabBuilder](https://github.com/PieterbasNagengast/Azure-HubSpoke-LabBuilder?tab=readme-ov-file#topology-drawing---hub--spoke)

# Azure Virtual Network Manager
- [Securing Your Virtual Networks with Azure Virtual Network Manager - Microsoft Community Hub](https://techcommunity.microsoft.com/t5/core-infrastructure-and-security/securing-your-virtual-networks-with-azure-virtual-network/ba-p/2241581)
- [Quickstart: Create a mesh network topology with Azure Virtual Network Manager using Terraform](https://learn.microsoft.com/en-us/azure/virtual-network-manager/quickstart-create-mesh-with-terraform)

## Connectivity & Routing
[Azure Virtual Network Manager – Routing Configuration](https://aidanfinn.com/?p=23613&amp)

## Field Notes
* For cross region connectivity, verify global mesh is enabled (off by default)
* For connectivity issues between regions also check the region scope to make sure AVNM has the right scope
* Remember to deploy the configuration to take effect

## Security Admin Rules Overview

Security admin rules offer a flexible way to manage network traffic across your Azure environment, providing mechanisms not only to block risky traffic but also to ensure essential services continue running smoothly.

### Key Uses of Security Admin Rules
- **Blocking Risky Traffic**: Admin rules can be employed to block unwanted or risky traffic organization-wide.
- **Force-Allowing Essential Traffic**: For scenarios where certain services must continue running (e.g., software updates for VMs), admin rules can force-allow traffic on specified ports, overriding any conflicting NSG configurations.

### Types of Actions
Admin rules can be defined to perform one of three actions on the traffic:
- **Allow**: These rules are evaluated before NSG rules. If a match is found, NSG rules can still alter the traffic flow.
- **Always Allow**: Traffic matching these rules is directly allowed to the resource, bypassing further evaluation by NSG rules. This is crucial for ensuring vital traffic isn't denied.
- **Deny**: These rules stop the traffic outright, irrespective of NSG configurations, offering a strong tool for default security measures.

### Priority and Evaluation
- When multiple admin rules are applied, **priority determines the outcome**; lower priority numbers take precedence.
- Admin rules take priority over NSG rules, ensuring admin-level policies are enforced without interference.
- Admin rules are **stateful**, allowing for basic packet filtering based on protocol, source, and destination.

### **Azure Virtual Network Manager (AVNM) Scope and Capabilities**

#### Current Scope
- AVNM currently focuses on managing Virtual Networks (VNets) within specified subscriptions and/or management groups (MGs).
- The network groups formed by AVNM currently support VNets exclusively.

#### Hierarchical Management
- AVNM allows for hierarchical scope definition, enabling both high-level oversight and granular management within sub-scopes.
- This structure permits network admin teams to enforce broad policies or connectivity rules, while allowing individual teams the flexibility to manage their segments according to specific needs.

By leveraging these insights and tools, Azure administrators can effectively safeguard their cloud environments while maintaining the necessary flexibility for operational continuity and security compliance.


# Virtual WAN
Dive into the documentation and best practices for deploying and managing Azure Virtual WAN.

## Core Concepts
- [Understanding the core concept and routing of vWAN](https://techcommunity.microsoft.com/t5/azure-networking-blog/understanding-the-core-concept-and-routing-of-vwan-with-example/ba-p/4081473)
- https://learn.microsoft.com/en-us/azure/virtual-wan/howto-connect-vnet-hub#add-a-connection
* [Azure VWAN routes, propagations and labels](https://www.georgeollis.com/exploring-azure-vwan-routes-propagations-and-labels/)
* [VWAN Limits](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/azure-subscription-service-limits#virtual-wan-limits)

**Route-Maps**
* [Azure Virtual WAN Route-Maps ASN guidance](https://github.com/adstuart/azure-vwan-routemaps-asn)

## Routing
- [About virtual hub routing - Azure Virtual WAN](https://learn.microsoft.com/en-us/azure/virtual-wan/virtual-wan-about)
- [Routing Intent](https://learn.microsoft.com/en-us/azure/virtual-wan/how-to-routing-policies)
- [VWAN Traffic Patterns](https://techcommunity.microsoft.com/t5/azure-networking-blog/virtual-wan-traffic-flow-patterns/ba-p/4102655?WT.mc_id=DT-MVP-5001664)

## Security & Secure Hub
- [Secure Hub Overview](https://learn.microsoft.com/en-us/azure/firewall-manager/secured-virtual-hub?toc=%2Fazure%2Fvirtual-wan%2Ftoc.json&bc=%2Fazure%2Fvirtual-wan%2Fbreadcrumb%2Ftoc.json)
[Comparison: Hub vs Secure Virtual Hub](https://learn.microsoft.com/en-us/azure/firewall-manager/vhubs-and-vnets)
[Best practices to secure your Azure Virtual WAN](https://techcommunity.microsoft.com/t5/marketplace-blog/best-practices-to-secure-your-azure-virtual-wan/ba-p/3695803)
* [Deploy a new Azure Firewall with availability zones to an existing hub](https://learn.microsoft.com/en-us/azure/firewall-manager/secure-cloud-network-powershell#deploy-a-new-azure-firewall-with-availability-zones-to-an-existing-hub)

## Scenarios & Reference Architectures
- [Route traffic through an NVA](https://learn.microsoft.com/en-us/azure/virtual-wan/scenario-route-through-nva)
[Massive-scale VWAN architecture design](https://learn.microsoft.com/en-us/azure/architecture/networking/architecture/massive-scale-azure-architecture)

## Resiliency
- [Resilency in VWAN](https://learn.microsoft.com/en-us/azure/virtual-wan/virtual-wan-faq#how-are-availability-zones-and-resiliency-handled-in-virtual-wan) 

## Workshops / Labs
Participate in workshops and demos to get hands-on experience with enterprise-class networking in Azure.

* [Security in Azure Virtual WAN MicroHack](https://github.com/mddazure/azure-vwan-security-microhack)
* [Enterprise-class networking in Azure.md - Microsoft Cloud Workshop](https://github.com/microsoft/MCW-Enterprise-class-networking/blob/main/Hands-on%20lab/HOL%20step-by-step%20-%20Enterprise-class%20networking%20in%20Azure.md)

## VWAN Utilites
* [Dump all vHUB route tables](https://github.com/dmauser/azure-virtualwan/tree/main/misc-cheatsheet#misc-commands-and-useful-tips-when-working-with-virtual-wan)

## Known Issues
* [vWAN vHub address space update issue](https://github.com/Azure/azure-powershell/issues/19568)


## Virtual WAN and ExpressRoute
Focused on Azure's Virtual WAN service and ExpressRoute connections, these repos provide detailed guidance and examples.

- [vWAN and AVNM for Red-Blue Environments - Danieleg82](https://github.com/Danieleg82/vWAN-and-AVNM-For-Red-Blue): Implementing Virtual WAN with advanced network manager for security-focused environments.
- [ExpressRoute Resiliency - cynthiatreger](https://github.com/cynthiatreger/er-resiliency): A deep dive into the resiliency aspects of Azure ExpressRoute.
- [HubSpokeLabs](https://github.com/PieterbasNagengast/Azure-HubSpoke-LabBuilder)
- [ExpressRoute 'Bowtie' model - Danieleg82](https://github.com/Danieleg82/Exr-Bowtie): Exploring the 'Bowtie' routing model for ExpressRoute.

## Site-to-Site VPN
For architectures that require secure site-to-site connectivity, these resources provide guidance and code.

- [Azure Site-to-Site VPN Overview - Danieleg82](https://github.com/Danieleg82/AzureS2SVPN-Overview): An overview of setting up site-to-site VPNs in Azure.

## Network Automation with Terraform
Utilize Terraform to automate the provisioning and management of your Azure networking resources.

- [azurerm_virtual_wan - Terraform Registry](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/virtual_wan)
- [Sample Virtual WAN Terraform Repository](https://github.com/kaysalawu/azure-network-terraform/tree/main/2-virtual-wan)

# Cross Cloud Connectivity
* [How to easily set up a VPN between Azure and AWS using managed services](https://techcommunity.microsoft.com/t5/startups-at-microsoft/how-to-easily-set-up-a-vpn-between-azure-and-aws-using-managed/ba-p/4278966)
