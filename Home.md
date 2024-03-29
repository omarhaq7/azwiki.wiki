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
<summary><b>Compute</b></summary>
<p>In this section, we explore Azure services related to computing resources.</p>

<blockquote>
<details>
<summary>Virtual Machines (VMs)</summary>
<ul>
  <li><a href="VMs.md">Azure Virtual Machines</a></li>
  <li><a href="VMSS.md">VM Scale Sets (VMSS)</a></li>
  <li><a href="GPUs.md">GPUs (GPUs)</a></li>
</ul>
</details>

<details>
<summary>Azure VMware Solution</summary>
<p>Integration and migration strategies for existing VMware workloads to Azure.</p>
<!-- Subsection content links go here -->
</details>

<details>
<summary>Azure Virtual Desktop</summary>
<p>Setup and management of virtual desktop experiences within Azure.</p>
<!-- Subsection content links go here -->
</details>
</blockquote>

</details>

<details>
<summary><b>Networking</b></summary>
<p>In this section, we explore Azure services related to Azure Networking.</p>
<ul>
  <li><a href="Networking-and-Connectivity.md">Network and Connectivity</a></li>
  <li><a href="Load-Balancing.md">Load-Balancing</a></li>
  <li><a href="Network-Security.md">Network Security</a></li>
</ul>

</details>

<details>
<summary><b>Storage</b></summary>
<p>In this section, we explore Azure services related to storage solutions on Azure</p>
<ul>
  <li><a href="Storage.md">Storage Overview</a></li>
  <li><a href="Blob.md">Azure Blob Storage</a></li>
  <li><a href="Files.md">File Share based Storage</a></li>
</ul>

</details>

<details>
<summary><b>Containers & Microservices</b></summary>

Containers and microservices are foundational to modern application development and deployment practices. Azure provides robust services to support containerized applications, enabling scalable, efficient, and secure architectures. Below, we delve into key Azure services and concepts in the container ecosystem.

- **Azure Kubernetes Service (AKS)**
    - [AKS](AKS.md): Understand the basics of AKS and how it can simplify the deployment, management, and operations of Kubernetes.
    - [AKS Networking](AKS-Networking.md): Deep dive into networking concepts within AKS, covering network models, integration with Azure networking resources, and best practices for security and performance.
    - [AKS Operations](AKS-Operations.md): Guidelines on container management, day two operations, scaling, and deployment strategies within AKS environments.
    - [Monitoring and Security in AKS](Monitoring-and-Security-in-AKS.md): Explore tools and practices for monitoring AKS clusters and securing your containerized applications.
    - [AKS vs ACA](AKSvsACA.md): Analyze differences between AKS and ACA and identify the best solution to fit your workload.

- **Azure Container Apps (ACA)**
    - [Getting Started with ACA](Getting-Started-with-ACA.md): Introduction to ACA, focusing on its serverless container hosting capabilities, ideal for event-driven applications and microservices.
    - [Deploying Apps on ACA](Deploying-Apps-on-ACA.md): Step-by-step guide on deploying containerized applications on ACA, including configuration and scaling considerations.

- **Azure Container Registry (ACR)**
    - [Using Azure Container Registry](Using-ACR.md): Learn how to manage Docker containers in Azure Container Registry, including how to push, pull, and manage container images.
    - [Security and Compliance in ACR](Security-and-Compliance-in-ACR.md): Best practices for securing your container images and ensuring compliance within your container registry.

</details>

<details>
<summary><b>Azure App Services</b></summary>
<p>Azure App Services offer fully managed platforms for building, deploying, and scaling web apps.</p>

<ul>
  <li><b>Azure Web Apps</b>
    <ul>
      <li><a href="webapps.md">Getting Started with Azure Web Apps</a>: Learn how to deploy and manage web applications on Azure.</li>
    </ul>
  </li>
</ul>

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


<blockquote>
<details>
<summary><b>Cost Management</b></summary>
<p>Understand and optimize your Azure spending with these resources:</p>

<ul>
  <li><a href="https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/tutorial-export-acm-data?tabs=azure-portal">Exporting Cost Management Data</a>: A tutorial on exporting Azure cost management data.</li>

  <li><a href="https://microsoft.github.io/finops-toolkit/">FinOps Toolkit</a>
    <ul>
      <li><a href="https://github.com/microsoft/finops-toolkit/releases/tag/v0.2">FinOps Toolkit Releases</a>: Latest releases of the FinOps Toolkit.</li>
      <li><a href="https://microsoft.github.io/finops-toolkit/hubs">FinOps Hubs</a>: Centralized hubs for financial operations on Azure.</li>
      <li><a href="https://microsoft.github.io/finops-toolkit/power-bi">FinOps Power BI Dashboards</a>: Power BI templates for financial monitoring.</li>
      <li><a href="https://microsoft.github.io/finops-toolkit/governance-workbook">Governance Workbook</a>: Workbook for governance best practices in cost management.</li>
      <li><a href="https://microsoft.github.io/finops-toolkit/resources/deploy">FinOps Deployment Resources</a>: Resources to deploy and manage FinOps tools.</li>
      <li><a href="https://learn.microsoft.com/en-us/samples/azure/azure-quickstart-templates/finops-hub/">Azure Quickstart FinOps Hub</a>: Quickstart template for setting up a FinOps Hub.</li>
    </ul>
  </li>

  <li><a href="https://github.com/flanakin/cost-management-powerbi/tree/main">Cost Management Power BI Templates</a>: Customizable Power BI templates for Azure cost management.</li>
  
  <li><a href="https://github.com/rowilson/azure-cost-management-pbit/tree/main">Azure Cost Management PBIT</a>: Power BI Template files for visualizing Azure costs.</li>
</ul>

</details>
</blockquote>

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


<details>
<summary><b>Operations & Monitoring</b></summary>
Comprehensive management and robust operations are the backbones of Azure infrastructure. This major section encompasses tools, practices, and strategies for monitoring, operating, troubleshooting, and optimizing your Azure resources.

<details>
<summary><b>Monitoring & Insights</b></summary>

- [Azure Monitor](Azure-Monitor.md): Use Azure Monitor to collect, analyze, and act on telemetry data.
- [Application Insights](Application-Insights.md): Integrate Application Insights for application performance management.
- [Azure Workbooks](Azure-Workbooks.md): Aure Workbooks provide a flexible canvas for data analysis and the creation of rich visual reports within the Azure portal.

</details>

<details>
<summary><b>Hybrid Monitoring</b></summary>

- [Hybrid Cloud Monitoring](Hybrid-Cloud-Monitoring.md): Approaches for monitoring across your hybrid cloud environments.
- [Azure Arc](Azure-Arc.md): Extend Azure management to any infrastructure.
- [Azure Stack](Azure-Stack.md): Achieve hybrid cloud consistency with Azure Stack.

</details>

<details>
<summary><b>Azure SCOM Managed Instance</b></summary>

- [Azure SCOM Managed Instance](Azure-SCOM-Managed-Instance.md): Leverage SCOM for Azure resource monitoring.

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

<details>
<summary><b>Well-Architected Framework</summary>

- [Reliability](WAF-Reliability.md): Reliability Pillar. 
- [Security](WAF-Security.md): Security Pillar.

</details>