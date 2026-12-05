# SPDX-License-Identifier: GPL-2.0-or-later

ccflags-y += -I$(srctree)/drivers/soc/samsung/exynos/debug

obj-$(CONFIG_CUSTOS) += custos.o
custos-y += \
	main.o \
	mailbox.o \
	logsink.o \
	data_path.o \
	control_path.o \
	secure_storage.o

obj-$(CONFIG_CUSTOS_EXYNOS_KUNIT_TEST) += custos_exynos_test.o
custos_exynos_test-y += test/custos_exynos_test.o
