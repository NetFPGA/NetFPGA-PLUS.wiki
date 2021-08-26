# License Information

### Vivado Editions
Please use **System Edition** (or possibly **Design Edition**). 
We recommend to use System Edition (If anyone use Design Edition and work it, please let us know).
Webpack edition does not support Ultrascale+ devices.

### 100G Ethernernet Subsystem
You can get the license from [here](https://www.xilinx.com/products/intellectual-property/cmac_usplus.html]) for free of charge.

### The critical warning 
```
CRITICAL WARNING: [Vivado 12-1790] Evaluation License Warning: This design contains one or more IP cores that use separately licensed features. If the design has been configured to make use of evaluation features, please note that these features will cease to function after a certain period of time. Please consult the core datasheet to determine whether the core which you have configured will be affected. Evaluation features should NOT be used in production systems.

Evaluation cores found in this design:
   IP core 'cmac_usplus_1' (cmac_usplus_core) was generated with multiple features:
       IP feature 'cmac_an_lt@2020.05' was enabled using a design_linking license.
       IP feature 'cmac_usplus@2020.05' was enabled using a bought license.
   IP core 'cmac_usplus_0' (cmac_usplus_core) was generated with multiple features:
       IP feature 'cmac_an_lt@2020.05' was enabled using a design_linking license.
       IP feature 'cmac_usplus@2020.05' was enabled using a bought license.
```
Since open-nic does not use AN/LT logic, you can ignore this warning.
This warning was discussed in [the forum](https://forums.xilinx.com/t5/Ethernet/Critical-Warning-of-CMAC-example-design/td-p/847931).


