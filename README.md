> **本 fork 定制版**：CarPlay（DiPlay）+ ICCOA（MiAuto）+ HiCar（OpenHC）三引擎合一，已移除 Android Auto；界面已汉化（简体中文）。改动说明与实测状态见 [MODIFICATIONS.md](MODIFICATIONS.md)。

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/carlink-mark-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/carlink-mark-light.svg">
  <img alt="CarLink logo" src="docs/assets/carlink-mark-light.svg" width="120">
</picture>

# CarLink

**CarPlay + ICCOA + HiCar 三引擎合一车机应用（DiPlay / MiAuto / OpenHC），Android Auto 已移除；界面已汉化（简体中文）。**

[![Latest release](https://img.shields.io/github/v/release/Drmiss/CarLink?label=release)](https://github.com/Drmiss/CarLink/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Drmiss/CarLink/total)](https://github.com/Drmiss/CarLink/releases)
[![License: AGPL-3.0](https://img.shields.io/badge/license-AGPL--3.0-blue)](LICENSE)
[![Android 7.1+](https://img.shields.io/badge/Android-7.1%2B%20(API%2025)-3DDC84?logo=android&logoColor=white)](#安装)

[**下载 APK**](https://github.com/Drmiss/CarLink/releases/latest) ·
[安装](#安装) · [实测状态](#实测状态) · [上游署名](#合并的上游作者与引擎包)

</div>

## 简介

本 fork 在 [F-e-n-y-x/CarLink](https://github.com/F-e-n-y-x/CarLink) 基础上整合三套投屏引擎，并移除 Android Auto：

- **CarPlay** — DiPlay 引擎；
- **ICCOA**（小米 CarWith / OPPO Car+ / vivo Jovi InCar 等）— MiAuto 引擎；
- **HiCar** — OpenHC 引擎。

应用界面已汉化为简体中文。有线插线或无线（蓝牙 + Wi-Fi）均可连接；支持切换已配对手机、方向盘按键学习，界面针对低配车机做了精简。各引擎保留其原始许可证与作者署名。

## 实测状态

- **实测车机**：鼎微 **TS18** 安卓车机。

| 投屏方式 | 引擎 | 实测结果 |
| --- | --- | --- |
| **CarPlay**（iPhone） | DiPlay | 鼎微 TS18 实车机，iPhone 13 已连通、**正常使用** |
| **HiCar**（华为/荣耀手机） | OpenHC | 鼎微 TS18 实车机，荣耀 30 Pro+ 连接可用、**正常使用** |
| **ICCOA**（小米 / OPPO / vivo 等） | MiAuto | 暂无测试设备，**尚未实测** |
| Android Auto | DiAuto | 本版本已移除 |

> 上游 README 中其他手机（Redmi Pad Pro、Galaxy S25 Ultra 等）的测试记录为上游作者结论，不代表本分支。其他车机与手机的实测反馈欢迎提交 Issue。

## 合并的上游作者与引擎包

本包由下列开源项目合并而成，各引擎保留其原始作者署名、许可证与版权声明。

| 投屏方式 | 本包引擎 | 上游作者 / 仓库 | 派生脉络 | 许可证 |
| --- | --- | --- | --- | --- |
| CarPlay | **DiPlay**（`com.shilapi.xcertplay`） | [shihabal3amri/DiPlay](https://github.com/shihabal3amri/DiPlay)，基于 [shilapi/xcertplay](https://github.com/shilapi/xcertplay) | 经上游 CarLink `vendor/diplay` 引入 | GPL-3.0 |
| ICCOA（小米 CarWith / OPPO Car+ / vivo Jovi InCar 等） | **MiAuto** | [PiggyBackBayonet/MiAuto](https://github.com/PiggyBackBayonet/MiAuto) | 基座 [zutaozhong-hash/DiAuto-Pro](https://github.com/zutaozhong-hash/DiAuto-Pro) → [shihabal3amri/DiAuto](https://github.com/shihabal3amri/DiAuto) → [andreknieriem/open-headunit](https://github.com/andreknieriem/open-headunit) → [Michael Reid](https://github.com/mikereidis/headunit)；另借鉴 [guo-zhc/MiAuto](https://gitee.com/guo-zhc/MiAuto) 的两项修复 | AGPL-3.0 |
| HiCar | **OpenHC** | [GGBondLab/OpenHC](https://github.com/GGBondLab/OpenHC) | 独立开源 HiCar 安卓车机端 | GPL-3.0 |
| Android Auto | **DiAuto** | [shihabal3amri/DiAuto](https://github.com/shihabal3amri/DiAuto) | fork of Open Headunit（andreknieriem），基于 Headunit Revived 与 Michael Reid 的 headunit | **本版本已移除** |
| 整合基座 | **CarLink** | [F-e-n-y-x/CarLink](https://github.com/F-e-n-y-x/CarLink) | 本 fork 基于该仓库 | AGPL-3.0 |

> 说明：MiAuto 内的 ICCOA 协议 SDK（`icar-sdk.dex`）为第三方专有二进制 blob，未在本仓库内再分发；详见 MiAuto 上游 `app/libs/README.md`。

## 安装

- **要求**：Android 7.1（API 25）及以上；ARM（`arm64-v8a` / `armeabi-v7a`）或 Intel（`x86`）。手机、平板、车机均可安装，安装不受机型限制。
- **使用角色**：本应用是投屏**接收端**（车机端），日常使用装在车机或平板上；手机通常作为投屏发起端（CarPlay / HiCar / ICCOA 源）。装在手机上也能安装运行，但此时它充当接收端，需要另一台设备作为投屏源，单台手机无法自投自。
- 到 [Releases](https://github.com/Drmiss/CarLink/releases) 下载全包 APK（内含 `arm64-v8a` / `armeabi-v7a` / `x86` / `x86_64`）；首次安装允许浏览器/文件管理器的「未知来源」权限。
- 配对：CarPlay 用 iPhone；HiCar 用华为/荣耀手机；ICCOA 用小米 / OPPO / vivo 等。有线直接插线；无线先在手机蓝牙与 Wi-Fi 开启状态下配对一次。
- 安装包校验：每个 Release 页提供对应 APK 的 SHA-256，可在安装前核对。

## 版本与更新

已发布安装包见 [Releases](https://github.com/Drmiss/CarLink/releases)（最新 v1.0.76）；逐版本修复清单与内部构建指纹见 [MODIFICATIONS.md](MODIFICATIONS.md)。应用内更新检查本仓库的 Releases。

## 赞助（微信支付）

如果本项目对你有帮助，欢迎自愿赞助，用于后续维护与测试硬件；赞助与软件功能无关，不构成任何服务承诺。

<div align="center">
  <img src="assets/wechat-pay-qr.png" width="240" alt="微信支付收款码">
</div>

## CarPlay 提示

> [!WARNING]
> CarLink **不是苹果认证产品**。与 DiPlay 发行版一样，APK 内捆绑的是从公开 Carlinkit 固件恢复的实验性配件身份，并非为 CarLink 新申请的 MFi 身份，捆绑的私钥可被提取。未来 iOS 更新后能否继续可用、跨车机可靠性以及是否适合广泛分发均未确定：**不保证 iOS 更新后 CarPlay 仍可用**。

## 许可证与署名

- 本衍生作品整体遵循 **GNU AGPL-3.0**（[LICENSE](LICENSE)）；通过网络分发时须提供完整对应源码，并保留上述许可证与上游版权声明。
- 各引擎保留自身许可证：DiPlay / OpenHC 为 GPL-3.0，MiAuto / DiAuto 为 AGPL-3.0。
- 完整作者与派生脉络见上方「合并的上游作者与引擎包」及 [MODIFICATIONS.md](MODIFICATIONS.md)。

## 免责与商标

本软件为实验性质，使用风险自负；行车过程中请勿操作车机。CarPlay 是 Apple Inc. 商标；Android Auto、Google 相关名称归 Google LLC；CarWith、Car+、Jovi InCar、HiCar 等为各自所有者商标。本项目与 Apple、Google、华为、小米、OPPO、vivo、ICCOA、BYD 等无隶属、授权或背书关系。

