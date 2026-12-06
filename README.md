# Thunderobot-G7000S-9300h

## 蓝牙实验分支

- 本分支：`experimental/wireless-bluetooth-tahoe-26.7.3`，目标系统写作 macOS Tahoe 26.7.3；未在实机验证。
- 使用 IntelBluetoothFirmware 2.5.1 与 BlueToolFixup 2.7.2；旧 IntelBluetoothInjector 不再加载。
- 本机无线网卡为 Intel AC 9462，公开资料中缺少其在 Tahoe 26.7.3 下的完整验证记录；本分支不提供 Wi-Fi 驱动升级。
- 实验配置 SHA-256：`590b381c86195f6f9eaaff0547a102fe047ea85f3b5389d4dc7df6457c63b469`。
- OpenCore 1.0.8 `ocvalidate` 结果为 `No issues found.`；蓝牙配对、睡眠唤醒和 Continuity 均未验证。

## OpenCore 1.0.8 升级记录

- 本次分支：`update/opencore-1.0.8-tahoe-26.7.3`，目标系统为 macOS Tahoe 26.7.3；尚未在本机验证。
- 引导升级至 OpenCore 1.0.8 RELEASE；补齐配置字段与 `HideVerbose`，修正 HfsPlus 文件名，转换 PlayChime 类型。
- 更新 Lilu 1.7.2、VirtualSMC/SMCProcessor/SMCSuperIO/SMCBatteryManager/SMCLightSensor 1.3.8、WhateverGreen 1.7.1、AppleALC 1.9.8、NVMeFix 1.1.3。
- 从本机 CLOVER 目录恢复配置已引用但 OC 目录缺失的 5 个机型专用 SSDT，未修改其内容。
- IntelBluetoothFirmware 与 IntelBluetoothInjector 已从核心 EFI 移出，转入 `experimental/wireless-bluetooth-tahoe-26.7.3` 单独评估。
- 原 EFI 备份：`Backup/EFI-master-a2ac1dff864e.zip`，SHA-256 `4819fe31eb81906da9913682cdb92ae5d8893c522bc07ec66bf7f7ace380a665`。
- 核心配置 SHA-256：`513d2a0da6c6d9b6f98cbcd303b16bdd5888ff0c69a01b81d874009bce876095`。
- OpenCore 1.0.8 `ocvalidate` 结果为 `No issues found.`；启用路径和 Kext 文件检查通过。
- AC 9462、蓝牙、触控板、电池、睡眠和 Continuity 在 Tahoe 下均未验证。

- 注意：鲁大师会把无线网卡AC9462错误的识别成AC9560

- **[EFI 更新日志](https://github.com/athlonreg/Thunderobot-G7000S-9300H/blob/master/Changelog.md)**

```
Laptop model                Thunderobot G7000S  (Thunderobot 911MT)
CPU                         Intel Core i5 9300H
Operate System              macOS Catalina + Windows 10 
Main board                  THUNDEROBOT NLAH ( HM370 Chipset )
Discret egraphics           Nvidia GeForce GTX 1650 4 GB
Integrated graphics         Intel Graphics UHD 630
Audio                       Realtek High Definition Audio (ALC269) 
Ethernet                    Realtek RTL8168H/8111H PCI Express Gigabit 
Wireless network adapter    Wireless-AC 9462 
```

# Credits（排名不分先后）

- **[Acidanthera Team](https://github.com/acidanthera)** 开发维护的 **各种驱动** 及 **[OpenCore](https://github.com/acidanthera/OpenCorePkg)** 引导
- **@宪武** 制作的适用于 OpenCore 的 ACPI 部件补丁 ( **[OC-little](https://github.com/acidanthera/OpenCorePkg)** )
- **[黑果小兵](https://github.com/daliansky)** 提供的 **[各种教程与MacOS镜像](https://blog.daliansky.net)** 支持
- **[zxystd](https://github.com/zxystd)** 开发维护适用于 **英特尔无线网卡** 的 **[蓝牙驱动](https://github.com/zxystd/IntelBluetoothFirmware)** 和 **[WIFI驱动](https://github.com/zxystd/itlwm)**
- **[athlonreg](https://github.com/athlonreg)** 根据本机原始ACPI，定制完善适用于 OpenCore 的 ACPI 部件补丁 ( **[ACPI patched](https://github.com/athlonreg/Thunderobot-G7000S-9300H/tree/master/CLOVER/CLOVER/ACPI/patched)** )
- **[远景雷神黑苹果交流群](https://jq.qq.com/?_wv=1027&k=zco1Qd9e)** 群友 **@远程安装Mac** 修补完善本机HDMI外接输出
- **[Phoenix-Liang](https://github.com/Phoenix-Liang)** 完善 ACPI 部件补丁，**[定制本机声卡](https://github.com/acidanthera/AppleALC/releases/1.4.9)** ( AppleALC 1.4.9官方发布版及之后，layout-id为77 )，对EFI进行更新维护


# Feedback

- 雷神机器的朋友可以进我的群，共同交流学习：**[点击加入群聊【远景雷神黑苹果交流群】](https://jq.qq.com/?_wv=1027&k=zco1Qd9e)**

