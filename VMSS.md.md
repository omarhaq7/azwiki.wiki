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