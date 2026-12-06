#
# Copyright (c) 2025 Samsung Electronics Co., Ltd.
#		http://www.samsung.com
#
# Licensed under GPLv2
#

$(info test Makefile $(srctree)/drivers/camera/camera)

ccflags-y += -I$(srctree)/drivers/camera/camera/post/vps
ccflags-y += -I$(srctree)/drivers/camera/camera/post/vps/include
ccflags-y += -I$(srctree)/drivers/camera/camera/post/vps/hardware/sfr
ccflags-y += -I$(srctree)/drivers/camera/camera/post/vps/hardware/api
ccflags-y += -I$(srctree)/drivers/camera/camera/post/vps/mailbox
ccflags-y += -I$(srctree)/drivers/camera/camera/post/vps/lib
ccflags-y += -I$(srctree)/drivers/camera/camera/post/vps/stm

ccflags-y += -DVPS_BUILD_TIME="\"$(shell date)\""

vps-objs := pablo-vps-core.o \
	pablo-vps-interface.o \
	pablo-vps-graph.o \
	pablo-vps-job.o \
	mailbox/pablo-mailbox-ipc.o \
	mailbox/pablo-mailbox-msgid.o \
	lib/pablo-vps-debug.o \
	lib/pablo-vps-mem.o \
	lib/pablo-vps-dvfs.o \
	lib/pablo-vps-profile.o

vps-$(CONFIG_CAMERA_PP_VPS_V1_0_0_OBJ) += hardware/api/pablo-hw-api-vps-v1_0_0.o
vps-$(CONFIG_CAMERA_PP_VPS_V2_0_0_OBJ) += hardware/api/pablo-hw-api-vps-v2_0_0.o

vps-$(CONFIG_VPS_MAILBOX_V1) += hardware/api/pablo-hw-api-vps-mailbox-v1.o
vps-$(CONFIG_VPS_MAILBOX_V2) += hardware/api/pablo-hw-api-vps-mailbox-v2.o

vps-$(CONFIG_CAMERA_PP_VPS_STM) += stm/pablo-vps-stm.o

obj-$(CONFIG_VIDEO_EXYNOS_CAMERA_POSTPROCESS_VPS)	+= vps.o
