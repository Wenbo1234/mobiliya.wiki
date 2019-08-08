## 需求
TI的am57xx-evm的pcie的EP；
实现EP的驱动；
## 实现
1.修改DTS
To configure dra7-evm in EP mode:

diff --git a/arch/arm/boot/dts/dra7-evm.dts b/arch/arm/boot/dts/dra7-evm.dts
index eedd930..93d9f17 100644
--- a/arch/arm/boot/dts/dra7-evm.dts
+++ b/arch/arm/boot/dts/dra7-evm.dts
@@ -1084,7 +1084,7 @@
        vdd-supply = <&smps7_reg>;
 };

-&pcie1_rc {
+&pcie1_ep {
        status = "okay";
 };

2.
[    0.704646] dra7-pcie 51000000.pcie: Linked as a consumer to phy-4a094000.pci                                                                                                                                                             ephy.3
[    0.705012] OF: PCI: host bridge /ocp/axi@0/pcie@51000000 ranges:
[    0.705049] OF: PCI:    IO 0x20003000..0x20012fff -> 0x00000000
[    0.705073] OF: PCI:   MEM 0x20013000..0x2fffffff -> 0x20013000
[    1.705362] dra7-pcie 51000000.pcie: phy link never came up
[    1.705501] dra7-pcie 51000000.pcie: PCI host bridge to bus 0000:00
[    1.705515] pci_bus 0000:00: root bus resource [bus 00-ff]
[    1.705528] pci_bus 0000:00: root bus resource [io  0x0000-0xffff]
[    1.705540] pci_bus 0000:00: root bus resource [mem 0x20013000-0x2fffffff]
[    1.705858] PCI: bus0: Fast back to back transfers disabled
[    1.705948] PCI: bus1: Fast back to back transfers enabled
[    1.705986] pci 0000:00:00.0: BAR 0: assigned [mem 0x20100000-0x201fffff 64bi                                                                                                                                                             t]
[    1.706005] pci 0000:00:00.0: PCI bridge to [bus 01-ff]
[    1.706331] pcieport 0000:00:00.0: Signaling PME with IRQ 174
[    1.706456] pcieport 0000:00:00.0: AER enabled with IRQ 174