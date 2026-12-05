# SPDX-License-Identifier: GPL-2.0-or-later

ccflags-y += -I$(srctree)/drivers/soc/samsung/exynos/debug

obj-$(CONFIG_EXYNOS_WOW) += exynos-wow.o
ifneq ($(filter y m,$(CONFIG_SOC_S5E8535) $(CONFIG_SOC_S5E8365)),)
exynos-wow-y += exynos-wow-v1.o
else
exynos-wow-y += exynos-wow-v2.o
endif
