## Observability tools
* [VNet Flow Logs recipes](https://blog.cloudtrooper.net/2024/05/08/vnet-flow-logs-recipes/)
* [Looking at Azure Network Watcher](https://www.georgeollis.com/network-watcher-become-a-great-troubleshooter/)
* [Azure network monitoring with synthetic traffic](https://blog.cloudtrooper.net/2024/01/23/azure-network-monitoring-with-synthetic-traffic/)
* [Monitoring Azure Networks with Alerts](https://blog.cloudtrooper.net/2023/06/28/monitoring-azure-networks-with-alerts/)
* [VNET Flow Logs](https://techcommunity.microsoft.com/t5/azure-networking-blog/network-traffic-observability-with-virtual-network-flow-logs/ba-p/4112907)

### VWAN Observability
* [Monitoring, Metrics, and Alerts with Azure Virtual WAN - YouTube](https://www.youtube.com/watch?v=X1Zisq3Xt6Q)

## S2S VPN Troubleshooting (including in VWAN)
https://learn.microsoft.com/en-us/powershell/module/az.network/update-azvpnsite?view=azps-13.3.0

**Reset VPN Gateway Connections**
`
$vpnsite = Get-AzVpnSite -ResourceGroupName <"Resource Group"> -Name <"VPN site">
Update-AzVpnSite -InputObject $vpnsite
`

Cmdlets for reference:
[Get-AzVpnSite (Az.Network) | Microsoft Learn](https://learn.microsoft.com/en-us/powershell/module/az.network/get-azvpnsite?view=azps-13.3.0)
[Update-AzVpnSite (Az.Network) | Microsoft Learn](https://learn.microsoft.com/en-us/powershell/module/az.network/update-azvpnsite?view=azps-13.3.0)

## Latency & performance tools
> Network testing doing file transfers is not reccomended because that has dependency on storage and cannot tell if it is a network issue or a storage issue, not to mention most built-in copy tools (think Windows File Explorer drag and drop, Linux scp, rsync) use a single TCP stream, which won't get much throughput. Recommended approach is to test network throughput is to use at least 2 endpoints on each side and use a tool like
[iPerf](https://iperf.fr/)
or
[NTTTCP](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-bandwidth-testing?tabs=linux)
(with NTTTCP preferred because iPerf has challenges hashing the multiple streams to different cores) with at least 100 threads/streams per client

**Microsoft Latency Tool**
* https://learn.microsoft.com/en-us/azure/networking/azure-network-latency?tabs=Americas%2CWestUS

## Subnetting tools
* https://azure-subnet-copilot.vercel.app/ (subnet calculator)
* https://stefanstranger.github.io/2024/03/23/AzureNetworkSubnettingMadeEasy/