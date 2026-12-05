# SPDX-License-Identifier: GPL-2.0-or-later

ccflags-y += -I$(srctree)/drivers/soc/samsung/exynos/debug

obj-$(CONFIG_EXYNOS_ESCA) += exynos-esca.o
exynos-esca-y += \
	esca_drv.o \
	esca_dbg.o \
	esca_plg.o \
	esca_mfd_spmi.o
exynos-esca-$(CONFIG_SOC_S5E9965) += esca_ipc_v3.o
ifndef CONFIG_SOC_S5E9965
exynos-esca-y += esca_ipc.o
endif

obj-$(CONFIG_EXYNOS_ESCA_S2D) += esca_s2d.o

obj-y += plugins/
