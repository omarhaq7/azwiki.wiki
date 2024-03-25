# Collection of Azure documentation and best practices from the field

## Introduction
Welcome to the Azure Cloud Architecture Wiki. This wiki aims to provide insights, best practices, and a detailed exploration of Azure services and architecture components.

<details>
<summary><b>Foundational Concepts</b></summary>

- **Overview**: Introduction to fundamental concepts needed to understand Azure Cloud Architecture.
    - [Tenant and Subscription Management](Tenant-and-Subscription-Management.md)
    - [Identity and Access Management (IAM)](Identity-and-Access-Management.md)

</details>

<details>
<summary><b>Azure Core Services</b></summary>

- **Compute Services**
    - [Compute](Compute.md)
- **Storage Solutions**
    - [Storage](Storage.md)
- **Networking**
    - [Networking and Connectivity](Networking-and-Connectivity.md)
    - [Load Balancing](Load-Balancing.md)
    - [Network Security](Network-Security.md)

</details>

<details>
<summary><b>Containers & Microservices</b></summary>

Containers and microservices are foundational to modern application development and deployment practices. Azure provides robust services to support containerized applications, enabling scalable, efficient, and secure architectures. Below, we delve into key Azure services and concepts in the container ecosystem.

- **Azure Kubernetes Service (AKS)**
    - [AKS](AKS.md): Understand the basics of AKS and how it can simplify the deployment, management, and operations of Kubernetes.
    - [AKS Networking](AKS-Networking.md): Deep dive into networking concepts within AKS, covering network models, integration with Azure networking resources, and best practices for security and performance.
    - [AKS Operations](AKS-Operations.md): Guidelines on container management, day two operations, scaling, and deployment strategies within AKS environments.
    - [Monitoring and Security in AKS](Monitoring-and-Security-in-AKS.md): Explore tools and practices for monitoring AKS clusters and securing your containerized applications.

- **Azure Container Apps (ACA)**
    - [Getting Started with ACA](Getting-Started-with-ACA.md): Introduction to ACA, focusing on its serverless container hosting capabilities, ideal for event-driven applications and microservices.
    - [Deploying Apps on ACA](Deploying-Apps-on-ACA.md): Step-by-step guide on deploying containerized applications on ACA, including configuration and scaling considerations.

- **Azure Container Registry (ACR)**
    - [Using Azure Container Registry](Using-ACR.md): Learn how to manage Docker containers in Azure Container Registry, including how to push, pull, and manage container images.
    - [Security and Compliance in ACR](Security-and-Compliance-in-ACR.md): Best practices for securing your container images and ensuring compliance within your container registry.

</details>

<details>
<summary><b>Security & Compliance</b></summary>

- **Security Foundations**
    - [Security](Security.md)
- **Governance and Compliance**
    - [Governance and Compliance](Governance-and-Compliance.md)

</details>

<details>
<summary><b>Management & Governance</b></summary>

**Azure Policy**
- [Azure Policy](Azure-Policy.md)


- **Operational Excellence**
    - [Cost Management](Cost-Management.md)
    - [Monitoring and Operations](Monitoring-and-Operations.md)
    - [Azure Resource Graph](Azure-Resource-Graph-Queries.md)
    - [Disaster Recovery and Backup](Disaster-Recovery-and-Backup.md)

</details>

<details>
<summary><b>Operations & Management</b></summary>
Comprehensive management and robust operations are the backbones of Azure infrastructure. This major section encompasses tools, practices, and strategies for monitoring, operating, troubleshooting, and optimizing your Azure resources.

<details>
<summary><b>Monitoring & Insights</b></summary>

- [Azure Monitor](Azure-Monitor.md): Use Azure Monitor to collect, analyze, and act on telemetry data.
- [Application Insights](Application-Insights.md): Integrate Application Insights for application performance management.

</details>

<details>
<summary><b>Hybrid Monitoring</b></summary>

- [Hybrid Cloud Monitoring](Hybrid-Cloud-Monitoring.md): Approaches for monitoring across your hybrid cloud environments.
- [Azure Arc](Azure-Arc.md): Extend Azure management to any infrastructure.
- [Azure Stack](Azure-Stack.md): Achieve hybrid cloud consistency with Azure Stack.

</details>

<details>
<summary><b>Azure SCOM Managed Instance</b></summary>

- [Introduction to Azure SCOM Managed Instance](Azure-SCOM-Managed-Instance.md): Leverage SCOM for Azure resource monitoring.
- [Monitoring with SCOM](Monitoring-with-SCOM.md): Utilize SCOM for in-depth Azure monitoring.
- [Best Practices for SCOM in Azure](SCOM-Best-Practices.md): Optimize SCOM deployment in Azure.

</details>

<details>
<summary><b>Operations Management</b></summary>

- [Service Health](Service-Health.md): Stay informed on Azure service health issues.
- [Automation & Scaling](Automation-and-Scaling.md): Tools for automation and effectively scaling your resources.

</details>

<details>
<summary><b>Troubleshooting & Diagnostics</b></summary>

- [Troubleshooting Guides](Troubleshooting-Guides.md): Resolve common Azure issues with these resources.
- [Diagnostic Tools](Diagnostic-Tools.md): Identify and resolve operational problems.

</details>

<details>
<summary><b>Logging & Analysis</b></summary>

- [Log Analytics](Log-Analytics.md): Aggregate and analyze log data.
- [Azure Sentinel](Azure-Sentinel.md): Oversee enterprise-level security and log management.

</details>

</details>


## Operations & Monitoring

In this section, we cover the extensive monitoring tools and operational practices necessary to manage Azure cloud environments effectively, including hybrid scenarios and specialized managed instances.

<details>
<summary><b>Monitoring & Insights</b></summary>

- [Azure Monitor](Azure-Monitor.md)
- [Application Insights](Application-Insights.md)

</details>

<details>
<summary><b>Hybrid Monitoring</b></summary>

- [Hybrid Cloud Monitoring](Hybrid-Cloud-Monitoring.md): Strategies and tools for monitoring across your hybrid cloud environment.
- [Azure Arc](Azure-Arc.md): Use Azure Arc to extend Azure management and services to any infrastructure.
- [Azure Stack](Azure-Stack.md): Learn how Azure Stack integrates with your on-premises infrastructure for consistent hybrid cloud monitoring.

</details>

<details>
<summary><b>Azure SCOM Managed Instance</b></summary>

- [Introduction to Azure SCOM Managed Instance](Azure-SCOM-Managed-Instance.md): Overview of Azure SCOM Managed Instance and its integration within Azure.
- [Monitoring with SCOM](Monitoring-with-SCOM.md): Deep dive into monitoring Azure resources using System Center Operations Manager Managed Instance.
- [Best Practices for SCOM in Azure](SCOM-Best-Practices.md): Guidelines and best practices for deploying and managing SCOM Managed Instance in Azure.

</details>

<details>
<summary><b>Operations Management</b></summary>

- [Service Health](Service-Health.md)
- [Automation & Scaling](Automation-and-Scaling.md)

</details>

<details>
<summary><b>Troubleshooting & Diagnostics</b></summary>

- [Troubleshooting Guides](Troubleshooting-Guides.md)
- [Diagnostic Tools](Diagnostic-Tools.md)

</details>

<details>
<summary><b>Logging & Analysis</b></summary>

- [Log Analytics](Log-Analytics.md)
- [Azure Sentinel](Azure-Sentinel.md)

</details>


<details>
<summary><b>Development & DevOps</b></summary>

- [DevOps and Automation](DevOps-and-Automation.md)
- [Azure CLI](azure-cli.md)

</details>