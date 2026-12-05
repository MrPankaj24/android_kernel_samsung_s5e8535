# SPDX-License-Identifier: GPL-2.0-or-later

ccflags-y += -I$(src)
ccflags-y += -I$(srctree)/drivers/iommu/samsung
ccflags-y += -I$(srctree)/drivers/soc/samsung/exynos/debug
ccflags-y += -I$(srctree)/sound/soc/samsung/exynos/abox
ccflags-y += -I$(srctree)/drivers/pci/controller/dwc
ccflags-y += -I$(srctree)/drivers/pinctrl/samsung
ccflags-y += -I$(srctree)/drivers/phy/samsung/usb
ccflags-y += -I$(srctree)/drivers/usb/gadget/function

obj-$(CONFIG_EXYNOS_MODEM_IF) += cpif.o
cpif-y += \
	modem_main.o \
	modem_variation.o \
	modem_io_device.o \
	net_io_device.o \
	io_device.o \
	bootdump_io_device.o \
	modem_utils.o \
	link_device.o \
	link_device_memory_flow_control.o \
	link_device_memory_debug.o \
	modem_notifier.o \
	link_device_memory_snapshot.o \
	link_device_memory_legacy.o
cpif-$(CONFIG_LINK_DEVICE_WITH_SBD_ARCH) += link_device_memory_sbd.o
cpif-$(CONFIG_LINK_DEVICE_PCIE) += s51xx_pcie.o
cpif-$(CONFIG_LINK_DEVICE_PCIE_IOMMU) += link_device_pcie_iommu.o
cpif-$(CONFIG_SEC_MODEM_S5000AP) += modem_ctrl_s5000ap.o
cpif-$(CONFIG_CP_PKTPROC) += \
	link_rx_pktproc.o \
	link_rx_pktproc_perftest.o
cpif-$(CONFIG_CP_PKTPROC_DL_PDSC) += cpif_pdsc_mng.o
cpif-$(CONFIG_CP_PKTPROC_UL) += link_tx_pktproc.o
cpif-$(CONFIG_CP_BTL) += cp_btl.o
cpif-$(CONFIG_CPIF_TP_MONITOR) += cpif_tp_monitor.o
cpif-$(CONFIG_MODEM_IF_LEGACY_QOS) += cpif_qos_info.o
ifneq ($(filter y m,$(CONFIG_EXYNOS_CPIF_IOMMU) $(CONFIG_EXYNOS_CPIF_IOMMU_V9) $(CONFIG_CP_PKTPROC)),)
cpif-y += cpif_netrx_mng.o
endif
ifneq ($(filter y m,$(CONFIG_EXYNOS_CPIF_IOMMU) $(CONFIG_EXYNOS_CPIF_IOMMU_V9) $(CONFIG_CP_PKTPROC)),)
cpif-y += cpif_vmapper.o
endif
ifneq ($(filter y m,$(CONFIG_SEC_MODEM_S5000AP) $(CONFIG_SEC_MODEM_S5400) $(CONFIG_SEC_MODEM_S5410)),)
cpif-y += modem_ctrl.o
endif
ifneq ($(filter y m,$(CONFIG_SEC_MODEM_S5400) $(CONFIG_SEC_MODEM_S5410)),)
cpif-y += modem_ctrl_s5100.o
endif

obj-$(CONFIG_MCU_IPC) += mcu_ipc.o

obj-$(CONFIG_SHM_IPC) += shm_ipc.o

obj-$(CONFIG_CPIF_CMA_MEM) += cpif_cma_mem.o

obj-$(CONFIG_BOOT_DEVICE_SPI) += boot_device_spi.o

obj-$(CONFIG_CPIF_MEMORY_LOGGER) += cpif_memlogger.o

obj-$(CONFIG_CPIF_PAGE_RECYCLING) += cpif_page.o

obj-$(CONFIG_CPIF_DIRECT_DM) += direct_dm.o

obj-$(CONFIG_CPIF_VENDOR_HOOK) += hook.o

obj-$(CONFIG_CPIF_DINET) += cpif_dinet.o

obj-$(CONFIG_EXYNOS_MODEM_IF_KUNIT_TEST) += test/
