# 本分支改动说明（CarLink fork）

## 概述

本仓库由上游 [F-e-n-y-x/CarLink](https://github.com/F-e-n-y-x/CarLink) fork 而来，在原 CarPlay + Android Auto 合一应用的基础上，整合三套投屏引擎，并移除 Android Auto。

- 界面汉化：应用 UI 已译为简体中文。

## 引擎构成

| 投屏方式 | 引擎 | 上游来源 | 许可证 |
| --- | --- | --- | --- |
| CarPlay | DiPlay（`com.shilapi.xcertplay`） | 上游 CarLink `vendor/diplay` | AGPL-3.0 |
| ICCOA（小米 CarWith / OPPO Car+ / vivo Jovi InCar 等） | MiAuto | [PiggyBackBayonet/MiAuto](https://github.com/PiggyBackBayonet/MiAuto)（基于 DiAuto Pro） | AGPL-3.0 |
| HiCar | OpenHC | [GGBondLab/OpenHC](https://github.com/GGBondLab/OpenHC) | GPL-3.0 |
| Android Auto | DiAuto | **本版本已移除** | — |

## 实测状态

- **CarPlay**：iPhone 13，已连通可用。
- **HiCar**：荣耀 30 Pro+，连接可用。
- **ICCOA**：暂无对应测试设备，**尚未实测**。

## 版本信息

- 包名：`com.carlink.app.hudtest`
- versionName：`1.0.36-hud-test`，versionCode：`10036`
- 最低 Android：API 25（Android 7.1+）
- 发布标签：`v1.0.36`

## 源码与构建说明

- 仓库内保留上游 CarLink 的可编译 Gradle 工程结构；三份引擎的源码未直接纳入本仓库，分别见上方上游链接。
- 本定制的三引擎合并、移除 AA，是在解包重打包（包体 / smali / 资源 / 原生库）层面完成；对应成品安装包随本版本 Release 提供。
- 各引擎保留其原始许可证与署名，详见对应上游仓库及本仓库 `LICENSE`。

## 许可证

本衍生作品遵循上游 AGPL-3.0；引用的 MiAuto 为 AGPL-3.0、OpenHC 为 GPL-3.0。分发本程序时请保留上述许可证与版权声明。

## 免责说明

本软件为实验性质，使用风险自负；行车过程中请勿操作车机。
