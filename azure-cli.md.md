# Azure CLI Quick Reference Guide

This page serves as a quick reference for the most frequently used Azure CLI commands, essential for Azure administration tasks including resource management, network configuration, and Azure Policy administration.

## Resources
**Basics** 
* [Azure CLI Basics](https://techcommunity.microsoft.com/t5/microsoft-reactor/azure-cli-basics/m-p/3682226)

**CLI Extensions**
* [Available Azure CLI extensions](https://learn.microsoft.com/en-us/cli/azure/azure-cli-extensions-list)
* [Use and manage extensions with the Azure CLI](https://learn.microsoft.com/en-us/cli/azure/azure-cli-extensions-overview)
> `az extension list-available --output table`

## Prerequisites
- Azure CLI installed ([Installation guide](https://docs.microsoft.com/cli/azure/install-azure-cli))

## Common Commands
### Sign-in 

- **Sign in using managed identity**: 'az login --identity'
- **Sign in using user-assigned managed identity**: 'az login --identity --username <client_id|object_id|resource_id>'



### Resource Management
- **Create a resource group**: `az group create --name <GroupName> --location <Location>`
- **List resource groups**: `az group list --output table`
- **Delete a resource group**: `az group delete --name <GroupName>`

### Azure Policy
- **Initiate a policy scan**: 'az policy state trigger-scan --no-wait'
- **Assign a policy**: `az policy assignment create --name <AssignmentName> --scope <Scope> --policy <PolicyId>`
- **List policy assignments**: `az policy assignment list`
- **Delete a policy assignment**: `az policy assignment delete --name <AssignmentName>`

### Storage Accounts
- **Create a storage account**: `az storage account create --name <AccountName> --resource-group <GroupName> --location <Location> --sku Standard_LRS`
- **List storage accounts**: `az storage account list`

### Networking
- **Check network traffic on a specific eth interface**: `ethtool -S eth0 | grep ' vf_'`
- **Create a virtual network**: `az network vnet create --resource-group <GroupName> --name <VNetName> --address-prefix 10.0.0.0/16`
- **Create a subnet**: `az network vnet subnet create --resource-group <GroupName> --vnet-name <VNetName> --name <SubnetName> --address-prefixes 10.0.0.0/24`
* **Check ExR Direct port availability** `az network express-route port location show -l "Equinix-San-Jose-SV1"` [CLI Ref](https://learn.microsoft.com/en-us/azure/expressroute/expressroute-howto-expressroute-direct-cli#resources)

### Azure Active Directory / Entra ID
- **Create a user**: `az ad user create --display-name <DisplayName> --password <Password> --user-principal-name <UserPrincipalName>`
- **List users**: `az ad user list`
- **Delete a user**: `az ad user delete --id <UserPrincipalName>`
- **Add managed identity to a group**: `az ad group member add --group <Group Object ID or Name> --member-id <Object ID of your managed identity>`

### Deployment Stacks
- **Create an Deployment stack and exclude a security principal (User, Group or SPN)**: `az stack group create --name teststack --resource-group stack-rg --template-file main.bicep --deny-settings-mode denyDelete --deny-settings-excluded-principals '<principalobjectid>'`

## Virtual Machines
- **Create a VM**: `az vm create --resource-group <GroupName> --name <VMName> --image UbuntuLTS --generate-ssh-keys`
- **Start a VM**: `az vm start --resource-group <GroupName> --name <VMName>`
- **Stop a VM**: `az vm stop --resource-group <GroupName> --name <VMName>`

**Searching for specific SKUs**
* `az vm list-sizes -l westus2 | grep Standard_F`

**Availability Zones & Viewing Restrictions**
* az vm list-skus --location centralus --zone --all --output table
* **To include SKUs with restrictions, use the --all parameter** az vm list-skus --location centralus --resource-type virtualMachines --zone --all --output table
* [Resolve errors for SKU not available](https://learn.microsoft.com/en-us/azure/azure-resource-manager/troubleshooting/error-sku-not-available?tabs=azure-cli#availability-zones)

## Additional Resources
For a comprehensive guide and additional commands, refer to the [Azure CLI documentation](https://docs.microsoft.com/cli/azure/).

# Random CLI stuff
to verify environment paths are correct: $env:PATH -split ';'

