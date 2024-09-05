# Azure Network Security

## Overview
Azure Network Security provides comprehensive protection across the physical and logical network layers. This guide outlines best practices, segmentation strategies, DDoS protection, and the use of network security groups (NSGs) and Azure Firewall to secure your Azure environment.

## General Resources
- [Azure Network Security Docs- Homepage](https://learn.microsoft.com/en-us/azure/networking/security/)
- [Azure Network Security Blogs](https://techcommunity.microsoft.com/t5/azure-network-security-blog/bg-p/AzureNetworkSecurityBlog)
- [Best practices for network security - Microsoft Azure](https://learn.microsoft.com/en-us/azure/security/fundamentals/network-best-practices)
- [Azure security baseline for Virtual Network](https://learn.microsoft.com/en-us/security/benchmark/azure/baselines/virtual-network-security-baseline)
- [Secure networks with Zero Trust](https://learn.microsoft.com/en-us/security/zero-trust/)
- [Zero Trust—Part 1: Networking](https://www.microsoft.com/security/blog/2020/07/08/zero-trust-networking/)
- [Evolving Zero Trust – Microsoft Position Paper](https://query.prod.cms.rt.microsoft.com/cms/api/am/binary/RE4FCUY)

## Segmentation
Effective network segmentation is critical for minimizing the potential impact of a breach. Azure provides tools and practices for defining clear boundaries within your network architecture.

- [Plan for landing zone network segmentation - Cloud Adoption Framework](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/azure-best-practices/landing-zone-segmentation)
- [Implement network segmentation patterns - Microsoft Azure Well-Architected Framework](https://learn.microsoft.com/en-us/azure/architecture/framework/security/design-storage)
- [VWAN Isolation scenarios VRFs and Virtual WAN – Cloudtrooper](https://cloudtrooper.net/2020/06/15/vwan-isolation-scenarios-vrfs-and-virtual-wan/)

## Ingress Control
Controlling inbound traffic is a fundamental aspect of network security, ensuring that only legitimate traffic can access your resources.
...Section in work

## VNET Integration
* https://learn.microsoft.com/en-us/samples/azure-samples/virtual-network-integration-recipes/virtual-network-integration-recipes/

## DDoS

### DDoS Resources
- [Azure DDoS Protection](https://learn.microsoft.com/en-us/azure/ddos-protection/ddos-protection-overview)
- https://techcommunity.microsoft.com/t5/azure-network-security-blog/understanding-azure-ddos-protection-a-closer-look/ba-p/3983767
- [Inline L7 DDoS Protection with Gateway Load Balancer](https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-standard-availability-zones)

### Key Points
* Azure DDoS Protection safeguards your applications by monitoring and mitigating potential attacks.
* Azure DDoS Protection is always-on but not inline and takes 30-60 seconds from the time an attack is detected until it's mitigated. Azure DDoS Protection also works at L3/4 (network layer) and doesn't inspect the packet payload that is, application layer (L7).

### Azure DDoS Protection can mitigate the following types of attacks:

* Volumetric attacks: These attacks flood the network layer with a substantial amount of seemingly legitimate traffic. They include UDP floods, amplification floods, and other spoofed-packet floods. DDoS Protection mitigates these potential multi-gigabyte attacks by absorbing and scrubbing them, with Azure's global network scale, automatically.
* Protocol attacks: These attacks render a target inaccessible, by exploiting a weakness in the layer 3 and layer 4 protocol stack. They include SYN flood attacks, reflection attacks, and other protocol attacks. DDoS Protection mitigates these attacks, differentiating between malicious and legitimate traffic, by interacting with the client, and blocking malicious traffic.
* Resource (application) layer attacks: These attacks target web application packets, to disrupt the transmission of data between hosts. They include HTTP protocol violations, SQL injection, cross-site scripting, and other layer 7 attacks. Use a Web Application Firewall, such as the Azure [Application Gateway web application firewall](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/ag-overview?toc=/azure/virtual-network/toc.json), as well as DDoS Protection to provide defense against these attacks.

### Protected Resources
**Supported resources include:**

Public IPs attached to:
* An IaaS virtual machine.
* Application Gateway (including WAF) cluster.
* Azure API Management (Premium tier only).
* Bastion.
* Connected to a virtual network (VNet) in the external mode.
* Firewall.
* IaaS based Network Virtual Appliance (NVA).
* Load Balancer (Classic & Standard Load Balancers).
* Service Fabric.
* VPN Gateway.
* Protection also covers public IP ranges brought to Azure via Custom IP Prefixes (BYOIPs).

Unsupported resources include:
* Azure Virtual WAN.
* Azure API Management in deployment modes other than the supported modes.
* PaaS services (multi-tenant) including Azure App Service Environment for Power Apps.
* Protected resources that include public IPs created from public IP address prefix.
* NAT Gateway.

## WAF

**General Resources**
- [WAF Post Deployment Practices](https://techcommunity.microsoft.com/t5/azure-network-security-blog/azure-waf-post-deployment-check-best-practices/ba-p/3932724)
* [WAF Resources](https://github.com/Azure/Azure-Network-Security/tree/master/Azure%20WAF)

## Network Security Groups (NSGs)
NSGs help you filter network traffic to and from Azure resources in an Azure Virtual Network (VNet).

- [Azure network security groups overview](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)
- [Tutorial: Filter network traffic with a network security group (NSG) - Azure portal](https://learn.microsoft.com/en-us/azure/virtual-network/tutorial-filter-network-traffic)
- [Logically segment subnets using NSGs](https://learn.microsoft.com/en-us/azure/security/fundamentals/network-best-practices)


## NSG Flow Logs
- [VNet flow logs (preview) - Azure Network Watcher](https://learn.microsoft.com/en-us/azure/network-watcher/network-watcher-nsg-flow-logging-portal)

# Azure Firewall
Azure Firewall is a managed, cloud-based network security service that protects your Azure Virtual Network resources.

**General Docs**
* [Azure Firewall documentation](https://learn.microsoft.com/en-us/azure/firewall/)
- [Azure Firewall Tips from the Field - Microsoft Community Hub](https://techcommunity.microsoft.com/t5/azure-networking-blog/bg-p/AzureNetworkingBlog)
- [Azure Firewall NAT Behaviors](https://learn.microsoft.com/en-us/azure/firewall/firewall-multi-hub-spoke)
* [Azure Firewall FAQ](https://learn.microsoft.com/en-us/azure/firewall/firewall-faq)

**Availability Zones**
[How can I configure availability zones after deployment?](https://learn.microsoft.com/en-us/azure/firewall/firewall-faq#how-can-i-configure-availability-zones-after-deployment)

**Public IPs**
[Manage a public IP address by using Azure Firewall](https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/configure-public-ip-firewall)

**Forced Tunneling Mode**
- [Azure Firewall forced tunneling](https://learn.microsoft.com/en-us/azure/firewall/forced-tunneling)
* [Configuring Azure Firewall in Forced Tunneling mode](https://techcommunity.microsoft.com/t5/azure-network-security-blog/configuring-azure-firewall-in-forced-tunneling-mode/ba-p/3581955)

**Region Availability**
* [Azure Firewall Region Availability](https://azure.microsoft.com/en-us/explore/global-infrastructure/products-by-region/?products=azure-firewall&regions=all)

**GeoLocation Filtering**
* [GeoLocation Filtering with Azure Firewall](https://techcommunity.microsoft.com/t5/azure-network-security-blog/geolocation-filtering-with-azure-firewall/ba-p/3255078)
* [geoip2-ipv4](https://raw.githubusercontent.com/datasets/geoip2-ipv4/master/data/geoip2-ipv4.csv)

## Architectural Solutions
* [Firewall and Application Gateway for virtual networks](https://learn.microsoft.com/en-us/azure/architecture/example-scenario/gateway/firewall-application-gateway)
* [Deploy Azure Firewall to inspect traffic to a private endpoint](https://techcommunity.microsoft.com/t5/azure-network-security-blog/deploy-azure-firewall-to-inspect-traffic-to-a-private-endpoint/ba-p/3714575)
* [How to Architect an Azure Firewall with a VPN Gateway](https://petri.com/how-to-architect-an-azure-firewall-with-a-vpn-gateway/)
**Azure-to-AWS**
[Using Firewalls in a Landing Zone for Azure-to-AWS Connectivity](https://medium.com/@marouan.belghith/using-firewalls-in-a-landing-zone-for-azure-to-aws-connectivity-dc24aad988bd)

## Automation
* [python-azure-mgmt-network](https://pypi.org/project/azure-mgmt-network/)
* [REST API for Azure Firewall](https://learn.microsoft.com/en-us/rest/api/firewall/operation-groups?view=rest-firewall-2023-09-01)

## Policies & Rules
* [Azure Firewall Policy rule sets](https://learn.microsoft.com/en-us/azure/firewall/policy-rule-sets)
* [Organizing rule collections and rule collection groups in Azure Firewall Policy](https://techcommunity.microsoft.com/t5/azure-network-security-blog/organizing-rule-collections-and-rule-collection-groups-in-azure/ba-p/4138881)

**Policy Optimization**
* https://github.com/erjosito/azure-firewall-rules-scripts/blob/master/Optimize/README.md

## NAT/SNAT
* [Azure Firewall SNAT private IP address ranges](https://learn.microsoft.com/en-us/azure/firewall/snat-private-range)
* [Azure Firewall NAT Behaviors](https://techcommunity.microsoft.com/t5/azure-network-security-blog/azure-firewall-nat-behaviors/ba-p/3825834)
* [Azure Firewall's Auto Learn SNAT Routes: A Guide to Dynamic Routing and SNAT Configuration](https://techcommunity.microsoft.com/t5/azure-network-security-blog/azure-firewall-s-auto-learn-snat-routes-a-guide-to-dynamic/ba-p/4014744)
* [Scale SNAT ports with Azure NAT Gateway](https://learn.microsoft.com/en-us/azure/firewall/integrate-with-nat-gateway)


## Optimizations & Best Practices
* [Best practices for Azure Firewall performance](https://learn.microsoft.com/en-us/azure/firewall/firewall-best-practices)
* [Azure Firewall performance](https://learn.microsoft.com/en-us/azure/firewall/firewall-performance)

## Firewall Manager
https://www.microsoft.com/insidetrack/blog/enhancing-microsofts-security-posture-with-microsoft-azure-firewall-manager/
[Azure Firewall central management](https://learn.microsoft.com/en-us/azure/firewall/central-management)

## Monitoring, Scaling & Analytics
* [Using Azure Firewall Workbooks](https://learn.microsoft.com/en-us/azure/firewall/firewall-workbook)
* [New Monitoring and Scaling Updates in Azure Firewall](https://techcommunity.microsoft.com/t5/azure-network-security-blog/announcing-new-monitoring-and-scaling-updates-in-azure-firewall/ba-p/4055166)
* [Azure Structured Firewall Logs](https://learn.microsoft.com/en-us/azure/firewall/firewall-structured-logs)
* [Azure Firewall metrics and alerts Article 12/07/2023 1 contributor](https://learn.microsoft.com/en-us/azure/firewall/metrics)

**Policy Analytics**
* [Azure Firewall Policy Analytics](https://learn.microsoft.com/en-us/azure/firewall/policy-analytics)
* [Exploring Azure Firewall Policy Analytics](https://techcommunity.microsoft.com/t5/azure-network-security-blog/exploring-azure-firewall-policy-analytics/ba-p/3615924)

**Packet Captures**
* [Invoke-AzFirewallPacketCapture](https://learn.microsoft.com/en-us/powershell/module/az.network/invoke-azfirewallpacketcapture?view=azps-12.2.0)
* [Azure Firewalls - Packet Capture - REST API](https://learn.microsoft.com/en-us/rest/api/firewall/azure-firewalls/packet-capture?view=rest-firewall-2024-01-01&tabs=HTTP)
* [AzureFirewallPacketCapture - Example](https://learn.microsoft.com/en-us/rest/api/firewall/azure-firewalls/packet-capture?view=rest-firewall-2024-01-01&tabs=HTTP#examples)

## Tag based policy
### Illumio
https://techcommunity.microsoft.com/t5/azure-network-security-blog/part-1-managing-network-rules-by-using-azure-tags-with-illumio/ba-p/3940905
https://techcommunity.microsoft.com/t5/azure-network-security-blog/part-2-managing-azure-firewall-network-rules-with-illumination/ba-p/3976181
https://www.illumio.com/products/illumio-for-azure-firewall
https://azuremarketplace.microsoft.com/en-us/marketplace/apps/illumioinc1629822633689.illumio_for_azure_firewall?tab=Overview
https://assets-global.website-files.com/63e25fb5e66132e6387676dc/65271ca155775c3e9acd15cf_illumio%20for%20microsoft%20azure%20firewall%20pricing%20examples.pdf

## IDPS & Threat Protection
* [Azure Firewall IDPS signature rule categories](https://learn.microsoft.com/en-us/azure/firewall/idps-signature-categories)
* [Exploring Azure Firewall's Threat Protection](https://techcommunity.microsoft.com/t5/azure-network-security-blog/exploring-azure-firewall-s-threat-protection/ba-p/3869571)
* [Intrusion Detection and Prevention System (IDPS) Based on Signatures](https://techcommunity.microsoft.com/t5/azure-network-security-blog/intrusion-detection-and-prevention-system-idps-based-on/ba-p/3921330)
* [Azure Firewall threat intelligence-based filtering](https://learn.microsoft.com/en-us/azure/firewall/threat-intel)
* [Building a POC for TLS inspection in Azure Firewall](https://techcommunity.microsoft.com/t5/azure-network-security-blog/building-a-poc-for-tls-inspection-in-azure-firewall/ba-p/3676723)

## Integrations
[Azure Firewall with Microsoft Sentinel](https://learn.microsoft.com/en-us/azure/firewall/firewall-sentinel-overview)

## Network Virtual Appliances (NVAs)
- [Routing via NVA Scenario: Route traffic through a Network Virtual Appliance (NVA) - Azure Virtual WAN](https://learn.microsoft.com/en-us/azure/virtual-wan/virtual-wan-route-traffic-through-nva)
## Azure Bastion
- [Configure Bastion for native client connections - Azure Bastion](https://learn.microsoft.com/en-us/azure/bastion/bastion-connect-vm-rdp)

# Azure Virtual Network Manager
- [Securing Your Virtual Networks with Azure Virtual Network Manager - Microsoft Community Hub](https://techcommunity.microsoft.com/t5/core-infrastructure-and-security/securing-your-virtual-networks-with-azure-virtual-network/ba-p/2241581)
- [Quickstart: Create a mesh network topology with Azure Virtual Network Manager using Terraform](https://learn.microsoft.com/en-us/azure/virtual-network-manager/quickstart-create-mesh-with-terraform)

## Connectivity & Routing
[Azure Virtual Network Manager – Routing Configuration](https://aidanfinn.com/?p=23613&amp)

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

