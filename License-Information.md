# License Information

### Vivado Editions
Please use **System Edition** (or possibly **Design Edition**). 
We recommend to use System Edition (If anyone use Design Edition and work it, please let us know).
Webpack edition does not support Ultrascale+ devices.

### 100G Ethernernet Subsystem
You can get the license from [here](https://www.xilinx.com/products/intellectual-property/cmac_usplus.html]) for free of charge.

### The critical warning 
```
CRITICAL WARNING: [Vivado 12-2285] Cannot set LOC property of instance 'u_xilinx_wrapper/xil
inx_nic_shell/inst/cmac_subsystem_inst/cmac_wrapper_inst/cmac_wrapper[1].cmac_inst/inst/i_cmac_usplus_1_top/cmac_usplus_inst'... Instance u_xilinx_wrapper/xilinx_nic_shell
/inst/cmac_subsystem_inst/cmac_wrapper_inst/cmac_wrapper[1].cmac_inst/inst/i_cmac_usplus_1_top/cmac_usplus_inst can not be placed in CMACE4 of site CMACE4_X0Y7 because the bel is occupied by u_xilinx_wrapper/xilinx_nic_shell/inst/cmac_subsystem_inst/cmac_wrapper_inst/cmac_wrapper[0].cmac_inst/inst/i_cmac_usplus_0_top/cmac_usplus_inst. This could be caused by bel constraint conflict [/home/user/NetFPGA-PLUS/hw/projects/reference_switch/hw/project/reference_switch.srcs/sources_1/ip/xilinx_shell_ip/pr
oj/cmac_usplus_1/synth/cmac_usplus_1.xdc:54]
```
For now, you can ignore this message.
