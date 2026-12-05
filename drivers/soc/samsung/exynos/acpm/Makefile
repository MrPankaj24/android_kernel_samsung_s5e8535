# SPDX-License-Identifier: GPL-2.0-or-later

ccflags-y += -I$(srctree)/drivers/soc/samsung/exynos/debug

obj-$(CONFIG_EXYNOS_ACPM) += exynos-acpm.o
exynos-acpm-y += \
	acpm.o \
	acpm_ipc.o
ifdef CONFIG_EXYNOS_MFD_I3C
exynos-acpm-y += acpm_mfd_i3c.o
else
exynos-acpm-y += acpm_mfd_spmi.o
endif

obj-$(CONFIG_EXYNOS_FLEXPMU_DBG) += exynos-flexpmu-dbg.o
exynos-flexpmu-dbg-y += flexpmu_dbg.o

obj-$(CONFIG_EXYNOS_ACPM_PLGDBG) += plugin_dbg.o

obj-$(CONFIG_EXYNOS_ACPM_MFD_BUS) += acpm-mfd-bus.o
acpm-mfd-bus-y += acpm_mfd_bus.o

obj-$(CONFIG_EXYNOS_ACPM_S2D) += acpm_s2d.o

obj-$(CONFIG_EXYNOS_ESCAV1) += esca.o
