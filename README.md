# WifiCallingLab

## SIM Control 0.5.11 正式版

[下载正式版及源码](https://github.com/1e0sig/WifiCallingLab/releases/tag/v0.5.11) · [安装与使用说明](https://github.com/1e0sig/WifiCallingLab/releases/download/v0.5.11/README.md) · [真机验证](https://github.com/1e0sig/WifiCallingLab/releases/download/v0.5.11/DEVICE-VALIDATION.md)

**Wi-Fi Calling 仅验证 VOXI，上网卡仅验证 CMHK。** 实测环境为 Redmi Note 12 Turbo（marble）、Android 17 官改 ROM、Magisk 31.1 和 BeeSIM 1.3.6。需两槽可拆卸、只插一张实体 eUICC，系统能唯一识别这两张卡。其他环境未验证。

一键切换将 CMHK 放在逻辑卡一，将 VOXI 放在逻辑卡二。换槽前先撤销旧订阅，复电后重新核对卡片。无需挪动实体卡。测试中 CMHK 注册 LTE 并通过系统联网验证，从首页点「切到保号」到确认 WLAN 语音可用约 31 秒，未重启。一次往返的结果不代表所有网络和设备。

### 安装与操作

1. 保留旧包，开启飞行模式、关闭移动数据，连上 Wi-Fi。安装同版 APK，在 Magisk 安装 `WifiCallingLab-Magisk-0.5.11.zip`。只更新 APK 不会更新后台。
2. 一键切卡还需同页的 `WfcExperienceGuard-0.4.0-preview.4.apk`，沿用上版。LSPosed 中启用「SIM Control 体验优化」，勾选「USIM 卡应用」。电话服务和系统界面分别用于处理切换提示和飞行模式防误触。重启并解锁。
3. 允许电话、通知和 Magisk 授权。在「管理」核对并绑定 VOXI。已绑定无需重复。在「⋯」开启 Wi-Fi Calling 和后台自动恢复。
4. 「切到上网」首次确认后，后续点击会自动选择 CMHK，核实身份和默认数据卡后开启蜂窝，可能产生流量或漫游费用。不代开数据漫游。可在「管理」取消一键授权。
5. 「切到保号」先开启飞行模式并核实无线电关闭，再选 VOXI 并回到逻辑卡二。等首页显示「Wi-Fi Calling 已连接」。身份不明、卡槽未恢复时请保持飞行模式，先从「管理」核实，勿手动打开蜂窝。

分槽只作用于本应用的一键切换，无法约束系统设置、手动 USIM 选卡或其他应用。换槽期间服务会短暂中断。首次安装和模块升级需重启，日常往返实测无需重启。

<details>
<summary>历史版本、旧设备说明与实验性 ADB 版</summary>

## 历史正式版 0.5.9

更新桌面和连接成功通知的图标。下载模块 ZIP，在 Magisk 中安装后重启。[下载 0.5.9](https://github.com/1e0sig/WifiCallingLab/releases/tag/v0.5.9)


## Wi-Fi Calling 体验优化 0.3.0

[下载合并 LSPosed 模块、源码与说明](https://github.com/1e0sig/WifiCallingLab/releases/tag/experience-v0.3.0)

新增隐藏状态栏飞机图标，保留控制中心飞行模式按钮；原有卡槽提示拦截和 5 秒三连点关闭防误触代码不变。此功能不改飞行模式、移动数据、IMS 或系统图标隐藏设置。

覆盖安装同签名 APK，LSPosed 沿用电话服务和系统界面两个作用域，重载系统界面或重启后生效。新装时需启用该模块及两个作用域。恢复可停用模块并重载/重启。

已在 Redmi Note 12 Turbo（marble）、Android 17 官改 ROM、Magisk 31.1、现有 LSPosed 和 VOXI 环境检查桌面/App/控制中心顶部的隐藏效果，WLAN IMS 语音及实际飞行模式保持正常。其他环境、锁屏、整机重启和系统升级仍待验证；Wi-Fi Calling 仅在 VOXI 验证过。详细范围见发布页 VALIDATION.md。

## SIM Control 预览版 0.5.11-preview.15

[下载应用、Magisk 模块、体验优化 APK、源码和验证清单](https://github.com/1e0sig/WifiCallingLab/releases/tag/v0.5.11-preview.15)

**预览版。** 红米 Note 12 Turbo、Android 17 官改 ROM、Magisk 31.1、BeeSIM 1.3.6。仅 VOXI 有 WFC 实测记录。已验证本版沿用的后台选卡流程和 CMHK 蜂窝入网。**CMHK 使用 LTE 后切回 VOXI，WFC 可能无法自动恢复**。请勿将选卡成功视为通话可用。

1. 开启飞行模式，关闭移动数据。覆盖安装同版 APK 和 Magisk ZIP，更新体验优化 APK 至 0.4.0-preview.4。后台选卡需在 LSPosed 给「SIM Control 体验优化」勾选 USIM 卡应用（com.android.stk）。电话服务及系统界面用于换槽提示处理和防误触。重启并解锁。
2. 通过首页「管理」绑定 VOXI，已有绑定保留。只保留应用内的 USIM 入口。需单张实体 eUICC，且系统能唯一识别 CMHK 与 VOXI。菜单或身份不匹配会停止自动选择，可从「管理」手动处理。
3. 「切到上网」首次需确认，之后点击会自动选中 CMHK，重新核验后退出飞行模式并开启移动数据，可能产生漫游费。可在「管理」取消一键授权。
4. 「切到保号」先开启飞行模式并确认无线电关闭，再选择 VOXI。保持亮屏解锁。卡片识别与 WFC 恢复分别核对，IMS 回调延迟时额外检查 WLAN 语音能力。外部操作不受本应用约束。

## SIM Control 预览版 0.5.11-preview.12

**已知问题** 本版后台选卡在真机首次测试时停在 eSIM 列表，未选择目标卡。请暂勿使用一键切换。如已停在菜单，请保持飞行模式、退出菜单，从「管理」刷新并确认卡片及 WFC。

[下载应用、Magisk 模块、体验优化 APK、源码和验证清单](https://github.com/1e0sig/WifiCallingLab/releases/tag/v0.5.11-preview.12)

**预览版。** 红米 Note 12 Turbo、Android 17 官改 ROM、Magisk 31.1、BeeSIM 1.3.6。仅 VOXI 有 WFC 实测记录。新版已在真机核对 WLAN 语音判定和旧入口停用。后台选卡、换槽弹窗及切回后的回连耗时待重启验证。蜂窝上网和漫游未测试。

1. 开启飞行模式，关闭移动数据。覆盖安装同版 APK 和 Magisk ZIP，更新体验优化 APK 至 0.4.0-preview.2。后台选卡需在 LSPosed 给「SIM Control 体验优化」勾选 USIM 卡应用（com.android.stk）。电话服务及系统界面用于换槽提示处理和防误触。重启并解锁。
2. 通过首页「管理」绑定 VOXI，已有绑定保留。只保留应用内的 USIM 入口。需单张实体 eUICC，且系统能唯一识别 CMHK 与 VOXI。菜单或身份不匹配会停止自动选择，可从「管理」手动处理。
3. 「切到上网」首次需确认，之后点击会自动选中 CMHK，重新核验后退出飞行模式并开启移动数据，可能产生漫游费。可在「管理」取消一键授权。
4. 「切到保号」先开启飞行模式并确认无线电关闭，再选择 VOXI。保持亮屏解锁。卡片识别与 WFC 恢复分别核对，IMS 回调延迟时额外检查 WLAN 语音能力。外部操作不受本应用约束。

## SIM Control 预览版 0.5.11-preview.10

[下载应用、Magisk 模块、体验优化 APK、源码和验证清单](https://github.com/1e0sig/WifiCallingLab/releases/tag/v0.5.11-preview.10)

**部分实测。** 在 Redmi Note 12 Turbo、Android 17 官改 ROM、Magisk 31.1 上临时运行新版读卡代码，已验证 VOXI 原卡重读，原有后台随后确认 WFC 恢复。376 次双槽无线电采样全部为关闭。完整往返切卡在 preview.9 做过，本版尚未实测完整往返和蜂窝上网。

1. 在飞行模式下覆盖安装同签名 APK 和同版 Magisk 模块，重启解锁。已升级体验模块至 0.4.0-preview.1 的用户无需重装。现有 VOXI 绑定保留。
2. 在「切卡」进入 USIM 菜单并启用目标卡，返回后若仍显示原卡，新版会等待系统刷新，必要时自动重启 SIM 一次，即使只查看菜单也可能短暂中断 WFC。失败或卡片不符时请保持飞行模式，使用 USIM 的「Refresh 刷新」。
3. 「核验上网卡」会重新读取卡片。核对卡名和资费后，另行确认才允许退出飞行模式。切回 VOXI 也必须从 App 进入。系统或外部程序的操作不受此保护。
4. 回到原卡槽时增加等待身份字段的时间，读到其他卡立即停止。误报修复已通过模拟，仍待真机复现。

主应用 543 项检查、54 项切卡模拟及 15 项体验模块策略检查通过。详细步骤及回退见附件 README.md。

## SIM Control 预览版 0.5.11-preview.9

真机补测已确认 VOXI 绑定后 WFC 自动恢复，IMS 走 WLAN 且语音可用。桌面 USIM 快捷方式可打开管理页，进入系统菜单后不换卡返回，WFC 保持在线。一次回连在原槽就绪后报订阅变化，约 8 秒后系统确认恢复，仍需复测。后续完成一次 VOXI → 上网卡 → VOXI 往返。上网卡识别后 WFC 策略暂停，切回后系统自行恢复 WLAN 注册及语音，恢复阶段记录 6 秒，不含选卡与读卡。固定入口仍在。双槽无线电约每 200 毫秒采样一次，1,876 次均报告关闭，无法排除采样间隙。未测试开启蜂窝或快捷方式跨重启保留。

**选卡后请核对 Android 是否已更新订阅。** 实测一次卡内标记已变化，系统仍显示旧卡。保持飞行模式，使用卡片菜单的「Refresh 刷新」后再核对。启用提示超时、失败或两边状态不一致时，请勿点击「开启蜂窝上网」或关闭飞行模式。

[下载应用、Magisk 模块、体验优化 APK、源码和验证清单](https://github.com/1e0sig/WifiCallingLab/releases/tag/v0.5.11-preview.9)

**部分实测。** preview.8 在测试 ROM 上无法通过 Root 进程直接读取系统设置，preview.9 改用系统服务查询。已在飞行模式下验证升级重启、双槽无线电关闭、SIM 识别与未绑定时暂停自动恢复。已完成一次飞行模式下往返切卡，未验证蜂窝上网，开机早期无法连续观测无线电。 仅在 Redmi Note 12 Turbo、Android 17 官改 ROM、Magisk 31.1、单张 VOXI 上测试。新增功能适用于有系统 USIM 菜单的实体 eUICC，仅支持一张活动实体卡，需要 Root。

1. 保持飞行模式开启、移动数据关闭。已有独立更新的用户先覆盖安装 APK，再安装同版 Magisk ZIP。使用过旧体验优化模块的用户请覆盖安装 0.4.0-preview.1 或停用旧版，旧版仍会全局生效。LSPosed 只选电话服务和系统界面。重启解锁。
2. 打开「管理 SIM」或「切卡」，确认当前是 VOXI 后绑定。未绑定暂停 WFC 恢复。回到「⋯」核对卡槽、Wi-Fi Calling 与后台自动恢复，连接已通过系统验证的 Wi-Fi。
3. 点「固定 USIM 到桌面」并在桌面确认。选卡时点「打开 USIM 选卡」，确认中断蜂窝后在系统菜单选中并启用目标卡，返回 App 等待识别。
4. 切到上网卡先保留飞行模式。核对卡名和资费后再次确认「开启蜂窝上网」才会退出飞行模式。切回 VOXI 也从本入口进入。订阅不明、另一张同归属网卡或多卡活动时拒绝开启蜂窝。应用无法阻止系统或外部操作自行接入基站。

主应用 543 项本地检查、32 项切卡流程模拟及 15 项体验模块策略检查通过。完整步骤和回退见附件 README.md。回退前先切回 VOXI，旧版没有按卡保护。

## SIM Control 预览版 0.5.11-preview.8

> 已知问题：Android 17 部分 ROM 拒绝 Root 进程直接读取 Settings，导致 SIM 管理无法识别卡片。请改用 preview.9。

[下载应用、Magisk 模块、体验优化 APK、源码和验证清单](https://github.com/1e0sig/WifiCallingLab/releases/tag/v0.5.11-preview.8)

**真机未验证。** WFC Control 更名为 SIM Control，沿用原包名和签名。此前仅在 Redmi Note 12 Turbo、Android 17 官改 ROM、Magisk 31.1、单张 VOXI 上验证过早期版本的 WFC。新增功能适用于有系统 USIM 菜单的实体 eUICC，仅支持一张活动实体卡，需要 Root。

1. 保持飞行模式开启、移动数据关闭。已有独立更新的用户先覆盖安装 APK，再安装同版 Magisk ZIP。使用过旧体验优化模块的用户请覆盖安装 0.4.0-preview.1 或停用旧版，旧版仍会全局生效。LSPosed 只选电话服务和系统界面。重启解锁。
2. 打开「管理 SIM」或「切卡」，确认当前是 VOXI 后绑定。未绑定暂停 WFC 恢复。回到「⋯」核对卡槽、Wi-Fi Calling 与后台自动恢复，连接已通过系统验证的 Wi-Fi。
3. 点「固定 USIM 到桌面」并在桌面确认。选卡时点「打开 USIM 选卡」，确认中断蜂窝后在系统菜单选中并启用目标卡，返回 App 等待识别。
4. 切到上网卡先保留飞行模式。核对卡名和资费后再次确认「开启蜂窝上网」才会退出飞行模式。切回 VOXI 也从本入口进入。订阅不明、另一张同归属网卡或多卡活动时拒绝开启蜂窝。应用无法阻止系统或外部操作自行接入基站。

主应用 543 项本地检查、32 项切卡流程模拟及 15 项体验模块策略检查通过。完整步骤和回退见附件 README.md。回退前先切回 VOXI，旧版没有按卡保护。

## 自适应回连预览版 0.5.11-preview.7

[下载应用、Magisk 模块、源码和验证记录](https://github.com/1e0sig/WifiCallingLab/releases/tag/v0.5.11-preview.7)

**真机未验证。** 已完成 488 项本地检查。需已实测的版本可使用 [preview.5](https://github.com/1e0sig/WifiCallingLab/releases/tag/v0.5.11-preview.5)。此前仅在 Redmi Note 12 Turbo、Android 17 官改 ROM、Magisk 31.1、单张 VOXI 上验证。

- 自动回连要求飞行模式开启、移动数据关闭、Wi-Fi 已通过 Android 网络验证。未通过验证的 Wi-Fi 会暂停自动尝试。模块无法保证系统永不接入蜂窝网络。
- 增加弱网防抖、按历史调整原生注册等待、原卡槽提前监听以及掉线后撤回旧通知。统一首页与后台连接判断，显示实际恢复阶段、恢复方式和失败后的重试条件。

覆盖安装同签名 APK，在 Magisk 安装同版本模块并重启。开启飞行模式，关闭移动数据并连接 Wi-Fi。在「⋯」核对目标 SIM 和两个开关，展开「恢复记录」查看结果。完整操作与回退步骤见附件。

## 回连状态与监听优化预览版 0.5.11-preview.6

[下载应用、Magisk 模块、源码和验证记录](https://github.com/1e0sig/WifiCallingLab/releases/tag/v0.5.11-preview.6)

**真机未验证。** 已完成 417 项本地检查。需已实测的版本可使用 [preview.5](https://github.com/1e0sig/WifiCallingLab/releases/tag/v0.5.11-preview.5)。此前仅在 Redmi Note 12 Turbo、Android 17 官改 ROM、Magisk 31.1、单张 VOXI 上验证。

- 正常的 IMS 监听在手动连接成功后继续使用。识别到目标卡正由后台恢复时，暂时收起重复操作入口。
- 修正短探测跨越重试额度重置时间的判断。网络监听正常且无待重置额度时，离开 Wi-Fi 后直接使用低频复查。

覆盖安装同签名 APK，在 Magisk 安装同版本模块并重启。开启飞行模式，关闭移动数据并连接 Wi-Fi。在「⋯」核对目标 SIM 和两个开关，展开「恢复记录」查看结果。完整操作与回退步骤见附件。

## 恢复时间轴与后台优化预览版 0.5.11-preview.5

[下载应用、Magisk 模块、源码和验证记录](https://github.com/1e0sig/WifiCallingLab/releases/tag/v0.5.11-preview.5)

修复连续在线满 5 分钟后掉线仍受本轮重试上限限制的问题。后台异步核对卡槽提示，锁屏优先等解锁事件。首页增加一次连接成功过渡，未增加触感反馈。

1. 覆盖安装同签名 APK，在 Magisk 安装同版本模块，重启并解锁。仅更新 APK 无法更新后台。
2. 开启飞行模式、关闭移动数据并连接 Wi-Fi。在「⋯」中确认目标 SIM、Wi-Fi Calling 和后台自动恢复开关。
3. 展开「恢复记录」，点带箭头的记录查看各阶段耗时，最长一项为满条。总时间可能包含前次尝试和等待。

仅在 Redmi Note 12 Turbo、Android 17 官改 ROM、Magisk 31.1、单张 VOXI 环境开发测试，其他设备及运营商未验证。本版实测范围见发布页。

## 工具页与回连优化预览版 0.5.11-preview.4

[下载应用、Magisk 模块、源码和验证记录](https://github.com/1e0sig/WifiCallingLab/releases/tag/v0.5.11-preview.4)

新版工具页使用分组列表、滑动开关和带选中标记的 SIM 菜单。增加按压、页面切换及展开收起动画，跟随系统深浅色设置。菜单用于选择控制目标，不会直接操作 SIM 电源或更换卡槽。

1. 安装同签名 APK 更新界面，再在 Magisk 安装同版本模块并重启以加载回连优化。
2. 保持飞行模式开启、移动数据关闭，连接 Wi-Fi。打开首页右上角「⋯」，确认目标 SIM、Wi-Fi Calling 和后台自动恢复开关。
3. 展开「恢复记录」查看分段耗时。仅 Redmi Note 12 Turbo 每轮首次自动尝试在满足条件时缩短等待，手动操作和后续重试保留原时序。

仅在 Redmi Note 12 Turbo、Android 17 官改 ROM、Magisk 31.1、单张 VOXI 上验证过。具体范围与限制见发布页，其他运营商及设备未验证。

## 事件监听预览版 0.5.11-preview.3

[下载 APK、Magisk 模块、源码和测试记录](https://github.com/1e0sig/WifiCallingLab/releases/tag/v0.5.11-preview.3)

WFC 在线时保留 IMS 监听，状态变化时立即复查。在线且监听和保护条件正常时，每 120 秒兜底核验。系统报告可用但未见 WLAN 注册进展时，使用两组回调复核，避免空等和误切卡槽。

1. 使用同签名 APK 更新应用，再安装本版 Magisk 模块并重启。只更新 APK 无法启用新后台。
2. 保持飞行模式开启、移动数据关闭，连接 Wi-Fi。点首页「⋯」选择目标 SIM，确认 Wi-Fi Calling 和后台自动恢复已开启。
3. 展开「恢复记录」查看本版自动尝试的分阶段耗时。「连接详情」可刷新诊断，「SIM 操作」和「操作记录」按需展开。

仅在 Redmi Note 12 Turbo、Android 17 官改 ROM、Magisk 31.1、单张 VOXI 上做过有限测试，范围见发布页。未验证其他运营商、长期功耗或日常换网速度。

## 自动恢复预览版 0.5.11-preview.2

[下载 APK、Magisk 模块、源码和验证记录](https://github.com/1e0sig/WifiCallingLab/releases/tag/v0.5.11-preview.2)

在 Redmi Note 12 Turbo 上合并网络稳定等待和 IMS 核验。普通连接在临时切换卡槽前复查系统可用性，已自行恢复时跳过重接。首页按需刷新工具页，保留分阶段诊断。

**更新后台需要安装同版 Magisk 模块并重启。** 如果装有独立 APK 更新，请一并升级 APK。保持飞行模式开启、移动数据关闭并连接 Wi-Fi，在 WFC Control 右上角「⋯」选择目标 SIM，确认系统 VoWiFi 和「后台自动恢复」已开启。

只在 Redmi Note 12 Turbo、Android 17 官改 ROM、Magisk 31.1、单实体 VOXI 上验证了一次重启后锁屏自动恢复。未验证其他运营商、长期功耗或日常换网提速幅度。正式版仍为 0.5.9。

## 分阶段诊断预览版 0.5.11-preview.1（基础流程已实测）

[下载 APK、Magisk 模块、源码与验证说明](https://github.com/1e0sig/WifiCallingLab/releases/tag/v0.5.11-preview.1)

「工具与诊断 → 分阶段诊断」显示 SIM、OMAPI、USIM/ISIM、ePDG 和系统 IMS 的逐项进度。2026-12-10 已在 Redmi Note 12 Turbo（marble）、Android 17 官改 ROM、Magisk 31.1、VOXI、飞行模式开启/数据关闭环境验证基础流程：OMAPI 服务、ePDG 响应及系统 WLAN IMS 读取正常，**App 的 USIM/ISIM 通道访问受限，真实 AKA 未执行、未验证**。

进度、停止/退出、结果保留、深浅色跟随与系统分享入口已实测；测试前后独立查询均确认 WFC 在线。只升级 APK，后台保留 rc.2。本版模块整体升级/重启、成功授权通道、真实 AKA、其他设备及运营商仍待验证，详见发布页 DEVICE-VALIDATION.md。

已有原版 Magisk 模块可直接安装 APK 升级 App；后台仍是原模块。首次安装或需版本一致，在 Magisk 安装 ZIP 并重启。保持飞行模式开启、移动数据关闭、Wi-Fi 已连接，在工具页选 SIM，点「分阶段诊断 → 开始诊断」。诊断不切卡、不下电、不改 IMS 开关。此次仅补充验证记录，安装包未变，已装本版无需重装。

## Magisk 稳定性候选版 0.5.10-rc.2

[下载候选版、源码和验证说明](https://github.com/1e0sig/WifiCallingLab/releases/tag/v0.5.10-rc.2)

基于原版 0.5.9，增加 IMS 持续故障的有限恢复并缩短重连等待。仅在 Redmi Note 12 Turbo（marble）、Android 17 官改 ROM、Magisk 31.1、VOXI 单实体 SIM 环境验证；**长期稳定性、息屏及其他网络仍待观察，其他机型和运营商未经验证。** Wi-Fi 关闭约 130 秒、App 停止的单轮测试，从重新打开 Wi-Fi 至后台确认连接约 46 秒。

在 Magisk 安装候选版 ZIP 后重启；解锁确认版本，保持飞行模式开启、移动数据关闭并连接 Wi-Fi，在工具页启用后台自动恢复。卡槽提示继续使用已有 LSPosed 体验优化模块。正式版仍为上方的 0.5.9；候选版具体条件、回退步骤及观察限制见发布页附带说明。

## Magisk / Shizuku 整合预览版 0.6.0-preview.2

[下载整合版 APK、Magisk 模块及源码](https://github.com/1e0sig/WifiCallingLab/releases/tag/v0.6.0-preview.2)

同一个 WFC Control 应用内可选择 Magisk 或 Shizuku。**整合版和模式切换未经真机验证。** 旧 Magisk 版仅在 Redmi Note 12 Turbo（marble）、江南 4.0.5、Android 17、Magisk 31.1、VOXI 单实体 SIM 环境验证过。Shizuku 模式的 IMS 注册和卡槽复原仍待验证。

### 安装与切换

1. **免 root 使用**。安装发布页的 APK，在 Android 12 或更高版本通过无线调试配对并启动 Shizuku 13+。打开 WFC Control，选「Shizuku（无线调试）」，点「连接 Shizuku」并授权。手机重启后需再次启动 Shizuku。[Shizuku 操作指南](https://shizuku.rikka.app/guide/setup/)
2. **Magisk 使用或从 0.5.7 升级**。在 Magisk 31.0 或更高版本安装发布页的模块 ZIP，重启手机。模块内含同一个 APK。首次按模块方式安装时默认进入 Magisk，按提示授予电话及 root 权限。原 Magisk 版沿用相同包名和签名。
3. **Magisk → Shizuku**。进入右上角「⋯」→「运行模式 · Magisk」→「切换」。应用会检查卡槽并关闭 Magisk 后台自动恢复。若有进行中的 SIM 操作，等它结束后重试。若提示映射待恢复，先点「恢复原卡槽映射」。
4. **Shizuku → Magisk**。点击「切换到 Magisk 模式」。如有待恢复映射，先点「恢复原卡槽」。如尚未安装模块，按第 2 步操作。应用会记住成功选择的模式。切回后可在 Magisk 工具页按需重新开启后台自动恢复。
5. **连接 WFC**。在已验证的使用环境中，保持飞行模式开启、移动数据关闭，连接支持 WFC 的 Wi-Fi 并结束通话。点当前模式的连接按钮。Shizuku 模式下若仍未确认连接，可在只插一张实体 SIM 的双实体卡槽设备上点「尝试切换 SIM 卡槽」。请等待原卡槽复原，并以应用确认 Wi-Fi 注册和语音可用为准。

原独立 ADB 预览版使用另一个包名。如果它提示有待恢复映射，请先在旧应用恢复，再改用整合版。后台自动重连需要 Magisk。已安装的独立 LSPosed 体验优化模块由 LSPosed 管理。

## 已验证的使用环境

- 手机与 ROM：Redmi Note 12 Turbo（marble），江南官改 ROM 4.0.5，实机报告 Android 17（API 37）。
- 模块环境：WFC Control 0.5.7 使用 Magisk 31.1。体验优化 APK 0.2.0 使用 LSPosed 2.2.1。
- 网络与 SIM：连接 Wi-Fi、开启飞行模式、关闭移动数据，只插一张实体 SIM。
- **运营商仅在 VOXI 上实测可用。** 其他运营商、机型和 ROM 的兼容性尚未验证。

## WFC Control ADB 0.1.0 · 实验预览

**未经真机验证。** Redmi Note 12 Turbo（marble）／江南 4.0.5／Android 17／VOXI 是计划验证的环境。现有 Magisk 版曾在这套环境验证，免 root 版的 IMS 状态读取、启用、切槽和复原都还需要真机确认。

这个 APK 通过无线调试启动的 Shizuku 使用 ADB 的 `shell` 身份。支持手动查看状态和尝试连接 Wi-Fi Calling。后台自动重连、LSPosed 体验优化和小米 SIM 激活短信拦截目前仅在原版提供。

### 操作流程

1. 在 Android 12 或更新版本安装 [Shizuku 13+](https://shizuku.rikka.app/download/) 和[预发布页](https://github.com/1e0sig/WifiCallingLab/releases/tag/adb-v0.1.0-preview)的 `WFC-Control-ADB-0.1.0-preview.apk`。
2. 连接 Wi-Fi。在开发者选项开启「无线调试」，按 [Shizuku 启动指南](https://shizuku.rikka.app/guide/setup/#start-via-wireless-debugging) 完成配对并启动。确认 Shizuku 显示正在运行。手机重启后需再次启动 Shizuku。
3. 保留一张活动实体 SIM，开启飞行模式，确认移动数据关闭，并确认 Wi-Fi 仍连接。先结束正在进行的通话。
4. 打开 WFC Control ADB，点「连接 Shizuku」并授权。如果显示「Wi-Fi Calling 已连接」，状态已满足 Wi-Fi IMS 注册、语音能力及系统 WFC 可用三项检查。
5. 未连接时点「连接 Wi-Fi Calling」，等待 IMS 注册。如果仍未连接，并且手机有两个可拆卸实体卡槽、只插了一张卡，可以点「尝试切换 SIM 卡槽」。这会短暂切断 SIM 服务，随后尝试恢复原卡槽并重新核验 WFC。
6. 如果界面提示卡槽恢复待确认，保持 SIM 原样、飞行模式开启，重新连上 Shizuku 后点「恢复原卡槽」。恢复确认前请保留 APK 及应用数据，其中保存了原始映射。

首次试用建议避开依赖通话的时段。若试用时设备已运行 Magisk 版，请先在原版关闭后台自动重连，避免两个程序同时切槽。

</details>
