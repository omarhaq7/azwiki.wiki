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
<summary><b>Development & DevOps</b></summary>

- [DevOps and Automation](DevOps-and-Automation.md)
- [Azure CLI](azure-cli.md)

</details>