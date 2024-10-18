## Overview
https://github.com/Azure/avdaccelerator/

## Core Concepts
### **MMR (Multi-media Redirects)**
* https://aka.ms/avdmmr/msi
* https://learn.microsoft.com/en-us/azure/virtual-desktop/troubleshoot-multimedia-redirection#known-issues-and-limitations
<img width="320" alt="image" src="https://github.com/omarhaq7/azwiki/assets/116299060/f17aa5eb-23b7-4a52-93d0-b9b14ac4360d">

### **Modifying Hostnames**
> Note: Modifying hostname is useful in cases where you have a developer that needs access to more than one application group. This reduces the need for multiple application groups which can quickly grow.
* [View and modify hostnames](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-viewing-and-modifying-hostnames)

### **Windows App**
* [Windows App](https://learn.microsoft.com/en-us/windows-app/overview)

## Azure Virtual Desktop Group Policy Settings

Sample commands part of a script to add certain Group Policy settings to Azure Virtual Desktop image.

1. **`bEnumerateHWBeforeSW`**:
   - This setting (`DWORD:1`) indicates that the system should prioritize hardware resources before software resources when enumerating capabilities. 

2. **`AVCHardwareEncodePreferred`**:
   - By setting this (`DWORD:1`), hardware-based encoding for AVC (H.264) is preferred over software-based encoding. 

3. **`AVC444ModePreferred`**:
   - This setting (`DWORD:1`) suggests a preference for using the AVC 444 mode, offering better color accuracy compared to the standard 4:2:0.

4. **`fDisablePNPRedir`**:
   - Setting to `DWORD:0` enables plug and play device redirection, allowing devices connected to a client to be redirected and used within the virtual desktop session.

### Code Snippet

```powershell
Add-Content 'C:\LGPO\GPUPolicies-Add.txt' "Computer`r`nSOFTWARE\Policies\Microsoft\Windows NT\Terminal Services`r`nbEnumerateHWBeforeSW`r`nDWORD:1`r`n"
Add-Content 'C:\LGPO\GPUPolicies-Add.txt' "Computer`r`nSOFTWARE\Policies\Microsoft\Windows NT\Terminal Services`r`nAVCHardwareEncodePreferred`r`nDWORD:1`r`n"
Add-Content 'C:\LGPO\GPUPolicies-Add.txt' "Computer`r`nSOFTWARE\Policies\Microsoft\Windows NT\Terminal Services`r`nAVC444ModePreferred`r`nDWORD:1"
Add-Content 'C:\LGPO\GPUPolicies-Add.txt' "Computer`r`nSOFTWARE\Policies\Microsoft\Windows NT\Terminal Services`r`nfDisablePNPRedir`r`nDWORD:0"
C:\LGPO\LGPO_30\LGPO.exe /t 'C:\LGPO\GPUPolicies-Add.txt'

[Source - AVD Accelerator](https://github.com/Azure/avdaccelerator/blob/main/workload/terraform/example/gamedevwm/packer/windows/scripts/General-CommonComponents.ps1)