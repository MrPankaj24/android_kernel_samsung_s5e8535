# SPDX-License-Identifier: GPL-2.0-or-later

ccflags-y += -I$(srctree)/drivers/soc/samsung/exynos/debug
ccflags-y += -I$(srctree)/sound/soc/samsung/exynos/abox

obj-$(CONFIG_HTS) += hts.o
hts-y += \
	hts_core.o \
	hts_backup.o \
	hts_devfs.o \
	hts_ops.o \
	hts_etc.o \
	hts_pmu.o \
	hts_logic.o \
	hts_var.o \
	hts_common.o \
	hts_sysfs.o \
	hts_vh.o \
	hts_entry.o
hts-$(CONFIG_HTS_EXT) += hts_ext_dev.o

obj-$(CONFIG_HTS_EXYNOS_KUNIT_TEST) += hts_exynos_test.o
hts_exynos_test-y += test/hts_kunit_test.o
