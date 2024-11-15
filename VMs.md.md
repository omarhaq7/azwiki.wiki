# Overview
## SKUs
* [Sizes for virtual machines in Azure](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes)
* [Virtual Machine series](https://azure.microsoft.com/en-us/pricing/details/virtual-machines/series/)
* [Virtual machines selector](https://azure.microsoft.com/en-us/pricing/vm-selector/)

## Spot VMs
**General**
* [Use Azure Spot Virtual Machines](https://learn.microsoft.com/en-us/azure/virtual-machines/spot-vms)
* [How to build workloads on spot virtual machines](https://learn.microsoft.com/en-us/azure/architecture/guide/spot/spot-eviction)

**Pricing Considerations**
* [Azure Spot Virtual Machines pricing tool](https://azure.microsoft.com/en-us/pricing/spot-advisor/)
* [Frequently asked questions about Spot Virtual Machines](https://azure.microsoft.com/en-in/products/virtual-machines/spot#faq)
![image](https://github.com/user-attachments/assets/073a29ca-9af8-4b03-bb51-f65f7fe3e95c)


## Zonal Considerations
* [Create a Zonal Virtual Machine in an Azure-selected Zone](https://learn.microsoft.com/en-us/azure/virtual-machines/create-portal-availability-zone#create-a-zonal-virtual-machine-in-an-azure-selected-zone)

# Disks
## General Topics
* https://learn.microsoft.com/en-us/azure/virtual-machines/disks-enable-performance?tabs=azure-cli

## Disk Backups
* [Overview of Azure Disk Backup](https://learn.microsoft.com/en-us/azure/backup/disk-backup-overview)

**Disk Resizing**
[Expand without downtime](https://learn.microsoft.com/en-us/azure/virtual-machines/windows/expand-os-disk#expand-without-downtime)

# VM Networking
* [Microsoft Azure Network Adapter overview](https://learn.microsoft.com/en-us/azure/virtual-network/accelerated-networking-mana-overview)

# Operations & Troubleshooting
## Connectivity Problems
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