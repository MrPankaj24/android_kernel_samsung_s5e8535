obj-$(CONFIG_CAMERA_EEPROM_SELECT) += is-sensor-eeprom.o
obj-$(CONFIG_CAMERA_EEPROM_GM1_OBJ) += is-sensor-eeprom-gm1.o
obj-$(CONFIG_CAMERA_EEPROM_5E9_OBJ) += is-sensor-eeprom-5e9.o
obj-$(CONFIG_CAMERA_EEPROM_HM6_OBJ) += is-sensor-eeprom-hm6.o

ccflags-y := -I$(srctree)/drivers/camera/camera
ccflags-y += -I$(srctree)/drivers/camera/camera/include
ccflags-y += -I$(srctree)/drivers/camera/camera/vendor
ccflags-y += -I$(srctree)/drivers/camera/camera/hardware/api
ccflags-y += -I$(srctree)/drivers/camera/camera/sensor
ccflags-y += -I$(srctree)/drivers/camera/camera/sensor/module_framework
