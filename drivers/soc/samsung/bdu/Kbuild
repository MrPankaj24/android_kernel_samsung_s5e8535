# SPDX-License-Identifier: GPL-2.0-or-later

ccflags-y += -I$(srctree)/drivers/soc/samsung/exynos/debug

obj-$(CONFIG_EXYNOS_BDU) += exynosbdu.o
exynosbdu-y += exynos-bdu.o
exynosbdu-$(CONFIG_SOC_S5E8865) += exynos-bdu8865.o
