# SPDX-License-Identifier: GPL-2.0-or-later

ccflags-y += -I$(src)
ccflags-y += -I$(srctree)/drivers/pinctrl/samsung
ccflags-y += -I$(srctree)/sound/soc/samsung/exynos/abox
ccflags-y += -I$(srctree)/sound/soc/samsung/exynos/vts

obj-$(CONFIG_DEBUG_SNAPSHOT) += dss.o
dss-y += \
	debug-snapshot.o \
	debug-snapshot-log.o \
	debug-snapshot-utils.o \
	debug-snapshot-dpm.o \
	debug-snapshot-pmsg.o \
	debug-snapshot-builtin-wdt.o \
	printk_ringbuffer.o \
	cache.o
obj-$(CONFIG_EXYNOS_ECC_HANDLER) += exynos-ecc-handler.o
obj-$(CONFIG_EXYNOS_LINKECC_HANDLER) += exynos-linkecc-handler.o
obj-$(CONFIG_EXYNOS_DDRPHYLOCKDELTA_HANDLER) += exynos-ddrphylockdelta-handler.o
obj-$(CONFIG_DEBUG_SNAPSHOT_DEBUG_KINFO) += dss-debug-kinfo.o
dss-debug-kinfo-y += debug-snapshot-debug-kinfo.o
obj-$(CONFIG_EXYNOS_HARDLOCKUP_WATCHDOG) += hardlockup-watchdog.o
obj-$(CONFIG_EXYNOS_GETCPUSTATE) += exynos-getcpustate.o
obj-$(CONFIG_EXYNOS_CORESIGHT) += exynos-coresight.o
obj-$(CONFIG_EXYNOS_CORESIGHT_ETM) += exynos-coresight-etm.o
obj-$(CONFIG_EXYNOS_DEBUG_TEST) += exynos-debug-test.o
obj-$(CONFIG_EXYNOS_ITMON) += exynos-itmon.o
exynos-itmon-y += exynos-itmon-if.o
ifndef CONFIG_SOC_S5E9965
obj-$(CONFIG_EXYNOS_ITMON) += exynos-itmon-s.o
endif
ifdef CONFIG_SOC_S5E9965
obj-$(CONFIG_EXYNOS_ITMON) += exynos-itmon-t.o
endif
obj-$(CONFIG_EXYNOS_ADV_TRACER) += exynos-adv-tracer.o
obj-$(CONFIG_EXYNOS_ADV_TRACER_S2D) += exynos-adv-tracer-s2d.o
obj-$(CONFIG_EXYNOS_EHLD) += ehld.o
ehld-y += \
	exynos-ehld.o \
	exynos-ehld-ipc.o
obj-$(CONFIG_EXYNOS_SSLD) += ssld.o
ssld-y += exynos-ssld.o
obj-$(CONFIG_EXYNOS_PED) += exynos-ped.o
obj-$(CONFIG_EXYNOS_MEMORY_LOGGER) += memlogger.o
obj-$(CONFIG_ITMON_EXYNOS_KUNIT_TEST) += itmon_exynos_test.o
itmon_exynos_test-y += test/exynos_itmon_test.o
obj-$(CONFIG_DEBUG_SNAPSHOT_EXYNOS_KUNIT_TEST) += dss_exynos_test.o
dss_exynos_test-y += test/exynos_debug_snapshot_test.o
obj-$(CONFIG_MEMLOGGER_EXYNOS_KUNIT_TEST) += memlogger_exynos_test.o
memlogger_exynos_test-y += test/exynos_memlogger_test.o
obj-$(CONFIG_EXYNOS_OEM_MEMLOG) += oem_memlog.o
oem_memlog-y += oem_memlogger.o
