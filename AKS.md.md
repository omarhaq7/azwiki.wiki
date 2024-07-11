## Kubernetes Core Concepts
[Admission Controllers](https://kubernetes.io/docs/reference/access-authn-authz/admission-controllers/)

## Resiliency in AKS
* https://techcommunity.microsoft.com/t5/fasttrack-for-azure/a-practical-guide-to-zone-redundant-aks-clusters-and-storage/ba-p/4036254
* [AKS baseline for multiregion clusters](https://learn.microsoft.com/en-us/azure/architecture/reference-architectures/containers/aks-multi-region/aks-multi-cluster)

## Container Registry
* [Registry Concepts](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-concepts)
* [Get repositories in a registry](https://learn.microsoft.com/en-us/rest/api/containerregistry/repository/get-list?view=rest-containerregistry-2019-08-15&tabs=HTTP#get-repositories-in-a-registry)
* [Get tags of a registry](https://learn.microsoft.com/en-us/rest/api/containerregistry/tag/get-list?view=rest-containerregistry-2019-08-15&tabs=HTTP#get-tags-of-a-repository)

## Karpenter & Node Auto Provisioning (autoscaling techniques)
### AKS Cluster Autoscaling (native option)
* [Cluster Autoscaler ](https://learn.microsoft.com/en-us/azure/aks/cluster-autoscaler-overview)
* [Autoscale Profile](https://learn.microsoft.com/en-us/azure/aks/cluster-autoscaler-overview#cluster-autoscaler-profile)

### NAP
> **Node autoprovisioning (NAP):**
> 
> NAP is based on the Open Source [Karpenter](https://karpenter.sh/) project, and the [AKS provider](https://github.com/Azure/karpenter) is also Open Source. NAP automatically deploys and configures and manages Karpenter on your AKS clusters: See: https://learn.microsoft.com/en-gb/azure/aks/node-autoprovision?tabs=azure-cli

### Karpenter
* https://github.com/Azure/karpenter-provider-azure

## Repos, Reference Architectures & Quickstarts
- https://github.com/fabferri/about-k8s/tree/main
- [Quickstart: aks-application-gateway-ingress-controller](https://learn.microsoft.com/en-us/samples/azure/azure-quickstart-templates/aks-application-gateway-ingress-controller/)
* [How to call a workload in AKS via Private Link, Application Gateway, and Application Gateway Ingress Controller](https://learn.microsoft.com/en-us/samples/azure-samples/aks-agic-private-link/aks-agic-private-link/)
* [api-management-kubernetes](https://learn.microsoft.com/en-us/azure/api-management/api-management-kubernetes)
* [Create an Azure Kubernetes Service cluster with Azure NAT Gateway and Azure Application Gateway](https://learn.microsoft.com/en-us/samples/azure-samples/aks-nat-agic/aks-nat-agic/)

## Terraform Examples
* https://github.com/mohatb/TerraformSamples/tree/main

## Kubernetes focused Blogs
* https://atouati.com/posts/

## Cost Optimization
- [https://learn.microsoft.com/en-us/community/content/how-to-utilize-kubecost-for-cost-management-of-aks](https://nam06.safelinks.protection.outlook.com/?url=https%3A%2F%2Flearn.microsoft.com%2Fen-us%2Fcommunity%2Fcontent%2Fhow-to-utilize-kubecost-for-cost-management-of-aks&data=05%7C02%7Comarhaq%40microsoft.com%7C930740a5bdbc45130c2008dc5ff948be%7C72f988bf86f141af91ab2d7cd011db47%7C1%7C0%7C638490771481623791%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C0%7C%7C%7C&sdata=ZHtBU6wGiUUOeq66Nl88SESYvWs8AqTgc7QoCdI3SqE%3D&reserved=0)