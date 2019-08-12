1.SDK包为什么是.bin包，.bin是什么组织形式？
2.DTS是谁传给内核，应该怎么编译？

2019年8月12日09:24:31
TI SDK path
http://software-dl.ti.com/processor-sdk-linux/esd/docs/latest/linux/index.html

http://software-dl.ti.com/processor-sdk-linux/esd/docs/latest/linux/Foundational_Components_Kernel_Drivers.html#pcie-end-point

3.	
epc = devm_pci_epc_create(dev, &epc_ops);

static const struct dw_pcie_ep_ops pcie_ep_ops = {
	.ep_init = dra7xx_pcie_ep_init,
	.raise_irq = dra7xx_pcie_raise_irq,
	.get_features = dra7xx_pcie_get_features,