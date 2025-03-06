## Kubernetes Core Concepts

**General Overview Resources**
* [AKS Learning Path - Mindmap](https://miro.com/app/board/uXjVKnmWkUs=/?fromEmbed=1)
* [AKS Learning Path](https://aks-learning.github.io/learningpath/)
* [Admission Controllers](https://kubernetes.io/docs/reference/access-authn-authz/admission-controllers/)

**Add Ons & Long-term support**
* [Long-term support for Azure Kubernetes Service (AKS) versions](https://learn.microsoft.com/en-us/azure/aks/long-term-support#unsupported-add-ons-and-features)

**AKS Standard vs AKS Automatic**
* [AKS Standard vs. AKS Automatic: A Comprehensive Comparison](https://techcommunity.microsoft.com/t5/startups-at-microsoft/aks-standard-vs-aks-automatic-a-comprehensive-comparison/ba-p/4264516)

## Resiliency in AKS
* https://techcommunity.microsoft.com/t5/fasttrack-for-azure/a-practical-guide-to-zone-redundant-aks-clusters-and-storage/ba-p/4036254
* [AKS baseline for multiregion clusters](https://learn.microsoft.com/en-us/azure/architecture/reference-architectures/containers/aks-multi-region/aks-multi-cluster)

## Open Policy Agent / Gatekeeper
* [Understand Azure Policy for Kubernetes clusters](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/policy-for-kubernetes)
* [Open Policy Agent](https://github.com/open-policy-agent/opa)
* [OPA Docs](https://www.openpolicyagent.org/docs/latest/)
* [Creating Custom OPA Policies with Azure Policy](https://jfarrell.net/2022/09/16/creating-custom-opa-policies-with-azure-policy/)

## Container Registry
* [Registry Concepts](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-concepts)
* [Get repositories in a registry](https://learn.microsoft.com/en-us/rest/api/containerregistry/repository/get-list?view=rest-containerregistry-2019-08-15&tabs=HTTP#get-repositories-in-a-registry)
* [Get tags of a registry](https://learn.microsoft.com/en-us/rest/api/containerregistry/tag/get-list?view=rest-containerregistry-2019-08-15&tabs=HTTP#get-tags-of-a-repository)

**Optimizing ACR**
* https://learn.microsoft.com/en-us/azure/container-registry/artifact-cache-overview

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
* https://github.com/sabbour?tab=repositories
- https://github.com/fabferri/about-k8s/tree/main
- [Quickstart: aks-application-gateway-ingress-controller](https://learn.microsoft.com/en-us/samples/azure/azure-quickstart-templates/aks-application-gateway-ingress-controller/)
* [How to call a workload in AKS via Private Link, Application Gateway, and Application Gateway Ingress Controller](https://learn.microsoft.com/en-us/samples/azure-samples/aks-agic-private-link/aks-agic-private-link/)
* [api-management-kubernetes](https://learn.microsoft.com/en-us/azure/api-management/api-management-kubernetes)
* [Create an Azure Kubernetes Service cluster with Azure NAT Gateway and Azure Application Gateway](https://learn.microsoft.com/en-us/samples/azure-samples/aks-nat-agic/aks-nat-agic/)
* [Azure Kubernetes Service Baseline - The Hard Way](https://techcommunity.microsoft.com/t5/apps-on-azure-blog/azure-kubernetes-service-baseline-the-hard-way/ba-p/4130496)

## Terraform Examples
* https://github.com/mohatb/TerraformSamples/tree/main

## CLI / Script Deployment Examples
* [AKS Scaling Demo (cluster autoscaler, KEDA, Prometheus, Grafana)](https://github.com/sabbour/aks-scaling-demo)
* [Deploy an AKS cluster with Zone-Redundant Node Pools using Azure CLI](https://techcommunity.microsoft.com/t5/fasttrack-for-azure/a-practical-guide-to-zone-redundant-aks-clusters-and-storage/ba-p/4036254)

## Kubernetes focused Blogs
* https://atouati.com/posts/

## Cost Optimization
- [https://learn.microsoft.com/en-us/community/content/how-to-utilize-kubecost-for-cost-management-of-aks](https://nam06.safelinks.protection.outlook.com/?url=https%3A%2F%2Flearn.microsoft.com%2Fen-us%2Fcommunity%2Fcontent%2Fhow-to-utilize-kubecost-for-cost-management-of-aks&data=05%7C02%7Comarhaq%40microsoft.com%7C930740a5bdbc45130c2008dc5ff948be%7C72f988bf86f141af91ab2d7cd011db47%7C1%7C0%7C638490771481623791%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C0%7C%7C%7C&sdata=ZHtBU6wGiUUOeq66Nl88SESYvWs8AqTgc7QoCdI3SqE%3D&reserved=0)

## AKS Tools & Utilities
* [Kubernetes instance calculator](https://learnk8s.io/kubernetes-instance-calculator)
* [Using AKS with Copilot](https://techcommunity.microsoft.com/t5/azure-infrastructure-blog/leveraging-azure-copilot-for-azure-kubernetes-services-aks/ba-p/4212457)

# AKS Security
## AKS & Entra Integration
* [How AKS authentication integrates & works with Entra ID](https://matthiasguentert.net/how-aks-authentication-integrates-and-works-with-microsoft-entra-id/)

## Pod Sandboxing
* [Pod Sandboxing (preview) with Azure Kubernetes Service (AKS)](https://learn.microsoft.com/en-us/azure/aks/use-pod-sandboxing)

***

# AKS GPU

* [Use GPUs on Azure Kubernetes Service (AKS) - Azure Kubernetes Service | Microsoft Learn](https://nam06.safelinks.protection.outlook.com/?url=https%3A%2F%2Flearn.microsoft.com%2Fen-us%2Fazure%2Faks%2Fgpu-cluster&data=05%7C02%7Comarhaq%40microsoft.com%7Cbc748ffe3b71462c769108dca80239f6%7C72f988bf86f141af91ab2d7cd011db47%7C1%7C0%7C638569974769697985%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C0%7C%7C%7C&sdata=K52JeWjg4U%2BUbo9wv1p8K%2FNUaZpHw4j3hADihzuucE8%3D&reserved=0)

* [Use GPUs for Windows node pools on Azure Kubernetes Service (AKS) - Azure Kubernetes Service | Microsoft Learn](https://nam06.safelinks.protection.outlook.com/?url=https%3A%2F%2Flearn.microsoft.com%2Fen-us%2Fazure%2Faks%2Fuse-windows-gpu&data=05%7C02%7Comarhaq%40microsoft.com%7Cbc748ffe3b71462c769108dca80239f6%7C72f988bf86f141af91ab2d7cd011db47%7C1%7C0%7C638569974769720837%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C0%7C%7C%7C&sdata=bjDjv246VgKf5bXcZ780MBt6XnFQ%2FMJvTOlWV69PuMo%3D&reserved=0)

* [Create a multi-instance GPU node pool in Azure Kubernetes Service (AKS) - Azure Kubernetes Service | Microsoft Learn](https://nam06.safelinks.protection.outlook.com/?url=https%3A%2F%2Flearn.microsoft.com%2Fen-us%2Fazure%2Faks%2Fgpu-multi-instance%3Ftabs%3Dazure-cli&data=05%7C02%7Comarhaq%40microsoft.com%7Cbc748ffe3b71462c769108dca80239f6%7C72f988bf86f141af91ab2d7cd011db47%7C1%7C0%7C638569974769736639%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C0%7C%7C%7C&sdata=%2F3mdvcFv4ntzmXqwCfb%2FDg7R9Jqam7OumNWsc3jIu1Y%3D&reserved=0)

* [Running GPU accelerated workloads with NVIDIA GPU Operator on AKS - Microsoft Community Hub](https://nam06.safelinks.protection.outlook.com/?url=https%3A%2F%2Ftechcommunity.microsoft.com%2Ft5%2Fazure-high-performance-computing%2Frunning-gpu-accelerated-workloads-with-nvidia-gpu-operator-on%2Fba-p%2F4061318&data=05%7C02%7Comarhaq%40microsoft.com%7Cbc748ffe3b71462c769108dca80239f6%7C72f988bf86f141af91ab2d7cd011db47%7C1%7C0%7C638569974769753881%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C0%7C%7C%7C&sdata=xjzBFhYQfu9iPo8sV7hXKk3oPyHVLLcAgANMnNchG5c%3D&reserved=0)

* [Deploy an AI model on Azure Kubernetes Service (AKS) with the AI toolchain operator (preview) - Azure Kubernetes Service | Microsoft Learn](https://nam06.safelinks.protection.outlook.com/?url=https%3A%2F%2Flearn.microsoft.com%2Fen-us%2Fazure%2Faks%2Fai-toolchain-operator&data=05%7C02%7Comarhaq%40microsoft.com%7Cbc748ffe3b71462c769108dca80239f6%7C72f988bf86f141af91ab2d7cd011db47%7C1%7C0%7C638569974769775377%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C0%7C%7C%7C&sdata=39Q9vds%2Bj%2FA3c22iT9y%2Fubcjc2CXVErDSmBQ0LI%2FR0Q%3D&reserved=0)

* [Deploy an application that uses OpenAI on Azure Kubernetes Service (AKS) - Azure Kubernetes Service | Microsoft Learn](https://nam06.safelinks.protection.outlook.com/?url=https%3A%2F%2Flearn.microsoft.com%2Fen-us%2Fazure%2Faks%2Fopen-ai-quickstart%3Ftabs%3Daoai&data=05%7C02%7Comarhaq%40microsoft.com%7Cbc748ffe3b71462c769108dca80239f6%7C72f988bf86f141af91ab2d7cd011db47%7C1%7C0%7C638569974769792031%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C0%7C%7C%7C&sdata=HogoxRkgRcZPhykycz6Ap7WZekp7rdJ6HgyCu1%2FcM4A%3D&reserved=0)

* [Deploy Kaito on AKS using Terraform - Microsoft Community Hub](https://nam06.safelinks.protection.outlook.com/?url=https%3A%2F%2Ftechcommunity.microsoft.com%2Ft5%2Fazure-for-isv-and-startups%2Fdeploy-kaito-on-aks-using-terraform%2Fba-p%2F4108930&data=05%7C02%7Comarhaq%40microsoft.com%7Cbc748ffe3b71462c769108dca80239f6%7C72f988bf86f141af91ab2d7cd011db47%7C1%7C0%7C638569974769806888%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C0%7C%7C%7C&sdata=K1Q6osKrodjVrb4I0oq%2FNTYcMEb%2FMPccV8gG5uLjMZ0%3D&reserved=0)

* [Intelligent Apps on AKS Ep02: Bring Your Own AI Models to Intelligent Apps on AKS with Kaito | Microsoft Learn](https://nam06.safelinks.protection.outlook.com/?url=https%3A%2F%2Flearn.microsoft.com%2Fen-us%2Fshows%2Flearn-live%2Fintelligent-apps-on-aks-ep02-bring-your-own-ai-models-to-intelligent-apps-on-aks-with-kaito&data=05%7C02%7Comarhaq%40microsoft.com%7Cbc748ffe3b71462c769108dca80239f6%7C72f988bf86f141af91ab2d7cd011db47%7C1%7C0%7C638569974769823142%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C0%7C%7C%7C&sdata=veSNxYSh%2FUoYtGLA%2BHk9rOk05bcf7C0spBQ2k%2F1LQbk%3D&reserved=0)

* [Open Source Models on AKS with Kaito - Getting started (moaw.dev)](https://nam06.safelinks.protection.outlook.com/?url=https%3A%2F%2Fmoaw.dev%2Fworkshop%2F%3Fsrc%3Dgh%3Apauldotyu%2Fmoaw%2Flearnlive%2Fworkshops%2Fopensource-models-on-aks-with-kaito%2F&data=05%7C02%7Comarhaq%40microsoft.com%7Cbc748ffe3b71462c769108dca80239f6%7C72f988bf86f141af91ab2d7cd011db47%7C1%7C0%7C638569974769844690%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C0%7C%7C%7C&sdata=L%2BZXEdGvv1ZcdFDy8PTnLa14yiK35Cza289CQv4mBk4%3D&reserved=0)

* [NVIDIA GPU Operator with Azure Kubernetes Service — NVIDIA GPU Operator 23.9.0 documentation](https://nam06.safelinks.protection.outlook.com/?url=https%3A%2F%2Fdocs.nvidia.com%2Fdatacenter%2Fcloud-native%2Fgpu-operator%2Flatest%2Fmicrosoft-aks.html&data=05%7C02%7Comarhaq%40microsoft.com%7Cbc748ffe3b71462c769108dca80239f6%7C72f988bf86f141af91ab2d7cd011db47%7C1%7C0%7C638569974769872584%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C0%7C%7C%7C&sdata=zc3tCfDMfkVXuy5bOJ5oigQhFFHr2%2B495JSLj10T3XI%3D&reserved=0)

* [Use GPUs for compute-intensive workloads on Azure Kubernetes Service (AKS)](https://nam06.safelinks.protection.outlook.com/?url=https%3A%2F%2Fgithub.com%2Fpaolosalvatori%2Faks-gpu&data=05%7C02%7Comarhaq%40microsoft.com%7Cbc748ffe3b71462c769108dca80239f6%7C72f988bf86f141af91ab2d7cd011db47%7C1%7C0%7C638569974769892442%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C0%7C%7C%7C&sdata=Pub2xdE9%2FWAcdbqyo6WsOR9cKfGUQfxrDXy6WZeBuGw%3D&reserved=0)

* [Unlocking the Full Potential of GPU-Heavy Apps in Kubernetes with Node Templates | by Roman Glushach | Medium](https://nam06.safelinks.protection.outlook.com/?url=https%3A%2F%2Fromanglushach.medium.com%2Funlocking-the-full-potential-of-gpu-heavy-apps-in-kubernetes-with-node-templates-f94ddc13662&data=05%7C02%7Comarhaq%40microsoft.com%7Cbc748ffe3b71462c769108dca80239f6%7C72f988bf86f141af91ab2d7cd011db47%7C1%7C0%7C638569974769909110%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C0%7C%7C%7C&sdata=PSmWX3zJaG5m6vfOPChy3AjFNDUuinrZqh%2FDyzSy4vk%3D&reserved=0)

* [A guide to NVIDIA's GPU Operator | Lmyslinski's ‌‌‌Tech Blog](https://nam06.safelinks.protection.outlook.com/?url=https%3A%2F%2Flmyslinski.com%2Fposts%2Fgpu-operator-guide%2F&data=05%7C02%7Comarhaq%40microsoft.com%7Cbc748ffe3b71462c769108dca80239f6%7C72f988bf86f141af91ab2d7cd011db47%7C1%7C0%7C638569974769926315%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C0%7C%7C%7C&sdata=PX4AhqDjZP7XgEZB4%2BdKVeouzigYTxcpwZTmaA5NcAM%3D&reserved=0)

* [GPUs in Kubernetes Land. GPU use case in Kubernetes | by Deepak Sharma | Spectro Cloud | Medium](https://nam06.safelinks.protection.outlook.com/?url=https%3A%2F%2Fmedium.com%2Fspectro-cloud%2Fgpu-in-kubernetes-land-6978c089b3b7&data=05%7C02%7Comarhaq%40microsoft.com%7Cbc748ffe3b71462c769108dca80239f6%7C72f988bf86f141af91ab2d7cd011db47%7C1%7C0%7C638569974769941921%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C0%7C%7C%7C&sdata=vxmjHSNosPlV9iNZK3WLV7yt4CNWlqwaKcTzpo%2F6Wts%3D&reserved=0)

* [Deploy GPU-enabled Kubernetes Pod on NVIDIA Jetson Nano | by Jerry Liang | Medium](https://nam06.safelinks.protection.outlook.com/?url=https%3A%2F%2Fmedium.com%2F%40jerry_liang%2Fdeploy-gpu-enabled-kubernetes-pod-on-nvidia-jetson-nano-ce738e3bcda9&data=05%7C02%7Comarhaq%40microsoft.com%7Cbc748ffe3b71462c769108dca80239f6%7C72f988bf86f141af91ab2d7cd011db47%7C1%7C0%7C638569974769956725%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C0%7C%7C%7C&sdata=9wsr5kHyxBRwbEenW3k1YedL%2Bex4NM2dCbMUzZvFaIc%3D&reserved=0)

* [How to install NVIDIA GPU Operator with A100 on Kubernetes base Rocky linux | by Sunho Song | Medium](https://nam06.safelinks.protection.outlook.com/?url=https%3A%2F%2Fawslife.medium.com%2Fhow-to-install-nvidia-gpu-operator-with-a100-on-kubernetes-base-rocky-linux-2f888d476934&data=05%7C02%7Comarhaq%40microsoft.com%7Cbc748ffe3b71462c769108dca80239f6%7C72f988bf86f141af91ab2d7cd011db47%7C1%7C0%7C638569974769971220%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C0%7C%7C%7C&sdata=YvCD74Vqrj57fFliaoGl4U%2BITfGGxIPVz00FY7Umbpk%3D&reserved=0)

* [How to Increase GPU Utilization in Kubernetes with NVIDIA MPS | by Michele Zanotti | Towards Data Science](https://nam06.safelinks.protection.outlook.com/?url=https%3A%2F%2Ftowardsdatascience.com%2Fhow-to-increase-gpu-utilization-in-kubernetes-with-nvidia-mps-e680d20c3181&data=05%7C02%7Comarhaq%40microsoft.com%7Cbc748ffe3b71462c769108dca80239f6%7C72f988bf86f141af91ab2d7cd011db47%7C1%7C0%7C638569974769983580%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C0%7C%7C%7C&sdata=PGGMJ2jY1NFfYyBNRcdEh6cH3KkEUTM%2F3WwlOSNq4aA%3D&reserved=0)

* [Supporting GPU-accelerated Machine Learning with Kubernetes and Nix | by Canva Engineering | Canva Engineering Blog | Medium](https://nam06.safelinks.protection.outlook.com/?url=https%3A%2F%2Fmedium.com%2Fcanvatech%2Fsupporting-gpu-accelerated-machine-learning-with-kubernetes-and-nix-7c1da8e42f61&data=05%7C02%7Comarhaq%40microsoft.com%7Cbc748ffe3b71462c769108dca80239f6%7C72f988bf86f141af91ab2d7cd011db47%7C1%7C0%7C638569974769997776%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C0%7C%7C%7C&sdata=0Ud%2FNjjntZO2b8wOE5ZCDeM98VmGWdI7uYqiM5RnlG4%3D&reserved=0)

* [AI Workloads on Kubernetes | Michele Zanotti](https://nam06.safelinks.protection.outlook.com/?url=https%3A%2F%2Fwww.linkedin.com%2Fposts%2Fmichelezanotti_kcd-italy-2023-activity-7076441106564980739-6cee%2F&data=05%7C02%7Comarhaq%40microsoft.com%7Cbc748ffe3b71462c769108dca80239f6%7C72f988bf86f141af91ab2d7cd011db47%7C1%7C0%7C638569974770011755%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C0%7C%7C%7C&sdata=lxxjEqgVOPxz3%2FExLuLSlTuLLjJP7eDwqxoVpDxdvgo%3D&reserved=0)