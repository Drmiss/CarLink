# 本分支改动说明（CarLink fork）

## 概述

本仓库由上游 [F-e-n-y-x/CarLink](https://github.com/F-e-n-y-x/CarLink) fork 而来，在原 CarPlay + Android Auto 合一应用的基础上，整合三套投屏引擎，并移除 Android Auto。

- 界面汉化：应用 UI 已译为简体中文。

## 实测状态

- **实测车机**：鼎微 **TS18** 安卓车机。
- **CarPlay**：iPhone 13，TS18 实车机已连通、**正常使用**。
- **HiCar**：荣耀 30 Pro+，TS18 实车机连接可用、**正常使用**。
- **ICCOA**：暂无对应测试设备，**尚未实测**。

## 合并的上游作者与引擎包

本包由下列开源项目合并而成，各引擎保留其原始作者署名、许可证与版权声明。

| 投屏方式 | 本包引擎 | 上游作者 / 仓库 | 派生脉络 | 许可证 |
| --- | --- | --- | --- | --- |
| CarPlay | **DiPlay**（`com.shilapi.xcertplay`） | [shihabal3amri/DiPlay](https://github.com/shihabal3amri/DiPlay)，基于 [shilapi/xcertplay](https://github.com/shilapi/xcertplay) | 经上游 CarLink `vendor/diplay` 引入 | GPL-3.0 |
| ICCOA（小米 CarWith / OPPO Car+ / vivo Jovi InCar 等） | **MiAuto** | [PiggyBackBayonet/MiAuto](https://github.com/PiggyBackBayonet/MiAuto) | 基座 [zutaozhong-hash/DiAuto-Pro](https://github.com/zutaozhong-hash/DiAuto-Pro) → [shihabal3amri/DiAuto](https://github.com/shihabal3amri/DiAuto) → [andreknieriem/open-headunit](https://github.com/andreknieriem/open-headunit) → [Michael Reid](https://github.com/mikereidis/headunit)；另借鉴 [guo-zhc/MiAuto](https://gitee.com/guo-zhc/MiAuto) 的两项修复 | AGPL-3.0 |
| HiCar | **OpenHC** | [GGBondLab/OpenHC](https://github.com/GGBondLab/OpenHC) | 独立开源 HiCar 安卓车机端 | GPL-3.0 |
| Android Auto | **DiAuto** | [shihabal3amri/DiAuto](https://github.com/shihabal3amri/DiAuto) | fork of Open Headunit（andreknieriem），基于 Headunit Revived 与 Michael Reid 的 headunit | **本版本已移除** |
| 整合基座 | **CarLink** | [F-e-n-y-x/CarLink](https://github.com/F-e-n-y-x/CarLink) | 本 fork 即基于该仓库 | AGPL-3.0 |

> 说明：MiAuto 内的 ICCOA 协议 SDK（`icar-sdk.dex`）为第三方专有二进制 blob，未在本仓库内再分发；详见 MiAuto 上游 `app/libs/README.md`。

## 版本信息

- 包名：`com.carlink.app.hudtest`
- versionName：`1.0.76-hud-test`，versionCode：`10076`
- 最低 Android：API 25（Android 7.1+）
- 发布标签：`v1.0.76`

## 本次版本修复清单（1.0.36 → 1.0.76）

下列为相对上一已发布版 v1.0.36 起的逐版本改动记录（版本号 1.0.37 编号跳过）。其中 1.0.5x–1.0.6x 多为 HiCar 免码配对的握手算法与报文诊断迭代，最终累积到当前 OpenHC 0.3.22 流程。

### 一、连接、拨号与广播（HiCar）

| 版本 | 修复 / 调整内容 |
| --- | --- |
| 1.0.38 | 手机要求输入连接码时，不再掐断当前会话 |
| 1.0.39 | 恢复首次拨号流程 |
| 1.0.40 | 广播改用公共地址，并增加广播自检 |
| 1.0.41 | 未配对时改为「需认证连接」 |
| 1.0.42 | 清理旧配对后重新发起配对 |
| 1.0.43 | 先拆除旧配对，再重新发起配对 |
| 1.0.44 | 免码应答补齐 `peerAuthId` |
| 1.0.45 | 身份串归一化，停用旧变体 |
| 1.0.46 | 应答改回整数 `peerUserType` |
| 1.0.47 | 存盘 key 保持旧写法；发送侧使用 24 字节 |
| 1.0.48 | 身份串改为 128 位十六进制；全帧抓包 |
| 1.0.49 | 对齐 2.0.31 会话密钥；回显协商字段 |
| 1.0.50 | 应答 salt 与密钥派生对齐；四组参数自检 |
| 1.0.51 | 握手下发连接码改走 1-2-3 路径 |
| 1.0.52 | 免码改走 TCIS-PAKE256；配对落盘 token |
| 1.0.53 | 不再自动删除蓝牙配对记录 |
| 1.0.54 | 免码改 EC-SPEKE（Curve25519） |
| 1.0.55 | 信任库跨实例刷新（免码场景才能拿到 token） |
| 1.0.56 | 免码取 PSK 诊断 |
| 1.0.57 | TCIS 阶段诊断 |
| 1.0.58 | 免码改真 STS（补齐 nonce） |
| 1.0.59 | 记录 0x0012 报文原文 |
| 1.0.60 | 免码全参数落日志 |
| 1.0.61 | 免码改 EC-SPEKE + kcf 反查 |
| 1.0.62 | 免码 EC-SPEKE 正公式（kcf=SHA256） |
| 1.0.63 | 免码 kcf 双 epk 穷举 matcher |
| 1.0.64 | 免码 PSK 候选自动扫描 |
| 1.0.65 | 免码换 OpenHC 0.3.22 纯 STS |
| 1.0.66 | 免码加报文诊断；旧配对收手处理 |
| 1.0.67 | OpenHC 0.3.22 全量移植 |
| 1.0.68 | 免码报文全文落日志；不再一被拒就废弃记录 |
| 1.0.69 | 免码失败保留输码页；码页不再卡死 |
| 1.0.70 | 重装后补回广播权限 |
| 1.0.71 | 没有广播时，车机直拨手机 |
| 1.0.72 | 兜底可拨号 + 广播自检 |
| 1.0.73 | 广播强发；兜底拨号补齐地址 |

### 二、画面尺寸（HiCar 投屏）

| 版本 | 修复 / 调整内容 |
| --- | --- |
| 1.0.74 | HiCar 画面尺寸真正生效 |
| 1.0.75 | HiCar 投屏过程中可直接调整画面大小 |
| 1.0.76 | 画面尺寸改为断开重连后生效（当前最新版） |

## 源码与构建说明

- 仓库内保留上游 CarLink 的可编译 Gradle 工程结构；三份引擎的源码未直接纳入本仓库，分别见上方上游链接。
- 本定制的三引擎合并、移除 AA，是在解包重打包（包体 / smali / 资源 / 原生库）层面完成；对应成品安装包随本版本 Release 提供。
- 各引擎保留其原始许可证与署名，详见对应上游仓库及本仓库 `LICENSE`。

## 许可证

本衍生作品遵循上游 AGPL-3.0；DiPlay / OpenHC 为 GPL-3.0，MiAuto / DiAuto 为 AGPL-3.0。分发本程序时请保留上述许可证与版权声明。

## 免责说明

本软件为实验性质，使用风险自负；行车过程中请勿操作车机。
