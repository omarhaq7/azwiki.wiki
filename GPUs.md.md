# Overview

## Drivers
* [Install NVIDIA GPU drivers on N-series VMs running Windows](https://learn.microsoft.com/en-us/azure/virtual-machines/windows/n-series-driver-setup#nvidia-gridvgpu-drivers)
* [azhpc-extensions-nvidiaGPU](https://github.com/Azure/azhpc-extensions/blob/master/NvidiaGPU/resources.json)
* https://learn.microsoft.com/en-us/azure/virtual-machines/windows/n-series-driver-setup
* https://github.com/Azure/azhpc-extensions/blob/master/NvidiaGPU/resources.json

**Setting up GPU-accelerated frame encoding**
[Configure GPU-accelerated frame encoding](https://learn.microsoft.com/en-us/azure/virtual-desktop/virtual-desktop-fall-2019/configure-vm-gpu-2019#configure-gpu-accelerated-frame-encoding)


## Benchmarking
* [Connection graphics data](https://learn.microsoft.com/en-us/azure/virtual-desktop/connection-latency#connection-graphics-data-preview)
   >  For Remote desktop scenarios with GPUs, one way we recommend looking at is the various aspects of connection graphics data for the RDP sessions
* [Diagnose graphics performance issues in Remote Desktop](https://learn.microsoft.com/en-us/azure/virtual-desktop/remotefx-graphics-performance-counters)

## GPU Instaces for Game Streaming & Graphics
* https://learn.microsoft.com/en-us/azure/virtual-machines/ngads-v-620-series
* https://learn.microsoft.com/en-us/azure/virtual-machines/nva10v5-series 
* https://learn.microsoft.com/en-us/azure/virtual-machines/nct4-v3-series

## GPU Instances for AI Workloads
* [ND H200 v5 series Launch Blog](https://azure.microsoft.com/en-us/blog/microsoft-launches-latest-azure-virtual-machines-optimized-for-ai-supercomputing-the-nd-h200-v5-series/)

## Field Notes
* The A10 solution provides a way to assign a partial GPU to the VM whereas the T4 utilizes the entire GPU via a passthrough assignment (DDA).  The largest A10 has 22GiB of VRAM with ECC enabled whereas the T4 has a total of 16GiB of VRAM without ECC.  

* Recommend comparing NV36ads_A10_v5 (if needed with hyperthreading turned OFF on the VM which gives 18 physical cores) with the NV16as_T4_v3 (16 physical cores).  Run comparisons at different resolutions and FPS of the game benchmark, multiple streams if that is possible and compare the results. 

* We do not recommend using RDP for testing viz heavy benchmarks like games and they can use PCoIP OR Parsec to remote in.  Some of the benchmarks that can be used for tests are Unigine Superposition, Unigine Heaven, 3DMark and SpecViewPerf (latest release).  

