# Changes for the Allwinner A133

This is a copy of img-pvr v1.0.0 (JimVulkan/img-pvr, a Mesa-based Vulkan driver for the PowerVR DDK 1.11 kernel
driver) with fixes made while running it on an A133 tablet (GE8300). The first commit is the unchanged v1.0.0
release; every later commit is one fix, and its message explains the problem.

Kernel module: https://github.com/javad123javad/a133-pvrsrvkm
Build scripts and tests: https://github.com/javad123javad/a133-gpu-tests

The fixes were written with the help of an AI assistant (Claude) and have not been sent to Mesa.
The driver is experimental and not conformant: it only starts with `PVR_I_WANT_A_BROKEN_VULKAN_DRIVER=1`.
