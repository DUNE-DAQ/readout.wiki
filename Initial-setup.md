### Intro and prerequisites 
Always ensure that the selected motherboard, CPU and chipset combination is compatible with the FELIX card. If you are unsure, please get in touch with Upstream DAQ developers before you acquire an incompatible server. (The FELIX most probably won't work on desktop, but on server grade hardware environments. Testing on AMD EPYC is ongoing, there is no stable release yet.)

This documentation assumes that you are using an FLX-712 card, on a Linux CentOS 7 operating system. (Testing with CentOS 8 is ongoing, there is no stable release yet.)

### Hardware installation
1. Connect FELIX-712 to a PCIe slot, which is at least Gen3 and x16
2. The card requires 12V auxiliary power, connected from either the power supply unit (PSU), or directly from the motherboard. This is typically the same cable that feeds power for GPUs. Always check your motherboard's user-manual, as many vendors have proprietary pinouts on the motherboard side! (E.g.: The Supermicro boards usually need this particular cable: SM CBL-PWEX-0665 Pcle 8pinfe )
3. Depending on the firmware loaded or flashed on the card, the device should be visible under `lspci`:
```
 lspci | grep Xil
```
4. Connect JTAG
Install JTAG driver from Xilinx installation path
```
sudo source /scratch/Xilinx/Vivado/201*/data/xicom/cable_drivers/lin64/digilent/install_digilent.sh
```