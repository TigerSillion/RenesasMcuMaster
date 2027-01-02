# RenesasMcuMaster / RenesasForge：用串口搭一个真正能读变量、看波形的 MCU 工作台

[English version](README.en.md) · [快速开始](docs/quick_start.md) · [UART 协议 v1](docs/protocol/rforge_uart_debug_protocol_v1.md) · [模拟器手册](docs/uart_simulator_guide.md)

调电机时，一个变量的变化通常比一句 `printf` 更有说服力。比如程序中的速度给定改了，电流环有没有跟上？某一拍电压异常，能不能保留下来，回办公室再看？如果串口屏幕只会打印字符串，这些问题就很难回答。本项目想做的是一个面向 Renesas RX MCU 的 Windows 上位机：从字节流还原可寻址变量和带时间戳的采样，画出来、读回来、录下来。

更有意思的是：**第一遍调试不需要接 MCU。** 仓库自带 Python 模拟器和自动回归程序，用一对虚拟 COM 口就能把协议先走通。确认它们能相互理解后，再为实际板上固件实现同一协议。避免把协议错误误判成硬件故障。

> 这里的主线已经从历史 Qt/C++ 骨架迁移到了 WPF/.NET 10。本文依据当前仓库 `master` 的源代码与已有开发日志撰写。Python 的软件回放和理论数字不等于真实串口吞吐、客户实测、功率板验证。现版本是 UART MVP，**不是 JTAG/FINE 在线调试器，也不是通用地址写入工具或量产控制平台**。

## 1. 我们到底做了什么？

![WPF 数据路径](docs/images/desktop-pipeline-zh.svg)

| 功能 | 当前实现 | 不能混淆的边界 |
|---|---|---|
| 连接控制 | COM 口选择、8N1、打开/关闭、出错后的延时重连尝试 | 串口打开不等于收到合法帧 |
| 协议 | RForgeBinary（AA 55 + CRC），VOFA 兼容 ASCII CSV 行 | VOFA 模式只是本项目定义的逗号分隔文本，不是全部 VOFA+ 数据引擎 |
| 变量 | 获取描述表、选中读取/写入，类型与比例换算 | 地址和权限由设备实现，不能随意向真实板写 RAM |
| 波形 | 带时间戳的多通道数据模型；单通道选看、均值/峰峰值/频率估算 | 并非 16 路同时渲染，也无已验证的高频 FFT |
| 记录 | 写入 .rfr 文件、加载、倍速回放、CSV | 屏幕值、内存窗口和磁盘文件是三件不同的事 |
| 回归 | Python 设备模拟器和独立客户端，xUnit 测试协议及 Core | 现有 UI smoke 不是自动化界面或实板测试 |

## 2. 先把环境搭起来

### 软件安装与源码入口

| 项目 | 所需环境 / 当前依赖 |
|---|---|
| 主桌面程序 | Windows，.NET SDK 10.x；[App.csproj](src-dotnet/RenesasForge.App/RenesasForge.App.csproj) 指定 `net10.0-windows`、WPF、WinExe |
| Core / Protocol | `net10.0`，可作为纯逻辑库测试 |
| 串口库 | `System.IO.Ports 9.0.0`，见 [Transport.csproj](src-dotnet/RenesasForge.Transport.Serial/RenesasForge.Transport.Serial.csproj) |
| 绘图 | 项目引用 ScottPlot.WPF 5.0.54；当前窗口真正使用的是 XAML Canvas + Polyline，不能按 ScottPlot 性能推算 |
| 测试 | xUnit 2.9.3、FluentAssertions 6.12.1、Microsoft.NET.Test.Sdk 17.14.1；[UiSmoke](src-dotnet/RenesasForge.Tests.UiSmoke/RenesasForge.Tests.UiSmoke.csproj) 使用 MSTest 4.0.1 |
| MCU 模拟器 | Python 3.10+、`pyserial`、Windows 虚拟 COM 对（如 com0com 或 VSPE Pair） |
| MCU 端 | [rx_minimal](mcu_sdk/rx_minimal/rforge_protocol.h) 仅含 C 协议帧构造和 CRC，需自行接入目标工程的 UART/采样/命令处理 |

用 PowerShell：

```powershell
git clone https://github.com/TigerSillion/RenesasMcuMaster.git
cd RenesasMcuMaster
dotnet --version
python --version
python -m pip install pyserial
dotnet build RenesasForge.slnx -c Debug
dotnet test src-dotnet/RenesasForge.Tests.Unit/RenesasForge.Tests.Unit.csproj -c Debug
```

[RenesasForge.slnx](RenesasForge.slnx) 包含 App、Core、Protocol、Serial、Unit、UiSmoke 六个工程。不要把根目录的 CMake 当成主入口。

### 硬件接线：分两种情况

**推荐第一步：无硬件。** 用虚拟串口软件生成真正互通的 COM8 ↔ COM9 pair（不是两个孤立的 connector）。模拟器独占 COM9，GUI 或 tester 二选一独占 COM8；两端都配置 921600 baud，8 data bits、no parity、1 stop bit。数字是实例，不要求电脑上恰好有这两个编号。

**第二步：真实 MCU。** 仓库没有指定 RX 子型号、SCI 引脚、板卡原理图、固件工程、UART 时钟/寄存器配置。需以手头板卡手册确认 MCU TX 引脚接 USB-UART 的 RX、MCU RX 接适配器的 TX、共地或经合适隔离收发器；先核对 I/O 电平、电源地、电气隔离及方向，不能直接把 USB-UART 接到高压电机系统热地，也不能把 RS232 电平直接接 MCU。第一次验证只做只读/模拟数据，待验证实际变量表、允许访问范围与状态机后再开放写入。

### 一次最小的 GUI 演练

窗口 A：

```powershell
python tools/uart_mcu_sim.py --port COM9 --baud 921600 --protocol rforge --channels 8 --stream-hz 220
```

窗口 B：

```powershell
dotnet run --project src-dotnet/RenesasForge.App
```

在 GUI 中：

1. `Refresh` 刷新端口，选择 COM8 / 921600。建议第一次固定选择 **RForgeBinary**，点击 `Connect`。先看 Status，暂时不要开始 streaming。
2. `PING` → Log 应出现 ACK；再点 `GET VAR TABLE`，预期拿到四个默认模拟变量（速度、母线电压、温度、Iq 给定）。这与启动界面的三个 mock 变量不同。
3. 选中一个变量 `Read Sel`。确认地址、类型、单位和比例系数，让值真实从响应中更新；`Load Mock` 只恢复本地示例表。
4. `Ch=8, Hz=220`，点击 `SET STREAM`，再点 `STREAM START`。通过 `WaveCh` 切到 0、3、7；检查 Frames、Samples、CRC/Oversize 及 Errors。界面一次只画指定通道。
5. `Start Record`，等待几秒后 `Stop Record`、`Export CSV`；断开采集，再 `Load Record`、`Play`、`Pause`、`Stop`，观察 0.5/1/2/4 倍速回放。不接串口时也会有演示曲线，不要把蓝色断开状态的曲线误认成实测。

控件定义都在 [MainWindow.xaml](src-dotnet/RenesasForge.App/MainWindow.xaml)，事件触发和数据路由在 [MainWindow.xaml.cs](src-dotnet/RenesasForge.App/MainWindow.xaml.cs)。

## 3. 为什么串口收到 13 个字节，不一定正好是一帧？

UART 只是连续字节流。PC 每次收到的块大小由操作系统/驱动决定，不能假定一次 `DataReceived` 就对应一条命令。

[SerialTransport](src-dotnet/RenesasForge.Transport.Serial/Impl/SerialTransport.cs) 实际使用 SerialPort，设置 ReadTimeout=50 ms、WriteTimeout=250 ms，通过事件通知窗口。MainWindow 按当前 BytesAvailable 读取一块字节，交给 [ParserManager](src-dotnet/RenesasForge.Protocol/ParserManager.cs)。协议层积累字节，重建帧，窗口再根据命令字显式分发 ACK、VarTable、ReadMemory 和 StreamData。状态错误会安排 1200 ms 后的重连尝试（仍需检查端口是否打开和错误处理，不是保证一次重连就成功）。

### RForge v1 的 10 字节开销

![RForge 示例帧](docs/images/rforge-frame-zh.svg)

[完整协议说明](docs/protocol/rforge_uart_debug_protocol_v1.md)；实现见 [RForgeBinaryParser](src-dotnet/RenesasForge.Protocol/Parsers/RForgeBinaryParser.cs)、[CRC16](src-dotnet/RenesasForge.Protocol/Crc16Ccitt.cs)、[RX C 构帧](mcu_sdk/rx_minimal/rforge_protocol.c)。

| 相对 byte offset | 字段 | 字节数 | 规则 |
|---:|---|---:|---|
| 0 | SOF | 2 | AA 55 |
| 2 | Version | 1 | 01（v1 发送端） |
| 3 | Cmd | 1 | 命令编号 |
| 4 | Seq | 2 | uint16 little-endian |
| 6 | Length | 2 | payload byte 数；接收端上限 1024 |
| 8 | Payload | L | 各命令定义的数据 |
| 8+L | CRC16 | 2 | CCITT，poly=1021h，init=FFFFh，覆盖 version..payload，低字节先发 |

例如 Python tester 的初次 PING，选 seq=1、payload 长度 0：

```text
AA 55 01 01 01 00 00 00 55 97
      └──────────────┘ └───┘
        CRC 输入 6 B    0x9755（低字节先）
```

模拟器发送四字节 ACK（外层 seq=1 是发送端自己的序号，payload 中还带回原请求的 seq）：

```text
AA 55 01 02 01 00 04 00  00 01 01 00  68 0D
                        status=0, for_cmd=01, for_seq=1
```

注意 GUI 的 RForge parser 内部 `_nextSeq` 从 0 开始；Python tester 从 1 开始，不能只按上面某一组序号写死。

接收：扫描 AA55 → 头不足则等待 → len>1024 丢首字节继续扫描 → 包不完整保留等待 → CRC 错误丢首字节重扫 → 合法帧加入队列，再处理下一个。CRC 检查向量：ASCII `123456789` 得 0x29B1。**流式边界需额外验证**：如果累计 ≥10 字节且无完整 AA55，当前实现清空全部缓冲，可能丢失末尾单独的 AA；下批才到 55 就无法找回这帧。后面第 8 节有实际 Python 复现，不能把普通分包测试等同于任意噪声分包鲁棒。

AutoDetect 模式把字节分别喂给两个 parser，优先已识别类型，仍允许另一类型抢占；CSV 解析器只按换行拆 ASCII 行，并非严格鉴别。二进制 payload 自身可能包含换行，所以首次验证固定 RForgeBinary；切换模式会清空两边缓冲。这也解释了为什么已知协议时不宜长期使用混合自动探测。

## 4. 命令怎么从「读变量」走到 MCU 内存？

| Cmd | 用途 | 方向及实现 |
|---|---|---|
| 01 / 02 | PING / ACK | ACK v1: status:u8 + for_cmd:u8 + for_seq:u16；0 OK / 1 INVALID_CMD / 2 INVALID_PAYLOAD / 3 BUSY / 4 DENIED；旧空 ACK 仍允许 |
| 03 / 04 | STREAM_START / STOP | 改变模拟器 stream_enabled，再 ACK |
| 05 | SET_STREAM_CONFIG | `ch:u8,reserved:u8,hz:u16,flags:u16`；GUI flags=0，模拟器接受通道与频率字段，不应推断所有 flags 已实现 |
| 10 | GET_VAR_TABLE | 回复二进制描述表或兼容文本 |
| 11 | READ_MEM_BATCH | 请求重复 `addr:u32,size:u16`；响应 `count:u16` + 重复地址、长度和 raw，或兼容文本 |
| 12 | WRITE_MEM | 请求重复 `addr:u32,size:u16,raw[size]`，ACK；模拟器还尝试早期 `addr+float32` 格式 |
| 20 | STREAM_DATA | 8 字节 ts_us + N 组 `channel_id:u16,value:f32` |

一个很典型的错误是只看地址和 raw bytes，却忘了数据类型和 scale。[VarEngine](src-dotnet/RenesasForge.Core/VarEngine.cs) 保存地址到原始字节的映射，读值时按 descriptor 的类型（8/16/32 bit signed/unsigned、float32/64）解码，再乘 scale。写值时 MainWindow 倒过来除 scale，整数按实现 round / clamp（Int8 分支为 unchecked，不按其它整型一样 clamp），然后打包。当前 GUI Read Sel 为每项请求单个标量的字节数，虽有 ArraySize 元数据，不能当成完善的数组访问。

**可复算的小实验：** 默认模拟表里的 speed 地址是 0x20001000，类型 float32、scale=1、单位 rpm。首次获取该表后，读请求示例（seq=4）为：

```text
AA 55 01 11 04 00 06 00  00 10 00 20 04 00  5E 69
                         addr(4)   size(2)
```

仅在隔离模拟器上演示写请求，将这个变量的 raw 设为 42.5（float32 位图 0x422A0000）：

```text
AA 55 01 12 05 00 0A 00  00 10 00 20 04 00 00 00 2A 42  F9 E0
                         addr         size  raw(float)
```

若设备的 UInt16 原始值是 300、scale=0.1，UI 应显示 30.0；对应将 UI 设为 40.0，则 raw=400 (0x0190，90 01)。这是软件算例，不是某块电机的真实转速或 RAM 值。

GET_VAR_TABLE 的二进制描述项是 `addr:u32, type:u8, array_size:u16, scale:f32, unit_len:u8, name_len:u8, unit, name`，固定头 13 字节，表的前面再有 count:u16。文本例子 `g_speed,0x20001000,float32,1.0,rpm`。ReadMem 文本将值按 float32 转换，严谨的 int/double 读写优先用二进制表及 binary response。

Python 模拟器 [uart_mcu_sim.py](tools/uart_mcu_sim.py) 默认返回文本表和文本读值，并持续生成模拟物理量；可切到 binary：

```powershell
python tools/uart_mcu_sim.py --port COM9 --baud 921600 --protocol rforge --var-table-format binary --readmem-format binary
```

从 Renesas MAP 引入本地符号：

```powershell
python tools/uart_mcu_sim.py --port COM9 --baud 921600 --protocol rforge --map-file "C:\path\to\project.map" --map-prefix "g_,motor_,ctrl_"
```

代码按 CP932 读取，识别 `data ,g` 全局符号记录，默认前缀 g_/com_/gui_、最小地址 0x1000、最多 48 个变量，跳过 table/vect，猜测 u1/u2/u4、s1/s2/s4/f8 等命名类型和单位。它是在模拟器内部建立地址/数值关系，不是对实际目标内存作读取，也不是完整 DWARF/MAP 调试器。实际板必须自己实现白名单和读/写权限。

## 5. 从一帧到一条曲线，数据怎么走？

[StreamFrameCodec](src-dotnet/RenesasForge.Core/StreamFrameCodec.cs) 解析 binary payload（至少 14 B 且除去 8 B timestamp 后的长度能被 6 整除），或把合法 CSV 数值映射为顺序 channel_id（跳过非法项，因而列号可能压缩），CSV 采用收到时的 PC UTC 时间（毫秒 ×1000）或回放 fallback timestamp。五个数字不要混为一谈：

- binary 数据的 `timestamp_us` 是设备送来的时间戳；模拟器用 Unix 时间。真实 MCU 的计时基准由固件约定。
- `DataEngine` 默认保存最近 4096 **帧**，不是 4096 个通道值。每帧可以含多个 channel_id。 [DataEngine 源码](src-dotnet/RenesasForge.Core/DataEngine.cs)
- GUI 中 `WaveCh` 筛选一条曲线；找不到指定通道时无 sample（但 WaveCh=0 且通道表非空会取第一项）。`_waveBuffer` 有 900 个点，40 ms DispatcherTimer 排空队列、移位更新（名义 25 次刷新/秒）。当前绘图是均匀 x 坐标、幅值限到 ±1.2 后画图，不是带准确 timestamp 的 scope 横轴。
- 每 1 s 用最近最多 2000 帧计算所选通道的 mean、peak-to-peak 和频率；频率取由非正到正的两次及以上过零时间差：`(过零数-1)*1e6/(末-首 timestamp_us)`，有 DC 偏置/采样太慢时可能为 0 或不准。
- UI 的 Frames 统计出队协议帧（含 ACK 等），Samples 统计入队显示采样（含离线演示），不能拿这两个数当实际 ADC 采样频率。

以单元测试中 timestamp=123456 us、ch0=1.25、ch3=-2.5 的帧为例，我们构造了一条 seq=42 的完整 wire fixture：

```text
AA 55 01 20 2A 00 14 00
40 E2 01 00 00 00 00 00
00 00 00 00 A0 3F
03 00 00 00 20 C0
BA 61
```

第一行 length=20，后面 8 B 时间 + 2×6 B channel，尾 CRC=0x61BA。整帧 30 B。逐项拆开先得到原来的两个浮点值，再选 WaveCh=3 看 -2.5（当前固定绘图范围会裁剪幅度，但数值/记录不是裁剪后的值）。

## 6. 921600 波特率真的够吗？算一下再去测

![串口预算与录制格式](docs/images/record-throughput-zh.svg)

假设 8N1、无额外间隔及开销，每 byte 占 10 bit，RForge stream frame = 10 B 通用帧头尾 + 8 B timestamp + 6N B 通道 = 18+6N 字节。

| 通道数 | 帧频 | 每帧 | 线路需求 | 921600 baud 占比 |
|---:|---:|---:|---:|---:|
| 8 | 220 Hz | 66 B | 145200 bit/s | 15.76% |
| 16 | 400 Hz | 114 B | 456000 bit/s | 49.48% |
| 16 | 1000 Hz（预算示例） | 114 B | 1140000 bit/s | 123.70%，超出 |

例如 8×220 每秒 1760 个通道值，在 921600 线路理想上限内。但是 USB-UART 缓冲、调度、写入超时、CRC 错误、OS UI 线程等都没有算进去；不能据此承诺 16ch / 60 FPS 或 2Mbps。若 900 点都来自某一连续 220 Hz 通道，可覆盖约 4.09 s 的时间跨度（实际屏幕横轴不使用 timestamp）；4096 帧对应理想约 18.62 s 内存窗口。历史 [WPF 架构说明](docs/architecture/wpf_mvp_architecture.md) 的 16 路/60 FPS、2Mbps、8 h 是目标/性能基线说明，不是当前实测报告。

## 7. 记录文件比截屏有用在哪里？

[RecordEngine.cs](src-dotnet/RenesasForge.Core/RecordEngine.cs) 使用 RFR1 文件格式。窗口在接收有效 STREAM_DATA 时，将协议 payload 和其解码 timestamp 写入 chunk；不是把截图/渲染点保存成二进制。文件起始 4 B ASCII magic，然后每个 chunk 写 startTs:u64、endTs:u64、payloadLen:i32 和 payload，当前 Windows little-endian。追加用 SemaphoreSlim 串行，累计 32 chunk flush，停止时 flush/close；读取限制单 chunk ≤4 MiB，短读或坏 magic 会停止。

理想 8ch/220 frame/s 时，payload=56 B，每 chunk=20+56=76 B，约 16,720 B/s，完整 6 秒 1320 帧约 100,324 B（含 magic）；这不是此次磁盘实测。CSV 写 header `timestamp_us,channel_id,value`，每个 frame 每个有效 channel 一行。导出优先最近录制/加载过的文件，若没有才用最近 4096 帧内存；因此长录制请先停止，保存原 .rfr 再导出。回放 LoadRecord 按 timestamp 排序，播放时按 wall-clock × speed 找到该送出的帧，走同一个数据回调，但不重新放进 DataEngine，所以实时统计不保证等同回放统计。停止再开新采集要区分旧的屏幕值与新记录。

## 8. 如何回归，而不是看见一次波形就说「完成」

先关 GUI（COM8 不能被两个程序同时打开）；保持模拟器运行且不启用 auto-stream：

```powershell
python tools/uart_e2e_tester.py --port COM8 --baud 921600 --duration 6 --out build/e2e_report.json
```

[tester 实现](tools/uart_e2e_tester.py) 测 PING、配置 8ch/220Hz、GET_VAR_TABLE、READ_MEM_BATCH、WRITE_MEM ACK 与读回 42.5、STREAM_START、捕获、STREAM_STOP。判断是所有步骤 ok，且 STREAM_DATA 合法计数 >20；强调 **这个 tester 会写变量，只应连本地模拟器或经专门授权的无风险测试对象**。日志中历史 2026-02-15 的 COM8↔COM9 六秒 688 帧、最后 8 路、ok=true，是开发日志报告的过往软件虚拟串口结果；它不等于 1320 帧全部达到，也不是这次新测试。[历史开发日志](docs/development_log.md)

本次 README 核查中，执行了仓库原样的两个 Python 脚本（仅导入 helper 和使用内存串口写入替身，不使用真实 COM），还使用 Python 标准库 binascii 独立交叉检查 CRC：

| 回归 | 结果 |
|---|---|
| CRC 标准向量 `123456789` | 0x29B1 |
| PING、ACK、STREAM_DATA、SET_STREAM_CONFIG、READ、WRITE、READ response 七条示例帧 | 两个脚本输出一致，全部字节切分点通过 |
| 500 组确定性随机 payload（0..1024 字节长度范围内采样） | 两脚本编码/解码和独立 CRC 一致 |
| CRC 尾部 16 个单 bit 错误、oversize 长度 1025 | 两个 parser 能丢错帧并恢复到随后的合法帧 |
| 噪声 9 B + 独立 AA，再到剩余包 | 复现清空 buffer 导致 split-SOF 丢帧，需纳入后续回归 |
| 仿真 command handler + tester parser 内存回路 | PING/config/table/read/write/读回/start/stop，8ch stream 56 B 与 42.5 读回正确；调用 tick_vars 后值被模拟动态覆盖 |

项目已有 10 个实际 xUnit [ParserAndCoreTests](src-dotnet/RenesasForge.Tests.Unit/ParserAndCoreTests.cs)：正常帧、坏 CRC 恢复、半包、两类自动检测、文本变量表和读值、binary stream、CSV fallback、记录 chunk、回放/导出。另 [UI Smoke](src-dotnet/RenesasForge.Tests.UiSmoke/Test1.cs) 的 Baseline_ShouldPass 仅 Assert.IsTrue(true)，不是 UI 操作测试。当前核查环境缺 .NET SDK 和 pyserial，未新跑 dotnet build/test、Windows GUI 或真实串口回归；上面的 Python helper 检查不是替代这些验证。

### 让测试更像实际故障

- 模拟器提供 drop/CRC injection：

```powershell
python tools/uart_mcu_sim.py --port COM9 --baud 921600 --protocol rforge --channels 16 --stream-hz 400 --auto-stream --drop-rate 0.02 --crc-error-rate 0.01
```

先用 GUI 连，观察 CRC/Oversize 和帧数变化；若需要自动命令测试，先关闭 auto-stream，避免控制回复混在高负载流里；降低 --stream-hz 和 --channels 检查拥塞，模拟器捕获 write timeout 并统计，不代表零丢帧。VOFA 实例：

```powershell
python tools/uart_mcu_sim.py --port COM9 --baud 921600 --protocol vofa --channels 8 --stream-hz 150 --auto-stream
```

GUI 固定选择 VofaCompatible，只看 ASCII 波形；此模式没有 RForge 的变量命令/ACK 语义，不能要求 PING 和 WRITE 成功。

### 遇到真实应用前，要补的边界

1. **序号校验**：tester `ack_ok` 仅核实 status 和 for_cmd，没有按预期 for_seq 匹配；短 ACK 被当兼容 ACK，GUI 只是记日志。补上乱序、重复、超时、半包和 close/reconnect 的验收。
2. **接收边界**：二进制发送端设置 ver=1，现 C# 接收并未独立检查版本，payload 上限主要是 RX 约束；批量读写过大需分帧。AutoDetect 双 parser 和末尾 AA 的问题要独立处理。
3. **写入验证**：动态模拟变量会在 tick_vars 重算时覆盖 42.5；ACK ok 不一定意味着写入存在，模拟器对未知地址也可能 OK。用专门静态 test 变量与范围、类型、单位、访问白名单检查。真实 MCU 要在设备端强制权限。
4. **配置生效**：stream_worker 进入循环前保存 period=1/stream_hz；后续 SET_STREAM_CONFIG 改 stream_hz，不代表运行线程已重新计算 period。要验证在不同配置下实际 rate 才能下结论。
5. **UI/线程与存储**：当前订阅回调访问 UI 状态、同步 Dispatcher，录制异步不等待、display 每 sample 移位。高负载需实际验证线程安全、吞吐、队列和可靠关闭，而不是借 `ScottPlot.WPF` 名称声称高性能。历史 688/6s ≈114.7 帧/s，仅记录现象，不够证明根因。

## 9. 读源码时从哪里找东西

| 问题 | 文件 |
|---|---|
| Windows 启动与界面 | [App](src-dotnet/RenesasForge.App/App.xaml)、[MainWindow.xaml](src-dotnet/RenesasForge.App/MainWindow.xaml)、[MainWindow.xaml.cs](src-dotnet/RenesasForge.App/MainWindow.xaml.cs) |
| 串口设置与接口 | [ITransport](src-dotnet/RenesasForge.Core/Abstractions/ITransport.cs)、[Contracts](src-dotnet/RenesasForge.Core/Models/Contracts.cs)、[SerialTransport](src-dotnet/RenesasForge.Transport.Serial/Impl/SerialTransport.cs) |
| 协议分流与容量限制 | [ParserManager](src-dotnet/RenesasForge.Protocol/ParserManager.cs)、[RForgeBinaryParser](src-dotnet/RenesasForge.Protocol/Parsers/RForgeBinaryParser.cs)、[VofaCompatibleParser](src-dotnet/RenesasForge.Protocol/Parsers/VofaCompatibleParser.cs)、[Enums](src-dotnet/RenesasForge.Core/Models/Enums.cs) |
| 变量、波形与录制 | [VarEngine](src-dotnet/RenesasForge.Core/VarEngine.cs)、[DataEngine](src-dotnet/RenesasForge.Core/DataEngine.cs)、[StreamFrameCodec](src-dotnet/RenesasForge.Core/StreamFrameCodec.cs)、[RecordEngine](src-dotnet/RenesasForge.Core/RecordEngine.cs) |
| 由模拟器向 RX 固件移植 | [C 帧接口](mcu_sdk/rx_minimal/rforge_protocol.h)、[C 帧实现](mcu_sdk/rx_minimal/rforge_protocol.c)、[simulator](tools/uart_mcu_sim.py)、[tester](tools/uart_e2e_tester.py) |

旧版 Qt 仅为历史资产： [CMakeLists](CMakeLists.txt) 要求 CMake ≥3.21、C++20、Qt6≥6.5 Core/Gui/Qml/Quick/SerialPort/Test，GTest 可选；[main.cpp](src/app/main.cpp) 通过 QObject signals/slots 连 ConnectionManager 和 DataEngine，[QML](src/ui/qml/Main.qml) 的 waveform panel 仍是占位。不要在老 [ConnectionManager.cpp](src/core/ConnectionManager.cpp) 继续实现当前 WPF 功能。有关 QML→XAML、QSerialPort→System.IO.Ports 的差异与冻结边界详见 [迁移分析](docs/migration/qt_to_wpf_gap_analysis.md) / [Legacy Qt 冻结策略](docs/migration/legacy_qt_freeze_policy.md)。

计划与历史资料继续保留：

- [MVP 实施计划](mvp_implementation_plan.md) · [Phase1 RX UART 实施方案](Phase1_实施方案_RX_UART.md) · [平台规划](mcu_platform_plan.md)
- [WPF 架构](docs/architecture/wpf_mvp_architecture.md) · [快速开始](docs/quick_start.md) · [模拟器](docs/uart_simulator_guide.md) · [协议 v1](docs/protocol/rforge_uart_debug_protocol_v1.md)
- [开发日志](docs/development_log.md) · [原 README（逐字档案）](docs/history/README.pre-rewrite.md)

这里最大的价值不是「另一个串口助手」，而是可以在无硬件时约定一套明确、可验算的 MCU 数据契约，再逐步把它接到板上。建议先让一个只读、低风险的已知变量与一条固定波形通过，然后才谈高带宽、在线调参和长时间稳定性。
