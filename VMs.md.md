# Overview
## SKUs
* [Sizes for virtual machines in Azure](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes)
* [Virtual Machine series](https://azure.microsoft.com/en-us/pricing/details/virtual-machines/series/)
* [Virtual machines selector](https://azure.microsoft.com/en-us/pricing/vm-selector/)

## Extensions 
* [Azure virtual machine extensions and features](https://learn.microsoft.com/en-us/azure/virtual-machines/extensions/overview)

## Spot VMs
**General**
* [Use Azure Spot Virtual Machines](https://learn.microsoft.com/en-us/azure/virtual-machines/spot-vms)
* [How to build workloads on spot virtual machines](https://learn.microsoft.com/en-us/azure/architecture/guide/spot/spot-eviction)

**Pricing Considerations**
* [Azure Spot Virtual Machines pricing tool](https://azure.microsoft.com/en-us/pricing/spot-advisor/)
* [Frequently asked questions about Spot Virtual Machines](https://azure.microsoft.com/en-in/products/virtual-machines/spot#faq)
![image](https://github.com/user-attachments/assets/073a29ca-9af8-4b03-bb51-f65f7fe3e95c)

## VM Billing
**VM States and Billing**
* https://learn.microsoft.com/en-us/azure/virtual-machines/states-billing#power-states-and-billing

## Zonal Considerations
* [Create a Zonal Virtual Machine in an Azure-selected Zone](https://learn.microsoft.com/en-us/azure/virtual-machines/create-portal-availability-zone#create-a-zonal-virtual-machine-in-an-azure-selected-zone)

# Disks
## General Topics
* https://learn.microsoft.com/en-us/azure/virtual-machines/disks-enable-performance?tabs=azure-cli

**Disk Resizing**
[Expand without downtime](https://learn.microsoft.com/en-us/azure/virtual-machines/windows/expand-os-disk#expand-without-downtime)

**Disk APIs**
* [Disks - Create Or Update](https://learn.microsoft.com/en-us/rest/api/compute/disks/create-or-update?view=rest-compute-2024-07-01&tabs=HTTP#create-a-managed-disk-with-premium-v2-account-type.)

## NVMe
* [FAQ for remote NVMe disks](https://learn.microsoft.com/en-us/azure/virtual-machines/enable-nvme-remote-faqs)
* [NVMe-Preflight-Check](https://github.com/Azure/SAP-on-Azure-Scripts-and-Utilities/tree/main/NVMe-Preflight-Check)
* [Converting Azure Virtual Machines running Windows from SCSI to NVMe](https://techcommunity.microsoft.com/blog/sapapplications/converting-azure-virtual-machines-running-windows-from-scsi-to-nvme/4192583)
* [Converting Virtual Machines Running Linux from SCSI to NVMe](https://learn.microsoft.com/en-us/azure/virtual-machines/nvme-linux)

## Disk Backups
* [Overview of Azure Disk Backup](https://learn.microsoft.com/en-us/azure/backup/disk-backup-overview)

## VM/VMSS Connectivity

### Entra Sign in
* [Sign in to a Linux virtual machine in Azure by using Microsoft Entra ID and OpenSSH](https://learn.microsoft.com/en-us/entra/identity/devices/howto-vm-sign-in-azure-ad-linux)

* [Meet requirements for login with Microsoft Entra ID using OpenSSH certificate-based authentication](https://learn.microsoft.com/en-us/entra/identity/devices/howto-vm-sign-in-azure-ad-linux#meet-requirements-for-login-with-microsoft-entra-id-using-openssh-certificate-based-authentication)

### Bastion
* [Connect to a VM using Bastion and a Linux native client](https://learn.microsoft.com/en-us/azure/bastion/connect-vm-native-client-linux)
* [Connect to a Linux VM (Using Azure Bastion)](https://learn.microsoft.com/en-us/azure/bastion/connect-vm-native-client-linux#ssh)
* [Connecting to VMs (useful table to understand how to connect from native clients)](https://learn.microsoft.com/en-us/azure/bastion/native-client#connect)

### Connectivity Issues / Troubleshooting
* [Troubleshoot SSH connections to an Azure Linux VM that fails, errors out, or is refused](https://learn.microsoft.com/en-us/troubleshoot/azure/virtual-machines/linux/troubleshoot-ssh-connection)
* [Fix Permission denied (publickey) SSH Error in Linux](https://linuxhandbook.com/fix-permission-denied-publickey/)

## VM Networking
* [Microsoft Azure Network Adapter overview](https://learn.microsoft.com/en-us/azure/virtual-network/accelerated-networking-mana-overview)

## Operations & Troubleshooting
### Connectivity Problems
* [Troubleshoot Azure VM connectivity problems](https://learn.microsoft.com/en-us/azure/virtual-network/troubleshoot-vm-connectivity)

## Image Management
https://learn.microsoft.com/en-us/azure/virtual-machines/windows/prepare-for-upload-vhd-image
https://learn.microsoft.com/en-us/azure/virtual-machines/windows/tutorial-custom-images

**Compute Gallery CLI Reference**
* https://learn.microsoft.com/en-us/cli/azure/sig/image-definition?view=azure-cli-latest

**Working with Packer**
* https://developer.hashicorp.com/packer/integrations/hashicorp/azure/latest/components/builder/arm#shared-image-gallery-destination
* [Using Packer to create Azure Machine Images](https://jakewalsh.co.uk/using-packer-to-create-azure-machine-images/)

**Terraform Examples**
* [Terraform - Azure Compute Gallery Deployment and Image Management](https://www.jorgebernhardt.com/terraform-azure-computer-gallery/)

**VHDs & Image Gallery Alternatives**
* [Create a managed disk from a VHD file in a storage account in the same subscription with CLI (Linux)](https://learn.microsoft.com/en-us/azure/virtual-machines/scripts/create-managed-disk-from-vhd)
* [Bringing and creating Linux images in Azure](https://learn.microsoft.com/en-us/azure/virtual-machines/linux/imaging)
* [az image copy](https://learn.microsoft.com/en-us/cli/azure/image?view=azure-cli-latest#az-image-copy)
* [Copy an Azure Image from a subscription to another](https://www.starwindsoftware.com/blog/copy-an-azure-image-from-a-subscription-to-another/#:~:text=So,%20if%20you%20want%20to%20give%20an%20Azure%20access%20to)

##Clock Operations
**Related to Invariant TSC (Time Stamp Count)**
* [Clock source options in Azure VMs](https://learn.microsoft.com/en-us/azure/sap/workloads/hana-vm-operations#clock-source-options-in-azure-vms)

### Windows Images with different languages
General Notes
* When deploying images that need local language its best just to get the ISO from Microsoft and download the specific ISO in the language that you want vs trying to install the specific language pack
* https://www.microsoft.com/en-us/software-download/windows10
* https://learn.microsoft.com/en-us/azure/virtual-desktop/language-packs

## VM Maintenance
* [User-initiated maintenance](https://learn.microsoft.com/en-us/azure/virtual-machines/windows/scheduled-events#user-initiated-maintenance)
* https://techcommunity.microsoft.com/t5/azure-architecture-blog/demystifying-azure-vm-maintenance-a-practical-guide-to/ba-p/4077523?WT.mc_id=DT-MVP-5001664

## VM/VMSS Snapshots

* https://learn.microsoft.com/en-us/azure/virtual-machines/snapshot-copy-managed-disk?tabs=portal
* https://learn.microsoft.com/en-us/azure/virtual-machines/disks-incremental-snapshots?tabs=azure-cli
* https://dubeyanjali1303.medium.com/azure-vm-snapshots-3347979f6422
* https://github.com/CorgiDev/AzureVMSnapshots

***

# VMSS

## Extensions (specific for VMSS)
* [Sequence extension provisioning in Virtual Machine Scale Sets](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-extension-sequencing)

## Placement Groups & VMSS
* Scale sets created from custom images (VM images you create and upload yourself) can currently scale up to 1000 VMs. Plan for multiple scale sets for more than 1000 instances.
* Choose Scale sets with Uniform orchestration. Virtual Machine Scale Sets with Uniform orchestration use a virtual machine profile or template to scale up to desired capacity.
* Set the singlePlacementGroup property to false. If a scale set property called singlePlacementGroup is set to false, the scale set can be composed of multiple placement groups and has a range of 0-1,000 VMs. 
* Use Azure Managed Disks.
* A scale set is defined with a single subnet - make sure your subnet has an address space large enough for all the VMs you need. Allow for an address space 20% greater than the number of VMs you plan to scale to.
* By default, a scale set overprovisions (creates extra VMs at deployment time or when scaling out, which you are not charged for) to improve deployment reliability and performance. 

> Example: $ az vmss show --resource-group <rgname> --name <name> --query "singlePlacementGroup"
false
> To change via CLI: az vmss update --set {propertyPath}={value}
> Also be sure to enable overprovisioning

**Converting an existing scale set to span multiple placement groups**
* [Converting an existing scale set to span multiple placement groups](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-placement-groups#converting-an-existing-scale-set-to-span-multiple-placement-groups)