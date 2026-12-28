ccflags-y += -I$(srctree)/drivers/power/supply/qcom
obj-y += op_p9415.o
obj-y += op_wlchg_rx.o
obj-y += op_chargepump.o
# 与 charger_ic/oplus_bq2597x.o 存在同名全局符号（bq2597x_charger_driver / probe /
# of_match_table 等），同时编入会导致 i2c_driver 被合并、7-0065 probe 失败且错误码随机。
# MT6853 使用 charger_ic/oplus_bq2597x.c（compatible: oplus,bq2597x-*，负责注册
# oplus_vooc_cp 使 SVOOC 电荷泵工作），此处不再编译 QCOM 版。
ifneq ($(CONFIG_OPLUS_CHARGER_MTK6853),y)
obj-y += bq2597x_charger.o
endif


