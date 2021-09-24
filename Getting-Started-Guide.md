Welcome to the NetFPGA-PLUS getting started guide!

This guide is for new users. It covers:

 - System Requirements.
 - Downloading the code repository.
 - Installation.
 - Testing your board.
 - What to do next!

Let's get started...

## Section I: System Requirement
### Operating Systems
NetFPGA-PLUS uses xilinx [open-nic-driver](https://github.com/Xilinx/open-nic-driver), which recommends **Ubuntu 18.04 (Linux Kernel 4.15.0 or 5.3.0)**.
The [Reference Operating System](https://github.com/NetFPGA/NetFPGA-PLUS/wiki/Reference-Operating-System-Setup-Guide) page will provide you instructions about how to set up the development system.

### Xilinx Tools
For any development of NetFPGA-PLUS, [Xilinx Vivado Design Suite 2020.2](https://www.xilinx.com/support/download/index.html/content/xilinx/en/downloadNav/vivado-design-tools/2020-2.html) is required.


### Xilinx design and Xilinx IP license 
NetFPGA-PLUS uses Xilinx [open-nic-shell](https://github.com/Xilinx/open-nic-shell) for CMAC, QDMA, and system config subsystem.
To use Xilinx CMAC IP, a license would be required. Please see this [License Information](https://github.com/NetFPGA/NetFPGA-PLUS/wiki/License-Information) page or [open-nic-shell](https://github.com/Xilinx/open-nic-shell#cmac-license) page.

### Host Motherboard
 Please refer to [here](https://www.xilinx.com/products/boards-and-kits/alveo/qualified-servers.html)
### Other Stuff
You need a micro-USB cable to access the JTAG chain or serial port of the reference design.

## Section II: Get the code base for NetFPGA-PLUS

```
$ git clone git@github.com:NetFPGA/NetFPGA-PLUS-dev.git
```
For more information about git and GitHub in general, please consult GitHub help.
Further building instructions are referred to [here](https://github.com/NetFPGA/NetFPGA-PLUS/wiki/Building-Your-First-Project)

## Section III: NetFPGA-PLUS

NetFPGA-PLUS supports Alveo Series FPGAs and Ultrascale+ FPGAs.
 - [Xilinx VCU1525 (discontinued)](https://www.xilinx.com/products/boards-and-kits/vcu1525-a.html)
 - [Alveo U200](https://www.xilinx.com/products/boards-and-kits/alveo/u200.html)
 - [Alveo U250](https://www.xilinx.com/products/boards-and-kits/alveo/u250.html)
 - [Alveo U280](https://www.xilinx.com/products/boards-and-kits/alveo/u280.html)

## Section IV: Know Issues and Trouble Shoot

If you found any bugs or issues, please report on **issues** on this repo.
