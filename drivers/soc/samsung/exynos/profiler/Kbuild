# SPDX-License-Identifier: GPL-2.0-or-later

ccflags-y += -I$(srctree)/drivers/soc/samsung/exynos/debug
ccflags-y += -I$(srctree)/sound/soc/samsung/exynos/abox

obj-$(CONFIG_EXYNOS_PROFILER_MAIN) += exynos-main-profiler.o

obj-$(CONFIG_EXYNOS_PROFILER_CPU) += exynos-cpu-profiler.o

obj-$(CONFIG_EXYNOS_PROFILER_MIF) += exynos-mif-profiler.o

obj-$(CONFIG_EXYNOS_PROFILER_GPU) += exynos-gpu-profiler.o

obj-$(CONFIG_EXYNOS_PROFILER_MAIN) += exynos-profiler-fn.o

obj-$(CONFIG_EXYNOS_PROFILER_MAIN) += sgpu-profiler.o
sgpu-profiler-y += submodule/sgpu-profiler.o

obj-$(CONFIG_EXYNOS_PROFILER_MAIN) += sgpu-profiler-governor.o
sgpu-profiler-governor-y += submodule/sgpu-profiler-governor.o

obj-$(CONFIG_EXYNOS_PROFILER_DSU) += exynos-dsu-profiler.o

obj-$(CONFIG_EXYNOS_PROFILER_SYSTEM) += exynos-system-profiler.o
