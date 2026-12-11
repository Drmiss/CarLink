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
- 当前内部构建：`1.0.92-hud-test`，versionCode `10092`
- 最低 Android：API 25（Android 7.1+）
- 已发布安装包与标签见 [Releases](https://github.com/Drmiss/CarLink/releases)（最新已发布 v1.0.76）；本文件记录的内部构建序号见下方清单。

## 修复清单（1.0.38 → 1.0.92）

下列为逐版本改动记录（版本号 1.0.37 编号跳过）。其中 1.0.5x–1.0.6x 多为 HiCar 免码配对的握手算法与报文诊断迭代，最终累积到当前 OpenHC 0.3.22 流程。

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
| 1.0.76 | 画面尺寸改为断开重连后生效 |

### 三、超时与重试节律（1.0.77–1.0.78）

| 版本 | 修复 / 调整内容 |
| --- | --- |
| 1.0.77 | 握手后丢弃缺少 `data` 的残留帧；重试间隔 300 ms→4 s；信任重发 4 s→10 s、唤醒次数 30→12、无广播重启 0.6 s→2 s；回连应答超时一度放宽到 30 s（1.0.78 已收回） |
| 1.0.78 | 回连超时收回原版 20 s；免码被拒文案按错误码分叉（仅错误码 17 标记待重配）；保留丢残留帧与放慢后的重试节律 |

### 四、设备名与兜底拨号（1.0.79–1.0.83）

| 版本 | 修复 / 调整内容 |
| --- | --- |
| 1.0.79 | 手机端「我的设备」名由 `car` 改为 `HUAWEI HiCar`（`host.brand`） |
| 1.0.80 | brand 回滚 `car` 做最小变量对照，确认「无弹窗」另有主因 |
| 1.0.81 | 兜底拨号计时不再随重试次数重置（改整轮计时）；广播回来或离开三段时清零 |
| 1.0.82 | brand 改回 `HUAWEI HiCar`；兜底等待 6000→3000 ms；拨号后重发间隔 2000→800 ms |
| 1.0.83 | 仅保留首次拨号等待 6 s→3 s；撤销 800 ms 重发间隔（回到 2 s）；brand 保持 `HUAWEI HiCar` |

### 五、三引擎隔离（1.0.84–1.0.86）

| 版本 | 修复 / 调整内容 |
| --- | --- |
| 1.0.84 | 换引擎先等旧引擎停完，主动拆除遗留 Wi-Fi Direct P2P 组，600 ms 后新引擎开局；新增 `clearStaleWifiDirectGroup` |
| 1.0.85 | 换引擎判定覆盖「旧引擎已停完但组还在」（120 s 内 `lastEngineEnded`）；新增 `stopOtherEngines()` 引擎互斥自检 |
| 1.0.86 | 收回 `:aa` 进程，三引擎与适配层同进程；删除源码中不存在的 `AaCommandReceiver` / `AndroidAutoSettingsProvider` 与 MiAuto HUD 演示组件；前台通知 ID 分家（CarPlay=3、HiCar=7/8、MiAuto=9）；互斥自检不重复停止同一引擎 |

### 六、自动连接单一入口（1.0.87–1.0.88）

| 版本 | 修复 / 调整内容 |
| --- | --- |
| 1.0.87 | HiCar 引擎自带蓝牙接收器归 CarLink 宿主独占；启动时显式落盘关闭持久化组件；ICCOA 四个自启开关在会话启动前强制关闭；HiCar 页「蓝牙连上自动连接」改为读写宿主同一开关，删除已废的「自动回连」开关 |
| 1.0.88 | 修正：HiCar 页开关改走统一设置动作，两页立刻同步；宿主独占时只挡「连上就拨」，断开仍走记账（重置触发、解禁手动停止）。**1.0.87 作废，以 1.0.88 为准** |

### 七、取证与诊断（1.0.89–1.0.90）

| 版本 | 修复 / 调整内容 |
| --- | --- |
| 1.0.89 | 新增 HiCar 声音链路观察口：播放器建立、每 500 包统计、饥饿/失败/静音等事件进连接日志；每轮开头记声音配置快照；首帧后 6 s 检查音频包数（0 记「手机没送声音」）。仅取证，未改声音行为 |
| 1.0.90 | 新增信任库摘要：每轮开始记配对记录台数（可信 / 待重配）。行为未改 |

### 八、上次连接记忆（1.0.91–1.0.92）

| 版本 | 修复 / 调整内容 |
| --- | --- |
| 1.0.91 | 新增断开记忆：落盘上次引擎 / 手机 / 时间；启动读取记忆；安卓引擎选择兜底；空闲底栏按记忆走 |
| 1.0.92 | 记忆优先：记录点移到「真连上」；开机回到 Home、手机蓝牙连上时都优先开上次那台，不被先连上的其他手机抢跑；判断上次那台是否仍在附近 |

### 包指纹（1.0.77 – 1.0.92）

| 版本 | versionName / versionCode | 大小（B） | SHA-256 |
| --- | --- | --- | --- |
| 1.0.77 | 1.0.77-hud-test / 10077 | 46,083,582 | `8BDA5315E5C31325B3DAF8A023B45DDD73B6B686335B6EA7B51E37BAED0341E7` |
| 1.0.78 | 1.0.78-hud-test / 10078 | 46,083,582 | `6C63A9983B3588E68E781B31AFABCA928EDBB04AE271FC3AF77601F1D377A7EA` |
| 1.0.79 | 1.0.79-hud-test / 10079 | 46,083,582 | `9339FF70359284156BF7A89FDD1B4C40CFB93DFD788A0C602883408018FCC0E0` |
| 1.0.80 | 1.0.80-hud-test / 10080 | 46,083,582 | `ABF9D5F9BB23B21659749442D3F1F52358359FCCF87E69DBC2EC657DCD5D2AF5` |
| 1.0.81 | 1.0.81-hud-test / 10081 | 46,083,582 | `767A382F36D9450A7EEF2E3E86992DA88F7B8C149B36E7863623893E04AA78DF` |
| 1.0.82 | 1.0.82-hud-test / 10082 | 46,083,582 | `C6F5228CC872EB46EA871F224F31C8EE1BA690A5057D450385AB472716445EB1` |
| 1.0.83 | 1.0.83-hud-test / 10083 | 46,083,582 | `B21D2B1067C092B2BE6CD8E747A045E948C32DEDB0EA56AD3428DA7BE2ABAACF` |
| 1.0.84 | 1.0.84-hud-test / 10084 | 46,087,678 | `62ED7747CA0C5C09451909177EEFAF6B29B2A60F91A1F2D84080C24174B9E73E` |
| 1.0.85 | 1.0.85-hud-test / 10085 | 46,087,678 | `9583AA524A9B2DE50A1A0E78B5F92E088C996B4679763BEA3121C126102D6F0F` |
| 1.0.86 | 1.0.86-hud-test / 10086 | 46,087,678 | `67544385FC3EB7D142732848FC0D4633B4FD3DE600DB084C1B7F88C0B5729F7A` |
| 1.0.87 | 1.0.87-hud-test / 10087 | 46,087,678 | `CBDE82126A09393D062262C2CC56727A101B47840BB1AA3C6D0A352DF92AD036` |
| 1.0.88 | 1.0.88-hud-test / 10088 | 46,087,678 | `39FB91D54FB889EFF0788E501190FDC7A338F6F60E0CC40A522FCE699A6EAE70` |
| 1.0.89 | 1.0.89-hud-test / 10089 | 46,087,678 | `7FDFE99E59AA74F8C4886CE9BCFAA5807E6B73CE530A2A8BDEA7EBF8D21A4146` |
| 1.0.90 | 1.0.90-hud-test / 10090 | 46,091,774 | `CBA65E39B97709AE67C8080176F772FA49B8EE03D5A35B94CAD50DB3EBFFC1A7` |
| 1.0.91 | 1.0.91-hud-test / 10091 | 46,091,774 | `18F42C5EE1DDB1F42551CFA3120BB3B05ADEC494B9EE5E7472FE16B11DF91954` |
| 1.0.92 | 1.0.92-hud-test / 10092 | 46,091,774 | `2EE9A02F7AFADF90F443CCDAE79599C3016A8C87FD0BDC475899120927F04192` |

签名：V3，证书 SHA-256 `b372e13b787e4a64b0dddb94ad05330cd543bda8ce62b8704ce24d81521a7cc6`。

## 已知边界与待实测

- **ICCOA**（CarWith / Car+ / Jovi InCar）：暂无测试设备，全链路尚未实测。
- **VPN 并发、音频焦点残留**：三个 VPN 服务同一时刻只允许一条生效，新旧引擎来回切换时是否残留，需真机抓日志确认。
- **1.0.92 记忆回落**：上次连接的手机不在车上时，会先按记忆起它的引擎、约 20 s 失败，需在 Home 手动点另一台；后续可加「等待超时自动回落」。
- 本阶段结论为编译 + 静态逐条核对；本机 Robolectric 单元测试环境跑不起来，未计入测试全绿。

### 审计待办（1.0.88 全盘审计列出，1.0.92 清单/代码尚未处理）

- ICCOA 停止流程只靠 1.5 s 定时器硬放行，未确认引擎回到 IDLE。
- CarPlay 切走最坏等待约 20 s 黑屏。
- 宿主/核心层暂无 UncaughtException 全局兜底。
- 清单残留（1.0.92 已复核）：debug 组件 `EvDebugReceiver` 导出；`StandaloneHudDemoActivity` / `HudStatusReceiver` 演示组件仍在；`SystemEventReceiver` 导出且未校验配对状态。
- 四个 `com.share.connect.*` 服务（`ShareLinkService`、`ble.BluetoothLeService`、`wifiap.WifiApService`、`wifip2p.WifiP2pService`）缺 `foregroundServiceType`。

## 源码与构建说明

- 仓库内保留上游 CarLink 的可编译 Gradle 工程结构；三份引擎的源码未直接纳入本仓库，分别见上方上游链接。
- 本定制的三引擎合并、移除 AA，是在解包重打包（包体 / smali / 资源 / 原生库）层面完成；对应成品安装包随本版本 Release 提供。
- 各引擎保留其原始许可证与署名，详见对应上游仓库及本仓库 `LICENSE`。

## 许可证

本衍生作品遵循上游 AGPL-3.0；DiPlay / OpenHC 为 GPL-3.0，MiAuto / DiAuto 为 AGPL-3.0。分发本程序时请保留上述许可证与版权声明。

## 免责说明

本软件为实验性质，使用风险自负；行车过程中请勿操作车机。
