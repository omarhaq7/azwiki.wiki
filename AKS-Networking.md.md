## Core Networking
* https://techcommunity.microsoft.com/t5/fasttrack-for-azure/aks-review-1-1-networking-ingress-egress/bc-p/3712263
* https://techcommunity.microsoft.com/t5/fasttrack-for-azure/aks-review-1-2-networking-aks-networking-amp-private/ba-p/3712278
* https://techcommunity.microsoft.com/t5/core-infrastructure-and-security/private-aks-and-acr-using-private-endpoint-part-2-2/ba-p/3122281
**Advanced Networking**
* [Advanced Container Networking Services](https://learn.microsoft.com/en-us/azure/aks/advanced-container-networking-services-overview)

### Best Practices
* https://learn.microsoft.com/en-us/azure/aks/operator-best-practices-network

## Load Balancing & Ingress in AKS

### AFD
https://techcommunity.microsoft.com/t5/fasttrack-for-azure/end-to-end-tls-with-aks-azure-front-door-azure-private-link/ba-p/4081775

### Kube Proxy
https://learn.microsoft.com/en-us/azure/aks/configure-kube-proxy

### Ingress Controllers
**Application Gateway for Containers (Preferred Solution)**
* [Azure Application Gateway for Containers documentation (preferred solution)](https://learn.microsoft.com/en-us/azure/application-gateway/for-containers/)
* [AIGC vs AppGw for Containers](https://techcommunity.microsoft.com/t5/apps-on-azure-blog/application-gateway-for-containers-vs-application-gateway/ba-p/3914901)

**General**
* [Deep dive into AKS ingress, load balancing algorithms and Azure Network Security Groups](https://techcommunity.microsoft.com/t5/azure-networking-blog/deep-dive-into-aks-ingress-load-balancing-algorithms-and-azure/ba-p/3697818)
* [app-routing-tutorial](https://github.com/sabbour/app-routing-tutorial)

## Network Security & Secure API Server Access in AKS
* https://learn.microsoft.com/en-US/azure/aks/api-server-vnet-integration (in preview)
* https://learn.microsoft.com/en-us/azure/aks/private-clusters?tabs=azure-portal#use-a-private-endpoint-connection
* [Secure access to the API server using authorized IP address ranges in Azure Kubernetes Service (AKS)](https://learn.microsoft.com/en-us/azure/aks/api-server-authorized-ip-ranges?tabs=azure-cli#create-an-aks-cluster-with-api-server-authorized-ip-ranges-enabled)
* [Access an Azure Kubernetes Service (AKS) API server](https://learn.microsoft.com/en-us/azure/architecture/guide/security/access-azure-kubernetes-service-cluster-api-server#aks-api-server-access)

## CNI
### CNI Flowchart 
![image](https://github.com/omarhaq7/azwiki/assets/116299060/438e347f-e8a6-4a2a-9943-fa1cf8013d89)
Source: [how-to-choose-the-right-network-plugin-for-your-aks-cluster-a/ba-p/3969292](https://techcommunity.microsoft.com/t5/apps-on-azure-blog/how-to-choose-the-right-network-plugin-for-your-aks-cluster-a/ba-p/3969292)

### CNI Plugins
https://learn.microsoft.com/en-us/azure/aks/configure-azure-cni?tabs=configure-networking-portal
https://learn.microsoft.com/en-us/azure/aks/configure-azure-cni?tabs=configure-networking-portal

## Network Policies in AKS
https://learn.microsoft.com/en-us/azure/aks/use-network-policies
