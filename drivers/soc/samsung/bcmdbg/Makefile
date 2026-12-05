# SPDX-License-Identifier: GPL-2.0-or-later

ccflags-y += -I$(srctree)/drivers/soc/samsung/exynos/debug
ccflags-y += -I$(srctree)/sound/soc/samsung/exynos/abox
ccflags-y += -I$(srctree)/sound/soc/samsung/exynos/vts
ccflags-y += -I$(srctree)/drivers/pinctrl/samsung

obj-$(CONFIG_EXYNOS_BCM_DBG) += exynos-bcm.o
obj-$(CONFIG_EXYNOS_BCM_DBG_GNR) += exynos-bcm.o
exynos-bcm-y += \
	exynos-bcm_dbg.o \
	exynos-bcm_dbg-dt.o
exynos-bcm-$(CONFIG_EXYNOS_BCM_DBG_DUMP) += exynos-bcm_dbg-dump.o
