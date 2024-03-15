# Networking in Azure

## Foundational Concepts
Understand the basics of Azure network topology and best practices to get started with Azure networking.

- [Define an Azure network topology - Cloud Adoption Framework](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/azure-setup-guide/network-topology-and-connectivity)
- [Ten Azure networking tips that may simplify your life - Microsoft Community Hub](https://techcommunity.microsoft.com/t5/azure-networking-blog/bg-p/AzureNetworkingBlog)

## Virtual Networks and Service Tags
Learn about Azure Virtual Networks and how to use service tags to simplify network security group management.

- [Azure service tags overview](https://learn.microsoft.com/en-us/azure/virtual-network/service-tags-overview)
- **Internet**:
  - The IP address space that's outside the virtual network and reachable by the public internet.
  - The address range includes the Azure-owned public IP address space.

## Best Practices Guides
Discover guidelines for setting up networking for workloads migrated to Azure and securing your Azure Virtual WAN.

- [Best practices for network security - Microsoft Azure](https://learn.microsoft.com/en-us/azure/best-practices-network-security)
- [Best practices to secure your Azure Virtual WAN - Microsoft Community Hub](https://techcommunity.microsoft.com/t5/azure-networking-blog/bg-p/AzureNetworkingBlog)

## General Repositories
Access a collection of GitHub repositories with valuable content and tools for Azure networking.

1. [dmauser (Daniel Mauser) - GitHub](https://github.com/dmauser)
2. [mddazure (Marc de Droog) - GitHub](https://github.com/mddazure)
3. [nehalineogi/azure-networking - GitHub](https://github.com/nehalineogi/azure-networking)
4. ... _(More repositories continue in the same fashion.)_

## Network Automation with Terraform
Utilize Terraform to automate the provisioning and management of your Azure networking resources.

- [azurerm_virtual_wan - Terraform Registry](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/virtual_wan)
- [Sample Virtual WAN Terraform Repository](https://github.com/kaysalawu/azure-network-terraform/tree/main/2-virtual-wan)

## Load Balancing
_Information on load balancing will be added here._

## ExpressRoute
Deep dive into Azure ExpressRoute features, pricing, and how to establish private connectivity to Azure services.

- [FAQ - Azure ExpressRoute](https://learn.microsoft.com/en-us/azure/expressroute/expressroute-faqs)
- [Configure ExpressRoute Direct: CLI](https://learn.microsoft.com/en-us/azure/expressroute/how-to-expressroute-direct-cli)

## Firewall and Network Security
Explore Azure Firewall features, NAT behaviors, and how to implement network security groups.

- [Azure Firewall Tips from the Field - Microsoft Community Hub](https://techcommunity.microsoft.com/t5/azure-networking-blog/bg-p/AzureNetworkingBlog)

## Azure Virtual Network Manager
Understand how to use Azure Virtual Network Manager to secure, connect, and simplify network resources.

- [Securing Your Virtual Networks with Azure Virtual Network Manager - Microsoft Community Hub](https://techcommunity.microsoft.com/t5/core-infrastructure-and-security/securing-your-virtual-networks-with-azure-virtual-network/ba-p/2241581)

## Private Link & Service Endpoints
Compare Private Link and Service Endpoints, and learn how to manage network policies for private endpoints.

- [Manage network policies for private endpoints - Azure Private Link](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-overview)

## VPN Gateway and NAT Gateway
Configure BGP for VPN Gateway and understand the supported metrics for NAT Gateway.

- [Configure BGP for VPN Gateway: Portal - Azure VPN Gateway](https://learn.microsoft.com/en-us/azure/vpn-gateway/bgp-howto)

## Virtual WAN
Dive into the documentation and best practices for deploying and managing Azure Virtual WAN.

- [About virtual hub routing - Azure Virtual WAN](https://learn.microsoft.com/en-us/azure/virtual-wan/virtual-wan-about)

## IP Management
Handle IP management tasks like secondary CIDR additions and overlapping IP scenarios.

- [Tip 224 - How to add a new CIDR to an existing Virtual Network](https://azure.microsoft.com/en-us/blog/azure-tips-and-tricks224/)

## Workshops / Demos
Participate in workshops and demos to get hands-on experience with enterprise-class networking in Azure.

- [Enterprise-class networking in Azure.md - Microsoft Cloud Workshop](https://github.com/microsoft/MCW-Enterprise-class-networking/blob/main/Hands-on%20lab/HOL%20step-by-step%20-%20Enterprise-class%20networking%20in%20Azure.md)

