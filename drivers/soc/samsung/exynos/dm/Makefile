# SPDX-License-Identifier: GPL-2.0-or-later

ccflags-y += -I$(srctree)/drivers/soc/samsung/exynos/debug
ccflags-y += -I$(srctree)/drivers/pinctrl/samsung

obj-$(CONFIG_EXYNOS_ESCA_DVFS_MANAGER) += exynos-esca-dm.o
obj-$(CONFIG_EXYNOS_DVFS_MANAGER) += exynos-esca-dm.o
ifneq ($(filter y m,$(CONFIG_SOC_S5E8535) $(CONFIG_SOC_S5E8365)),)
exynos-esca-dm-y += exynos-dm.o
else
exynos-esca-dm-y += exynos-esca_dm.o
endif
