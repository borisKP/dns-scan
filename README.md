# NetPulse 网络脉络

[![Build Android APK & iOS IPA](https://github.com/borisKP/dns-scan/actions/workflows/build-release.yml/badge.svg)](https://github.com/borisKP/dns-scan/actions/workflows/build-release.yml)
![Platform](https://img.shields.io/badge/platform-Android%20%7C%20iOS-blue)
![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84)
![iOS](https://img.shields.io/badge/iOS-16%2B-000000)
![Tech](https://img.shields.io/badge/stack-Kotlin%20%7C%20Swift-orange)

暗色科技感风格的移动端网络诊断工具：**全链路网络可视测绘**、**DNS 持续探测与一键优选切换**、**热门应用连接质量监控**，以及 **Wi-Fi / 家庭网络严格顺序 4 阶段深度诊断**。

> 仓库名 `dns-scan` 沿用历史命名，应用正式名称为 **NetPulse 网络脉络**。Android 与 iOS 均为原生实现，功能一致。

## 目录

- [功能特性](#功能特性)
- [界面预览](#界面预览)
- [下载安装](#下载安装)
- [快速上手](#快速上手)
- [工作原理](#工作原理)
- [项目结构](#项目结构)
- [本地构建](#本地构建)
- [自动化测试与发布](#自动化测试与发布)
- [贡献](#贡献)
- [已知限制](#已知限制)
- [免责声明](#免责声明)

## 功能特性

### 1. 网络环境测绘与省市级动态地图

- 实时识别公网出口 IP、归属省市、运营商、内网 IPv4/IPv6、Wi-Fi 链路状态与当前生效 DNS。
- 内置全国 34 个省级行政区矢量轮廓与 70+ 城市坐标，Canvas 60/120fps 渲染声纳雷达、发光省域、贝塞尔跃点航线（如 **上海 → 杭州 阿里公共 DNS**），支持缩放、拖拽与「路径聚焦 / 全国视角」切换。

### 2. DNS 持续探测与一键优选切换

- 原生 `RFC 1035` UDP `:53` 与 `RFC 8484` DoH 探测：阿里、腾讯 DNSPod、火山引擎、114、百度、CNNIC、Cloudflare、Google、Quad9 及自定义 DNS。
- 统计最新延迟、均值、抖动、丢包率，绘制采样趋势折线图并给出综合评分。
- **Android**：本地 `VpnService` 仅接管虚拟 DNS（`10.215173.2/32`），业务流量 100% 直连；另提供系统私人 DNS（DoT）快捷跳转。
- **iOS**：本地回环 HTTP 服务实时生成苹果官方 `.mobileconfig` 加密 DNS 描述文件，Safari 一键安装，**无 VPN 图标、永久生效**，兼容免费 Apple ID 自签。

### 3. 国内热门服务连接质量探测

持续探测 **B站、小红书、抖音、微信、淘宝、微博、知乎、网易云音乐、米哈游、GitHub** 的 DNS 解析、TCP 握手与 HTTP 首包（TTFB）耗时，定位边缘节点并在地图高亮路径。

### 4. Wi-Fi / 家庭网络严格顺序 4 阶段深度诊断

| 阶段 | 检查内容 |
| :--- | :--- |
| 前置 | 代理与套娃识别：物理直连 / 本机 TUN / 软路由透明代理（`198.18.0.0/15` Fake-IP）/ 双重代理标红预警 |
| 1 | Wi-Fi 射频与信道：频段、频宽、RSSI/SNR、周边 AP 拥堵图（2.4GHz 推荐 1/6/11，5GHz 避开 DFS） |
| 2 | 空闲逐跳延迟：30 包网关 + 30 包纯 IP 公网 Ping（防 Fake-IP `0ms` 失真）、前 5 跳追踪、双重 NAT 识别 |
| 3 | 未缓存 DNS 对比：随机子域实测当前 DNS / 网关 DNS / 公共 DNS 解析延迟，排查多层转发 |
| 4 | 满载吞吐与 Bufferbloat：多线程饱和测速 + 同步满载 Ping，输出 `A+`–`F` 评级与 RPM 响应力 |

附加输出：按「单路由 / 软路由+AP / 旁路由+主路由 / Mesh」及主流固件（OpenWrt / 华硕梅林 / 小米 / TP-Link / 华为 / 爱快）生成可勾选的交互清单，并支持锁参复测的**优化前 vs. 优化后对比表**。

## 界面预览

以下截图来自 Android 模拟器真机运行（Android 15 / 1080×2400），展示 APP 主要界面。

> **隐私说明**：截图中的 IP 地址与城市信息为**脱敏示意值**（香港示例），非实际网络出口，仅用于界面展示。

| 网络地图首页 | DNS 矩阵 |
| :---: | :---: |
| ![网络地图首页](docs/screenshots/01_home.png) | ![DNS 矩阵](docs/screenshots/02_dns_matrix.png) |

| 应用质量探测 | 家庭网络 4 阶段深度诊断 |
| :---: | :---: |
| ![应用探测](docs/screenshots/03_app_probe.png) | ![深度诊断](docs/screenshots/04_deep_diagnosis.png) |

| 诊断说明与优化清单 |
| :---: |
| ![诊断详情](docs/screenshots/05_diagnosis_detail.png) |

## 下载安装

打开仓库右侧 **[Releases (latest)](../../releases/latest)** 下载最新自动构建产物，无需登录 GitHub 以外的平台。

| 平台 | 文件 | 要求 | 安装方式 |
| :--- | :--- | :--- | :--- |
| Android | `NetPulse-Android-debug.apk` | Android 8.0 – 15 | 下载后直接安装 |
| iOS | `NetPulse-iOS-unsigned.ipa` | iOS 16+ | TrollStore 导入永久免签；或 Sideloadly / 爱思助手 / AltStore 用个人 Apple ID 自签 |

**iOS 自签后首次使用**：进入「设置 → 通用 → VPN与设备管理」信任证书，并在「设置 → 隐私与安全性」开启开发者模式。

## 快速上手

1. 安装 APK / IPA 并打开 APP。
2. 首页查看当前网络环境与省市级地图。
3. 在 DNS 列表中运行探测 → 点击「一键智能优化」切换最优 DNS。
   - Android：允许本地 VPN 连接（仅接管 DNS，不影响业务流量）。
   - iOS：Safari 弹出描述文件安装页 → 安装后回 APP 继续。
4. 进入「深度诊断」，按 4 个阶段顺序执行 → 查看 Bufferbloat 评级与优化清单。
5. （可选）修改配置后锁参复测，生成前后对比表。

## 工作原理

- **DNS 探测**：UDP/DoH 双协议并发测量延迟、抖动、丢包，按目标服务多轮优选。
- **Android 切换**：`DnsTunnelVpnService` 建立本地虚拟 DNS 隧道，仅路由 DNS 流量，业务连接不走代理。
- **iOS 切换**：`DnsProfileServer` 生成 `.mobileconfig`（`com.apple.dnsSettings.managed`），由系统接管 DoH/DoT，不申请付费 Entitlement。
- **诊断顺序**：先识别代理环境，再依次执行射频、空闲延迟、DNS 对比、满载吞吐；前置结果决定后续阈值，避免 Fake-IP 与代理链路造成的误判。

## 项目结构

```text
dns-scan/
├── android/                     # Android 原生工程（Kotlin + Jetpack Compose + Material 3 + Gradle 8.11）
│   └── app/src/main/java/com/netpulse/app/
│       ├── network/             # DNS 探测、Wire 协议、网络环境识别、服务探测
│       ├── diagnostics/         # 家庭网络诊断引擎与分析模型
│       ├── ui/                  # Compose 界面、地图 Canvas、诊断面板
│       └── vpn/                 # 本地 DNS 隧道 VpnService
├── ios/                         # iOS 原生工程（Swift 5.9 + SwiftUI + XcodeGen）
│   └── NetPulse/Sources/
│       ├── Network/             # DNS 探测、DoH 描述文件服务、ICMP/Traceroute
│       ├── Diagnostics/         # 4 阶段诊断引擎
│       └── Views/               # SwiftUI 界面与地图
├── .github/workflows/
│   └── build-release.yml        # 双平台构建、测试、发布 Release
└── README.md
```

## 本地构建

### Android

环境：Android Studio Ladybug / Meerkat+，JDK 17，Android SDK API 35（`minSdk 26` / `targetSdk 35`）。

```bash
cd android
./gradlew testDebugUnitTest assembleDebug
# 产物：android/app/build/outputs/apk/debug/app-debug.apk
```

### iOS

需要 macOS + Xcode。iOS ARM64 二进制无法在 Windows 本地编译，推荐使用仓库自带的 GitHub Actions（见下节）。

```bash
brew install xcodegen
cd ios
xcodegen generate
open NetPulse.xcodeproj
# 在 Signing & Capabilities 选择个人 Apple ID Team，Cmd+R 真机运行
```

## 自动化测试与发布

推送到 `main` / `master` 或手动触发 workflow 后，CI 自动执行：

1. **Android**（`ubuntu-latest`）：JDK 17 → `gradlew testDebugUnitTest assembleDebug` → 上传 APK Artifact。
2. **iOS**（`macos-15`）：XcodeGen 生成工程 → 模拟器 XCTest → 无签名 Release `.ipa` → 上传 Artifact。
3. **发布**：下载两端 Artifact → 创建/更新 `latest` Release → 上传 `NetPulse-Android-debug.apk` 与 `NetPulse-iOS-unsigned.ipa`。

详见 [`.github/workflows/build-release.yml`](.github/workflows/build-release.yml)。

## 贡献

欢迎提交 Issue 与 Pull Request：

- 报告问题：请附设备型号、系统版本、APP 版本、复现步骤和诊断页截图。
- 提交代码：基于 `main` 新建分支，保持 Android/iOS 双端同等功能，补充对应单元测试。
- 规则/解锁脚本：仅同步公开来源，注明出处，不内置付费或私有接口。

## 已知限制

- 仓库尚未包含 `LICENSE` 文件，默认按下方免责声明使用；如需明确授权条款请与维护者确认。
- Android 端 DNS 切换依赖本地 VPN 权限；部分定制系统可能限制后台 VPN 常驻。
- iOS 自签安装 7 天有效期（AltStore / SideStore 可续签；TrollStore 永久）。
- 家庭网络诊断结果受路由器固件、拓扑复杂度与代理环境影响，建议按清单逐项优化后复测。

## 免责声明

BorisKP 发布的此项目中涉及的任何解锁和解密分析脚本仅用于资源共享和学习研究，不能保证其合法性、准确性、完整性和有效性，请根据情况自行判断。

- 间接使用脚本的任何用户，包括但不限于建立 VPS 或在违反国家/地区法律法规的情况下进行传播，BorisKP 对于由此引起的任何隐私泄漏或其他后果概不负责。
- 请勿将此项目的任何内容用于商业或非法目的，否则后果自负。
- 如任何单位或个人认为项目脚本涉嫌侵权，请提供身份证明与所有权证明，我们将收到认证文件后删除相关脚本。
- BorisKP 对任何脚本问题概不负责，包括但不限于由脚本错误导致的任何损失或损害。
- 必须在下载后 24 小时内从计算机或手机中完全删除以上内容。
- 任何查看或直接或间接使用本项目脚本的使用者都应仔细阅读此声明；一旦使用并复制了任何相关脚本或规则，则视为您已接受此免责声明。BorisKP 保留随时更改或补充此免责声明的权利。
