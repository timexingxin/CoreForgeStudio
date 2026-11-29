<div align="center">
  <img src="assets/logo.png" width="132" alt="CoreForge Studio Logo" />
  <h1>CoreForge Studio</h1>
  <p>
    <strong>面向 Windows 台式机与游戏本的游戏帧率优化、系统底层调试、CPU / DDR5 内存超频、自动分核负压烤机与《永劫无间》全面优化工具</strong>
  </p>
  <p>
    <code>v1.1.0</code> ·
    <code>Windows 10 / 11 x64</code> ·
    <code>AMD &amp; Intel Desktop / Laptop</code>
  </p>
  <p>
    <a href="https://github.com/timexingxin/CoreForgeStudio/releases/latest"><strong>立即下载 v1.1.0</strong></a> ·
    <a href="#快速上手教程">快速上手教程</a> ·
    <a href="#核心功能一览">核心功能一览</a> ·
    <a href="#v110-下载与文件校验">下载与校验</a>
  </p>
</div>

---

## 主页面实机预览

![CoreForge Studio 主页面总览](assets/overview.png)

> 集成了**总览看板**、**赛博防坑体检清单**、**实时核心频率 / 负压与双轨防拉伸波形**以及**整机硬件档案**，开机即可直观掌握当前系统的性能与低延迟就绪状态。

---

## 核心功能一览

### 1. 游戏帧率与低延迟优化
- **高精度时钟常驻锁**：基于 `NtSetTimerResolution` 将系统计时器稳定锁定在 `0.5000 ms`（`2000 Hz` 整除谐波）低抖动档位，支持开机启动及托盘后台常驻维持不释放。
- **DWM 与 GPU 呈现链路调优**：优化 DWM 合成与显卡低延迟唤醒参数、关闭 PCIe ASPM（AC/DC 双态同步）与多余后台唤醒，压低系统调用与画面呈现排队延迟。
- **鼠键外设零加速与驱动队列精简**：统一设置 1:1 零加速、`RawMouseThrottle` 节流清零、`mouclass / kbdclass` 输入队列与线程优先级调优，兼顾 4K/8K 高回报率鼠标与磁轴键盘手感。
- **USB 防挂起与 PCIe 中断优化**：关闭 USB 电源/驱动选择性挂起，合理配置独显与 USB xHCI 控制器的高优先级 MSI 中断，同时精简高占用后台组件以提升平均帧与 1% Low。

### 2. 系统调试与安全护栏
- **全流程 DryRun 差异预览**：每一项系统调优在写入前都会生成精确变更预览，改了哪项、原值是什么、目标值是什么一目了然。
- **写前自动快照与一键回滚**：所有高敏感改动写入前均在本地归档快照，参数不适应时可随时一键还原到修改前状态，并支持在快照中心单条管理与清理。
- **硬白名单防误伤护栏**：内置受保护服务、反作弊与高回报率外设驱动白名单，严格保护联网/Wi-Fi/加速器链、蓝牙音频、显卡驱动容器与悬浮层、浏览器凭据提权（`ElevationService`）、游戏平台与主流反作弊（Steam / Epic / GamingServices / NeacClient / ACE / Vanguard / EAC / BE 等）及 AMD 双 CCD X3D 调度链。

### 3. CPU 与 DDR5 内存超频
- **CPU 体质摸底与分核 CO**：通过单物理核稳态采样与双源金核（硬件 CPPC + 摸底实测）定位金核顺位，支持按 CCD / 金核 / 弱核分组精细步进。
- **CPU SMU 实时下发与固件直写**：支持 AMD Ryzen（含 `9800X3D`、`9955HX3D` 等 X3D 桌面/笔记本平台）SMU 实时调校与免进 BIOS 的 `AMD_ACPI` WMI 固件写入，支持 `Auto` 双路径复位与开机自动下发守护跨重启保持。
- **DDR5 内存调优与防卡自检护栏**：支持 64 项主/副时序、供电电压与「猫娘内存超频」预设解析洗白，内置分频、颗粒 `tRFC1` 纳秒与 `FCLK / VSOC` 安全自检阻断及甜点档方案，并在烤机期间实时监测 WHEA 与温度红线即时熔断回退。

### 4. 自动分核负压跑测试（Auto-OC）
- **5 阶段自动分核寻优**：依次执行基线测算、全核阶梯下探、逐核 1T/2T 精修、热态 VT3 压力复检与安全余量收敛，自动筛选适合日用稳态的分核 Curve Optimizer 方案。
- **实时防时钟拉伸与崩溃续传**：烤机过程持续监测有效频率比、温度红线与处理器 WHEA 硬件报错（排除无关 PCIe AER 误报），遇异常自动收敛并在持久化票据中防连续盲目重启。

### 5. 《永劫无间》全面优化与核心调度专区
- **内核级核心隔离（Reserved CPU Sets）**：支持读取/修改并回读校验 `ReservedCpuSets`，提供单个逻辑处理器、完整物理核心、核心分组与自定义核心 4 种模式、SMT 半拆核防呆告警以及写前快照回滚。
- **FlexCore V1–V9 多模调度规则与四维 IFEO**：内置 `V1–V9`（含 `V7 主核专注`、`V8 双星`、`V9 动态追焦满血`）智能选核与稳态线程绑定引擎，支持 CPU / GPU / 内存页 / I/O 四维启动优先级持久化与完整还原，联动单游戏全屏优化（FSO）、31 项 `boot.config` 调优、NVAPI 双档案预设与 DX11 着色器预热。

---

## 快速上手教程

### 运行环境要求
- **操作系统**：Windows 10（21H2 及以上）或 Windows 11（64 位 `x64`）
- **运行权限**：需**以管理员身份运行**（程序启动时会自动申请提权以读写系统与硬件接口）
- **界面组件**：Microsoft Edge **WebView2 Runtime**（安装包与主程序已内置微软官方引导组件，精简版系统缺失时自动一键补齐并直接进入界面）
- **可选底层驱动**：如需读取分核有效频率 / VID、使用 AMD SMU 实时调校或免进 BIOS 直写，建议配合签名驱动 **PawnIO**；如需本地自动烤机/压测，可将 `y-cruncher`、`TestMem5`、`PresentMon` 放入程序同级 `engines\` 目录或通过界面绑定外部目录。

### 四步上手流程
1. **安装或解压运行**：下载下方的「单文件快速安装包」直接安装（已支持自动识别已有安装路径原位覆盖升级，缺失 WebView2 自动补齐），或解压「绿色免安装压缩包」后以管理员身份运行 `CoreForge.Host.exe`。
2. **整机防坑体检**：进入「总览看板」，点击右侧 **「一键全机体检」**，根据赛博防坑体检清单排查高延迟时钟、驱动覆盖层、后台占用或调度短板。
3. **按需优化并保留快照**：在「系统调试」「核心调度（永劫无间专区）」「CPU 超频 / 内存调优」页面中，先预览改动项再执行应用；每次修改都会自动保存写前快照。
4. **分核负压自动寻优与安全回滚**：进入「CPU 超频」页即可启动自动分核负压跑测；任何调优或超频参数若手感不合预期，均可在「快照」中心随时一键恢复。

> **安全提示**：CPU 负压与 DDR5 内存时序高度依赖硬件个体体质与散热条件，建议充分烤机稳定后再执行写入 BIOS 固化，并留意保留主板 BIOS 中的 `Clear CMOS` 复位方法以备极限超频自检兜底。

---

## v1.1.0 下载与文件校验

> 当前最新版本为 **`v1.1.0`**，历史版本可在 [Releases 页面](https://github.com/timexingxin/CoreForgeStudio/releases) 查看。

| 安装方式 | 文件名 | 大小 | 下载地址 | SHA-256 校验值 |
|---|---|---|---|---|
| **单文件快速安装包（推荐）** | `CoreForgeStudio-Setup-win-x64.exe` | `160.65 MB` | [点击下载 v1.1.0 安装包](https://github.com/timexingxin/CoreForgeStudio/releases/download/v1.1.0/CoreForgeStudio-Setup-win-x64.exe) | `9D3B0B8FE274CD49186970730A26B588493F048C7D489833D205E2D768F4F845` |
| **绿色免安装压缩包** | `CoreForgeStudio-Portable-win-x64.zip` | `95.28 MB` | [点击下载 v1.1.0 绿色版](https://github.com/timexingxin/CoreForgeStudio/releases/download/v1.1.0/CoreForgeStudio-Portable-win-x64.zip) | `5061816E621BFBC6CE7DEFC9E05E670E27CD4E772277DE6AECF50651FDC9C794` |