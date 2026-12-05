# SPDX-License-Identifier: GPL-2.0-or-later

ccflags-y += -I$(src)
ccflags-y += -I$(srctree)/drivers/soc/samsung/exynos/debug

obj-$(CONFIG_EXYNOS_HDCP2) += hdcp2.o
hdcp2-y += \
	exynos-hdcp2-crypto.o \
	exynos-hdcp2-dplink-auth.o \
	exynos-hdcp2-dplink-if.o \
	exynos-hdcp2-dplink-inter.o \
	exynos-hdcp2-dplink-protocol-msg.o \
	exynos-hdcp2-dplink.o \
	exynos-hdcp2-protocol-msg.o \
	exynos-hdcp2-session.o \
	exynos-hdcp2-teeif.o \
	exynos-hdcp2.o

obj-$(CONFIG_HDCP2_EXYNOS_KUNIT_TEST) += hdcp2_exynos_test.o
hdcp2_exynos_test-y += test/hdcp2_exynos_test.o
