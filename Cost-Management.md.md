# Cost Management

Understanding and optimizing your Azure spending is crucial for maintaining cost efficiency. This guide provides an array of resources to help you manage your costs effectively.

## Exporting Cost Management Data
Learn how to export Azure cost management data with this tutorial:
- [Exporting Cost Management Data Tutorial](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/tutorial-export-acm-data?tabs=azure-portal)
* https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/tutorial-improved-exports
> 
<img width="1255" alt="image" src="https://github.com/omarhaq7/azwiki/assets/116299060/01851b2d-db09-4197-9ea1-fda00365444d">

**Exporting via CLI**
* [az costmanagement export](https://learn.microsoft.com/en-us/cli/azure/costmanagement/export?view=azure-cli-latest)
* [Get usage data with the Azure CLI](https://learn.microsoft.com/en-us/azure/cost-management-billing/automate/get-usage-data-azure-cli)

## Budget Alerts
* [Create a budget in the Azure portal](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/tutorial-acm-create-budgets?tabs=psbudget#create-a-budget-in-the-azure-portal)

**Creating Alerts at a Resource Group Scope**
> If you want to create a budget for a resource group, ensure that you navigate to one first. You can navigate to a resource group by searching for Resource groups in the Azure portal search box. Then, select a resource group from the list. Afterward, the Budgets option is available in the menu.[Create a budget in the Azure portal](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/tutorial-acm-create-budgets?tabs=psbudget#create-a-budget-in-the-azure-portal)

## FinOps Toolkit
The FinOps Toolkit offers resources for managing financial operations in Azure, including Power BI dashboards, governance workbooks, and deployment resources:
- [FinOps Toolkit Main Page](https://microsoft.github.io/finops-toolkit/)
- [Latest Releases](https://github.com/microsoft/finops-toolkit/releases/tag/v0.2)
- [FinOps Hubs](https://microsoft.github.io/finops-toolkit/hubs)
- [Power BI Dashboards](https://microsoft.github.io/finops-toolkit/power-bi)
- [Governance Workbook](https://microsoft.github.io/finops-toolkit/governance-workbook)
- [Deployment Resources](https://microsoft.github.io/finops-toolkit/resources/deploy)
- [Azure Quickstart FinOps Hub](https://learn.microsoft.com/en-us/samples/azure/azure-quickstart-templates/finops-hub/)

## Power BI Templates
Utilize these Power BI templates to visualize and manage Azure costs:
- [Cost Management Power BI Templates](https://github.com/flanakin/cost-management-powerbi/tree/main)
- [Azure Cost Management PBIT](https://github.com/rowilson/azure-cost-management-pbit/tree/main)
* [Connect to a Microsoft Customer Agreement account for PowerBI Cost Management Connector](https://learn.microsoft.com/en-us/power-bi/connect-data/desktop-connect-azure-cost-management#connect-to-a-microsoft-customer-agreement-account)

## Cost Management APIs
Directly access Azure cost and usage data through these APIs:
- [Balances: Get By Billing Account](https://docs.microsoft.com/en-us/rest/api/consumption/balances/get-by-billing-account)
- [Budgets: Get](https://docs.microsoft.com/en-us/rest/api/consumption/budgets/get)
- [Price Sheet: Get](https://docs.microsoft.com/en-us/rest/api/consumption/price-sheet/get)
- [Reservation Recommendations: List](https://docs.microsoft.com/en-us/rest/api/consumption/reservation-recommendations/list)
- [Reservation Transactions: List](https://docs.microsoft.com/en-us/rest/api/consumption/reservation-transactions/list)
- [Reservations Details: List](https://docs.microsoft.com/en-us/rest/api/consumption/reservations-details/list)
- [Reservations Summaries: List](https://docs.microsoft.com/en-us/rest/api/consumption/reservations-summaries/list)
- [Usage Details: List (Amortized and Actual Cost)](https://docs.microsoft.com/en-us/rest/api/consumption/usage-details/list)

**Exports API**
* [Exports - Get](https://learn.microsoft.com/en-us/rest/api/cost-management/exports/get?view=rest-cost-management-2023-11-01&tabs=HTTP)

**Examples**
* [Azure Cost Management JSON Body Examples](https://www.cloudsma.com/2021/03/azure-cost-management-json-body-examples/)

## Cost Management RBAC
* [Understand Microsoft Customer Agreement administrative roles in Azure](https://learn.microsoft.com/en-us/azure/cost-management-billing/manage/understand-mca-roles)

# Cost Optimization
https://techcommunity.microsoft.com/t5/core-infrastructure-and-security/mastering-azure-cost-optimization-a-comprehensive-guide/ba-p/4084926

## Reservations 
* [Virtual machine size flexibility with Reserved VM Instances](https://learn.microsoft.com/en-us/azure/virtual-machines/reserved-vm-instance-size-flexibility)
* [Self-service exchanges and refunds for Azure Reservations](https://learn.microsoft.com/en-us/azure/cost-management-billing/reservations/exchange-and-refund-azure-reservations)
* [Self-service trade-in for Azure savings plans](https://learn.microsoft.com/en-us/azure/cost-management-billing/savings-plan/reservation-trade-in)
* [Change optimize setting for Reserved VM Instances](https://learn.microsoft.com/en-us/azure/cost-management-billing/reservations/manage-reserved-vm-instance#change-optimize-setting-for-reserved-vm-instances)
* [Services that get VM reservation discounts](https://learn.microsoft.com/en-us/azure/virtual-machines/prepay-reserved-vm-instances#services-that-get-vm-reservation-discounts)
* [change-the-reservation-scope](https://learn.microsoft.com/en-us/azure/cost-management-billing/reservations/manage-reserved-vm-instance#change-the-reservation-scope)

**Permission to view Reservations**
* * [Permissions to view and manage Azure reservations](https://learn.microsoft.com/en-us/azure/cost-management-billing/reservations/view-reservations#add-a-reservations-administrator-role-or-reservations-reader-role-at-the-tenant-level)
* [Reservations Reader (RBAC)](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/management-and-governance#reservations-reader)
