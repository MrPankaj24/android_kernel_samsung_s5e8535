# SPDX-License-Identifier: GPL-2.0-or-later

ccflags-y += -I$(src)
ccflags-y += -I$(srctree)/drivers/soc/samsung/exynos/debug

obj-$(CONFIG_EXYNOS_GNSS_IF) += gnssif.o
gnssif-y += \
	gnss_main.o \
	gnss_io_device.o \
	gnss_keplerctl_device.o \
	gnss_link_device_shmem.o \
	gnss_link_device_memory.o \
	pmu-gnss.o \
	gnss_utils.o

obj-$(CONFIG_EXYNOS_GNSS_IF) += gnss_mbox.o

obj-$(CONFIG_EXYNOS_GNSS_IF_KUNIT_TEST) += gnssif_exynos_test.o
gnssif_exynos_test-y += test/gnssif_exynos_test.o
