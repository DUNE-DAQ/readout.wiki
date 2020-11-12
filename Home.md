# Welcome to the udaq-readout wiki!

## Disclaimer
These wiki pages don't meant to be a replacement of the official FELIX User Manual. For a much more detailed documentation, always refer to that appropriate RegMap's and device's user manaul, that are found under:
https://atlas-project-felix.web.cern.ch/atlas-project-felix/ 

## FELIX

### Hardware installation
Check compatibility of server specifications. Only motherboards with Wupper firmware will work.

Connect FELIX-712 to PCIe x16 slot
Connect FELIX-712 PCIe power connector to the motherboard (check connection of the motherboard; in our case, a CPU-to-PCIe GPU 8pin power cable was needed) (in our case it was SM CBL-PWEX-0665 Pcle 8pinfe)
Check if device is found:
```
 lspci | grep Xil
```
Connect JTAG
Install JTAG driver from Xilinx installation path
```
sudo source /scratch/Xilinx/Vivado/201*/data/xicom/cable_drivers/lin64/digilent/install_digilent.sh
```

Todo: cleanup this:
https://hackmd.io/kUdNHCiKTMGopb7KPomRNw
