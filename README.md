# ThinkPad T14 Gen3 黑苹果 EFI（macOS 26.7.3 · WhateverXe 显卡版）

ThinkPad T14 Gen3（i5-1250P / Iris Xe）升级到 macOS 26.7.3 后核显打不开（NootedGreen 黑屏）时，这份 EFI 换用 **WhateverXe** 驱动把核显、Metal 加速重新点亮，并修好了内建麦克风、音频、蓝牙热点与核心温度读取。

- 系统：macOS 26.7.3（build 25G342）
- 引导：OpenCore 1.0.8 RELEASE
- 机型（SMBIOS）：MacBookPro16,2（Board `Mac-5F9802EFE386AA28`）
- 状态：日常可用，**唯一遗留问题是睡眠**（见下文）

---

## 一、用之前的必读

### 1. 三码已清空，必须自己生成

出于隐私，本仓库 `config.plist` 里的 `SystemSerialNumber`、`MLB`、`SystemUUID` 已清空，`ROM` 为 OpenCore 默认值。

请用 **GenSMBIOS**（或 OCAT）以 `MacBookPro16,2` 生成一套属于自己的三码填回 `PlatformInfo → Generic`，再进系统。直接使用空三码大概率无法正常登录 iCloud / App Store。

### 2. BIOS 的显存必须设 256MB

`Config → Display → Total Graphics Memory` 保持 **256MB**。

WhateverXe 要求 BAR2 aperture 正好 `0x10000000`（256MB），设 512MB 会立刻退回 8MB 显存、没有 Metal。改了 BIOS 后进不了系统，改回 256MB 即可，EFI 不用动。

### 3. CPUFriend 已禁用

本版把 `CPUFriend` 与其数据表 `CPUFriendDataProvider` 设为 **`Enabled=false`**：那份数据表是按原作者机型 Board ID 生成的，换机器直接启用没有意义。

想用电源管理优化，就按自己的机型重新生成 `CPUFriendDataProvider` 后再把两条打开（放在 `SimpleHDA` 之后）。

---

## 二、已正常工作

| 项 | 说明 |
| --- | --- |
| 核显 / Metal | WhateverXe 0.9.0（OC 注入）+ WhateverXe-Graphics 0.4.6（安装包写入 `/Library/Extensions`），VRAM 1536 MB，Metal 2 |
| 喇叭 / 耳机 | AppleALC 1.9.8 + SimpleHDA 1.0.3，`alcid=11 alcverbs=1`，开机稳定 |
| 内建麦克风 | IntelSSTDMIC 1.0.7 + `-sstdmiclayout=4 -sstdmicfw=adl`（DMIC 阵列走 Intel SST） |
| 键盘 / 触摸板 | VoodooPS2Controller + VoodooI2C/VoodooI2CHID，手势正常 |
| Wi-Fi | ForbiddenItlwm 0.7.0-beta.4，5GHz / 802.11ax（`itlwm_he=1`） |
| 蓝牙 / 隔空投送 / iPhone 热点 | IntelBluetoothFirmware + BlueToolFixup + BTLEAdvFixup 0.9.13，热点可直连 |
| 有线网卡 | IntelMausi 1.0.8 |
| 电池 / 亮度 / 风扇 | SMCBatteryManager、SSDT-PNLF、YogaSMC |
| CPU 核心温度 | SMCProcessor + `lilucpu=16`（Lilu 1.7.3 不认识 i5-1250P 型号代码，不加读不到核心温度） |
| 摄像头 | Integrated Camera 可枚举取流，体感略慢 |
| **睡眠** | **不可用，见下节** |

---

## 三、遗留问题：睡眠

**现象**：点「睡眠」后约 25～60 秒机器自动重启，电源日志报 `EFI/Bootrom Failure after last point of entry to sleep`（`0x1F`），即固件没能真正进入 S3。

**已排查排除**：BIOS 睡眠模式（已是 S3/Linux）、休眠镜像（`hibernatemode 3` 同样失败）、睡前关 Wi-Fi、RTC 写入冲突（RTCMemoryFixup 屏蔽全部写入仍失败）、ACPI 补丁与各项兼容开关（与同型号参考配置一致）。

**定位到驱动**：临时停用 16 个非必需驱动后可以睡着不再重启；分批恢复后范围缩到 8 个之内（NVMeFix、YogaSMC、ECEnabler、SMCBatteryManager、SMCProcessor、AppleALC、SimpleHDA、IntelSSTDMIC），未定位到具体哪一个。测试中还出现过开机即崩溃，所以不建议继续做逐个停用的对照试验。

**即使睡着也唤不醒**：内核崩溃报告分别指向 WhateverXe 进入睡眠时和唤醒时的网络部分。WhateverXe 上游只确认显示器开关可用，未把系统睡眠列为支持项。

**当前处理**：`hibernatemode 25`、`standby 0`、`powernap 0`，并把 `sleep / displaysleep / disksleep` 全设为 `0`（不自动睡、不自动熄屏）。

**日常建议**：用完直接关机，不要点「睡眠」。以后要研究，前提是 WhateverXe 支持系统睡眠，否则解决了「睡下就重启」也可能在唤醒时崩溃。

---

## 四、其他须知

- **boot-args**（已含在 config 里）：
  `-allow3d -disablegfxfirmware -igfxdvmt -vi2c-force-polling -btleadv -btleadvnodupfilter -itlwmlidwake itlwm_he=1 alcid=11 alcverbs=1 -sstdmiclayout=4 -sstdmicfw=adl -btleadvlocalkeys -btleadvirklist -v lilucpu=16`
  - `lilucpu=16` 必留，删了核心温度就没了。
  - `-v` 只是详细启动文字，不喜欢可以删掉，不影响功能。
- **音频 kext 顺序不要动**：`Lilu → AMFIAnchor → AMFIAnchorInjector → AppleALC → WhateverXe → IntelSSTDMIC → ECEnabler → SimpleHDA`。SimpleHDA 必须在 IntelSSTDMIC 之后，否则开机偶发全程无声。
- **外放音量略小于 Windows**：codec 功放电平偏保守，属可接受范围。
- **IntelSSTDMIC 不要换回 1.0.6**：与 SimpleHDA 1.0.3 冲突，声音和输入会一起消失。
- **别运行 `powermetrics`**：这台机器读不出数据，且显卡驱动作者提到它曾导致死机。电池电流读数也不可信。
- `csr-active-config=0x0A53`、`SecureBootModel=Disabled`：root 注入 TGL 显卡扩展与 AMFI 补丁的代价，属预期宽松配置。

---

## 五、安装

1. 把本仓库的 `EFI` 文件夹放进 ESP 分区根目录（`EFI/OC`、`EFI/Boot`）。
2. 用 GenSMBIOS 生成 `MacBookPro16,2` 三码，填进 `config.plist → PlatformInfo → Generic`。
3. BIOS 里把 `Total Graphics Memory` 设为 **256MB**，Secure Boot 关闭。
4. macOS 里装 `WhateverXe-Graphics-0.4.6.pkg`（写入 `/Library/Extensions`，装完重启）。

> 本包只含 `EFI/Boot` 与 `EFI/OC`，原作里的 `EFI/Microsoft`（Windows 引导文件）已移除以减小体积。你的 ESP 上如果已有 Windows 引导，保留原样即可，不要被这里的 `EFI` 覆盖掉。

---

## 六、致谢

WhateverXe（b00t0x）、WhateverXe-Graphics、ForbiddenItlwm、BTLEAdvFixup、IntelSSTDMIC（qqaoshi888 重写版）、SimpleHDA、AppleALC、Lilu / VirtualSMC / WhateverGreen 等 Acidanthera 项目，以及 OpenCore 与 Voodoo 系列驱动的作者。

EFI 配置与测试记录为本机实测，不同批次硬件（屏幕、网卡、声卡）可能需要微调。使用风险自负，请先备份原 EFI。
