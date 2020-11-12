### Intro and prerequisites 
Always ensure that the selected motherboard, CPU and chipset combination is compatible with the FELIX card. If you are unsure, please get in touch with Upstream DAQ developers before you test with a potentially incompatible server. (The FELIX most probably won't work on desktop, but on server grade hardware environments. Testing on AMD EPYC is ongoing, there is no stable release yet.)

This documentation assumes that you are using an FLX-712 card, on a Linux CentOS 7 operating system. (Instructions might differ for BNL-711 and VC709 boards. Testing with CentOS 8 is ongoing, there is no stable release yet.)

### Hardware installation
1. Connect FELIX-712 to a PCIe slot, which is at least Gen3 and x16

2. The card requires 12V auxiliary power, connected from either the power supply unit (PSU), or directly from the motherboard. This is typically the same cable that feeds power for GPUs. Always check your motherboard's user-manual, as many vendors have proprietary pinouts on the motherboard side! (E.g.: The Supermicro boards usually need this particular cable: SM CBL-PWEX-0665 Pcle 8pinfe )

3. Depending on the firmware loaded or flashed on the card, the device should be visible under `lspci`. One of the two commands should result with PCIe endpoints visible:
```
 lspci | grep Xilinx
 lspci | grep CERN 
```
If there is no output, ensure the following: The card is powered correctly, there is a valid firmware flashed on the partitions.

4. In order to program a different firmware to the FELIX, connect the JTAG programmer to the card, and the USB to a machine where you have Vivado Labs installed. (For further and in-depth description, please refer to the User Manual's section:
https://atlas-project-felix.web.cern.ch/atlas-project-felix/user/felix-user-manual/versions/4.0.6/4_firmware_programming.html#_4_2_firmware_programming