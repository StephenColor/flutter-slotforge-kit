[English](README.md) | **简体中文**

# SlotForge Kit for Flutter（预约时段 · 日程 · 时区引擎）

> ### 🎮 [在线交互试玩 →](https://stephencolor.github.io/flutter-ai-starter-kit/)
>
> 这一系列套件的可点击 HTML 演示：流式 Markdown 对话、一次完整语音回合、一块看板，十款套件一页看完。不用安装、不用注册。

**不会重复预订的预约流程，和穿越时钟切换依然准确的时间段：墙钟时段引擎、日／周日程视图，以及「占位 → 确认」流程，零第三方依赖。**

<p align="center">
  <img src="showcase/screens-overview.png" alt="九屏总览：工作室首页、日日程、周条、带倒计时的确认弹窗、预订成功、深色模式、320dp 三倍字号、时区选择与休息日" width="880">
</p>

本仓库是公开展示页；源码为商业包，在
[Gumroad 出售 — $1.90](https://stephencolor.gumroad.com/l/flutter-slotforge-kit)，
也可在 [Codester](https://www.codester.com/items/78179/slotforge-flutter-booking-slots-and-agenda) 购买。仓库内不含任何 `.dart` 源码。

---

## 它解决的三个问题

**1. 不存在的 09:00。** 时间段通常按设备时区生成、按瞬时时间存储。夏令时前拨的那一夜，有一个「时间」被跳过；回拨的那一夜，有一个出现两次。SlotForge 在工作室的**墙钟**上生成格子，再通过带真实转换表的时区换算，落在被跳过那一小时里的时段会挪到第一个真实分钟并打上标记——界面可以如实说明，而不是悄悄卖出一个不存在的时间。

**2. 重复预订。** 两位客人同时打开 19:00，两次点击相差 40 毫秒。先查后写会让两条都成功。SlotForge 用**占位**原子地拿走座位，倒计时期间保留，确认时再查一次；第二位客人拿到有类型的拒绝（`full`），不是崩溃，也不是覆盖别人的记录，第一位客人的倒计时照常走。

**3. 忽略翻台时间的时段。** 60 分钟的项目加 15 分钟收拾，房间要到 10:15 才空出来，所以 10:00 从来就不是真正可约的。每一笔预订按所属服务的缓冲时间撑开，候选时段也同样撑开，因此 10:05 开始的预订同样会排除 09:00。

<p align="center">
  <img src="showcase/screen-2-day.png" width="270" alt="日日程：上午／下午分组、剩余座位与价格">
  <img src="showcase/screen-4-sheet.png" width="270" alt="带实时占位倒计时的确认弹窗">
  <img src="showcase/screen-6-dark.png" width="270" alt="深色模式下的日程">
</p>

## 套件内容

- `WallDate` 与 `WallTime`：不带时区的民用类型，用于营业时间、假日与「每周二 09:30」
- `TimeZoneRules`：11 个时区 2025–2027 的转换表，处理被跳过与重复的时刻，并支持任意自定义时区
- `OpeningHours`：每周区间、午休分段、按日期例外与校验
- `SlotEngine`：墙钟网格、每服务翻台、提前量、可约窗口、座位容量、「仅剩几位」、夏令时安全去重、周概览、下一个可约
- `BookingLedger`：原子占位、确认时二次容量校验、取消、过期清扫、同客去重
- `BookingController`：五阶段流程、实时倒计时、过期请求丢弃、查看时区切换
- 界面：`SlotTile`、`DayAgenda`、`WeekStrip`、平板用 `WeekBoard`、`AgendaHeader`、`BookingSheet`、`ZoneSelector`
- `SlotThemeData`：一个种子色生成浅色与深色，未注册时回落到当前 `ColorScheme`
- *Kiln & Clay* 演示工作室：四项服务、一整周预订、10 分钟占位倒计时、时区选择

## 时区是怎么处理的

时间段在工作室墙钟上生成，切换时钟时 09:00 仍是 09:00，变的只是存储的瞬时时间。时长同样按墙钟计算：跨越春季切换的 90 分钟课程，墙钟是 90 分钟，时间轴上只有 30 分钟，两者都存。出现两次的墙钟读数取较早的瞬时时间。查看时区只改变标签，绝不移动预约。

## 质量

- `flutter analyze` 0 issue，**271 项测试**
- 280–430 dp 宽度 × 1.0×／2.0×／3.0× 字号，浅色／深色／RTL
- 交付的 ZIP 在干净目录里复测通过
- Flutter 3.35+（在 3.50.0 验证），Dart 3.9+，零第三方依赖

## 在哪里购买

- [Gumroad — $1.90](https://stephencolor.gumroad.com/l/flutter-slotforge-kit)：即时下载，30 天退款
- [Codester](https://www.codester.com/items/78179/slotforge-flutter-booking-slots-and-agenda)：Regular 或 Extended 授权

下载包内含 `lib/`、`test/`、截图与中英 README。不含 `android/`、`ios/` 目录：先用你的包名 `flutter create`，再把 `lib/` 与 `pubspec.yaml` 覆盖进去，步骤见 README。

## 授权

商业授权：可在无限个应用中使用源码、修改、闭源发布；不得转售或公开源码本身。详见 [`LICENSE-COMMERCIAL.md`](LICENSE-COMMERCIAL.md)。

---

## Flutter Production Suite 全家桶

十款零依赖 Flutter 套件，合计 1,677 项测试。本仓是其中之一——[10-in-1 全家桶](https://stephencolor.gumroad.com/l/flutter-production-suite) 一次拿到全部十款，**$14.90**，逐款单买则要 $19.00。

<p align="center">
  <a href="https://stephencolor.gumroad.com/l/flutter-production-suite">
    <img src="showcase/series-cover-1280x720.png" alt="Flutter Production Suite 十款套件" width="880">
  </a>
</p>

| # | 套件 | 它解决什么 |
|---|------|-----------|
| 01 | [AI Starter Kit](https://github.com/StephenColor/flutter-ai-starter-kit) | 流式 AI 对话 + 订阅付费墙 |
| 02 | [VoiceMode Kit](https://github.com/StephenColor/flutter-voice-mode-kit) | 全屏语音助手：波形、聆听与打断 |
| 03 | [StreamKit](https://github.com/StephenColor/flutter-streaming-markdown-kit) | 流式 Markdown 聊天界面：代码块与工具调用卡片 |
| 04 | [PaywallFlow Kit](https://github.com/StephenColor/flutter-paywall-flow-kit) | 六套付费墙与试用漏斗，共用一套购买状态机 |
| 05 | [SyncSpool Kit](https://github.com/StephenColor/flutter-syncspool-kit) | 离线优先同步队列与同步状态 UI |
| 06 | [FirstRun Kit](https://github.com/StephenColor/flutter-firstrun-kit) | 首启引导、权限预热与聚光灯导览 |
| 07 | [FormCraft Kit](https://github.com/StephenColor/flutter-formcraft-kit) | 多步向导表单：异步校验、分支与草稿续填 |
| 08 | [PaletteKit](https://github.com/StephenColor/flutter-palette-kit) | 命令面板：模糊搜索、排序与标签分面 |
| 09 | **SlotForge Kit**（本套件） | 预约时段、日程与跨时区墙钟时间 |
| 10 | [BoardForge Kit](https://github.com/StephenColor/flutter-boardforge-kit) | 看板引擎：分数排序键、WIP 上限、批量撤销 |

每个仓库的授权一致：可用于任意数量的 App、可修改、可闭源发布。购买全家桶拿到的是同样的十个包，
外加一份总览 README 和一个列明每款版本与测试数的清单。
