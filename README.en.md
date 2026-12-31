# RenesasMcuMaster / RenesasForge: turn a UART stream into a useful MCU workbench

[中文版](README.md) · [Quick start](docs/quick_start.md) · [RForge UART v1 protocol](docs/protocol/rforge_uart_debug_protocol_v1.md) · [Simulator guide](docs/uart_simulator_guide.md)

When debugging a motor application, a changing variable often tells you more than another line of `printf`. After the speed reference changes, did the current loop follow? If one sample looks wrong, can you retain it and inspect it back at your desk? A serial console that only prints strings is not quite enough. This project is a Windows-first host application for Renesas RX development: turn incoming bytes into addressable variables and timestamped measurements, display them, request values, and keep a record.

The interesting part: **you need no MCU for the first round of testing**. There is a Python device simulator and an independent regression client. Connect them through a virtual COM pair, learn the protocol behavior, and only then implement the same contract in target firmware. Otherwise it is all too easy to mistake a framing problem for a board problem.

> The active project migrated from a historical Qt/C++ skeleton to WPF/.NET 10. This article describes repository code on `master` and distinguishes recorded historical results, calculations and newly checked software fixtures. It does not claim a hardware benchmark or a board test. This is a UART MVP, not a JTAG/FINE debugger, general-purpose arbitrary memory writer or production control system.

## 1. What is really implemented?

![WPF data pipeline](docs/images/desktop-pipeline.svg)

| Feature | Current implementation | Important boundary |
|---|---|---|
| Connection | Select COM port, 8N1, connect/disconnect, delayed reconnect attempt on error | Open port does not prove a valid frame was received |
| Protocols | RForgeBinary (AA 55 + CRC), VOFA-compatible ASCII CSV lines | CSV is the compatibility subset in this project, not every VOFA+ engine |
| Variable access | Fetch descriptors; read/write selected variables; type and scale conversion | The target must implement access control; never guess real memory addresses |
| Waveform | Multi-channel timestamped data model; select one channel for display and statistics | The current UI does not render sixteen channels concurrently or provide validated FFT |
| Recording | .rfr records, load, variable-speed replay and CSV export | Display, recent RAM history and disk capture are distinct |
| Regression | Python simulated device and separate client; xUnit protocol/Core tests | Existing UI smoke test is not an automated GUI exercise or target test |

## 2. Start with the environment

### Software and entry points

| Component | Source configuration / requirement |
|---|---|
| Desktop app | Windows + .NET SDK 10.x; [App.csproj](src-dotnet/RenesasForge.App/RenesasForge.App.csproj) targets `net10.0-windows`, WPF, WinExe |
| Core / Protocol | `net10.0`; testable libraries |
| Serial | `System.IO.Ports 9.0.0`; [Transport.csproj](src-dotnet/RenesasForge.Transport.Serial/RenesasForge.Transport.Serial.csproj) |
| Graphing | ScottPlot.WPF 5.0.54 package reference; actual active window uses a XAML Canvas and Polyline, so the package is not evidence of a ScottPlot performance result |
| Tests | xUnit 2.9.3, FluentAssertions 6.12.1, Microsoft.NET.Test.Sdk 17.14.1; [UiSmoke](src-dotnet/RenesasForge.Tests.UiSmoke/RenesasForge.Tests.UiSmoke.csproj) uses MSTest 4.0.1 |
| Device simulator | Python 3.10+, pyserial, virtual COM pair (com0com or VSPE Pair, for example) |
| Device side | [rx_minimal](mcu_sdk/rx_minimal/rforge_protocol.h) implements C frame construction and CRC only, not board UART, sampler or command handlers |

From PowerShell:

```powershell
git clone https://github.com/TigerSillion/RenesasMcuMaster.git
cd RenesasMcuMaster
dotnet --version
python --version
python -m pip install pyserial
dotnet build RenesasForge.slnx -c Debug
dotnet test src-dotnet/RenesasForge.Tests.Unit/RenesasForge.Tests.Unit.csproj -c Debug
```

[RenesasForge.slnx](RenesasForge.slnx) contains six projects (App, Core, Protocol, Serial, Unit, UiSmoke). It is the current entry point, not the root CMake file.

### Wiring: two different setups

**First, no equipment:** create a connected virtual pair such as COM8 ↔ COM9, not two isolated connector devices. The simulator owns COM9. Either GUI or tester owns COM8, not both at once. Match baud rate 921600, 8 data bits, no parity, 1 stop bit. The example port numbers are not special.

**Later, a real MCU:** the repository does not specify an RX ordering part, SCI pinout, board schematic, serial clock/register configuration or a target firmware project. Check your actual board documentation: MCU TX goes to adapter RX, MCU RX to adapter TX, with an appropriate common reference or isolated transceiver. Confirm I/O voltage, power/ground, electrical isolation and direction. Do not connect ordinary USB-UART directly to a motor drive's live ground or apply RS232 levels to MCU pins. Start with read-only or synthetic data; enable write commands only when device access limits and state conditions are validated.

### A minimal GUI session

Terminal A:
```powershell
python tools/uart_mcu_sim.py --port COM9 --baud 921600 --protocol rforge --channels 8 --stream-hz 220
```

Terminal B:
```powershell
dotnet run --project src-dotnet/RenesasForge.App
```

1. Select `Refresh`, COM8 / 921600 and preferably explicit **RForgeBinary** for the first test. Click `Connect`, check status, leave streaming off.
2. Click `PING` and look for an ACK in the log, then `GET VAR TABLE`. The simulator defaults to four variables (motor speed, DC bus voltage, temperature, Iq reference), unlike the three local mock descriptors shown at startup.
3. Select one variable and click `Read Sel`. Check address, type, scale and unit; confirm that a response updates the value. `Load Mock` only restores local example descriptors.
4. Set Ch=8, Hz=220, click `SET STREAM` and `STREAM START`. Try WaveCh 0, 3 and 7, watch Frames/Samples/CRC/Oversize/Errors. The UI draws the selected channel.
5. `Start Record`, wait a few seconds, `Stop Record`, `Export CSV`. Disconnect, `Load Record`, `Play`, `Pause`, `Stop`; compare 0.5/1/2/4x speeds. When disconnected the UI can generate a demo trace. Do not mistake that blue trace for device measurements.

The controls are defined in [MainWindow.xaml](src-dotnet/RenesasForge.App/MainWindow.xaml); actual events and routing live in [MainWindow.xaml.cs](src-dotnet/RenesasForge.App/MainWindow.xaml.cs).

## 3. Why thirteen arriving UART bytes may not make one frame

UART is a byte stream. Operating system / driver delivery boundaries are not protocol boundaries.

[SerialTransport](src-dotnet/RenesasForge.Transport.Serial/Impl/SerialTransport.cs) uses SerialPort (read timeout 50 ms, write timeout 250 ms) and raises events. MainWindow reads a chunk sized from BytesAvailable, passes it to [ParserManager](src-dotnet/RenesasForge.Protocol/ParserManager.cs), pops complete frames and explicitly routes ACK, variable table, read response and stream data. On error there is a 1200 ms delayed retry if the port is not open; this is a reconnect attempt, not a guarantee that a single retry always succeeds.

### RForge v1 has ten bytes of envelope overhead

![RForge stream frame example](docs/images/rforge-frame.svg)

[Protocol definition](docs/protocol/rforge_uart_debug_protocol_v1.md); code: [RForgeBinaryParser](src-dotnet/RenesasForge.Protocol/Parsers/RForgeBinaryParser.cs), [CRC16](src-dotnet/RenesasForge.Protocol/Crc16Ccitt.cs), [RX C frame builder](mcu_sdk/rx_minimal/rforge_protocol.c).

| Byte offset | Field | Bytes | Rule |
|---:|---|---:|---|
| 0 | SOF | 2 | AA 55 |
| 2 | Version | 1 | 01 (v1 transmitters) |
| 3 | Cmd | 1 | Command ID |
| 4 | Seq | 2 | uint16, little-endian |
| 6 | Length | 2 | Payload byte count; receiver maximum 1024 |
| 8 | Payload | L | Command-dependent |
| 8+L | CRC16 | 2 | CCITT, poly 0x1021, init 0xFFFF, covers version through payload; low byte first |

For a Python tester PING with seq=1 and no payload:

```text
AA 55 01 01 01 00 00 00 55 97
      └──────────────┘ └───┘
        6 B CRC input   0x9755 (little endian)
```

Simulator ACK example with four payload bytes (outer response sequence belongs to the transmitter; payload also identifies the request):

```text
AA 55 01 02 01 00 04 00  00 01 01 00  68 0D
                        status=0, for_cmd=01, for_seq=1
```

The GUI parser's `_nextSeq` starts at zero; the Python tester starts at one. Do not hardcode the example sequence number.

Receiver steps: find AA55; wait for enough header bytes; if payload length exceeds 1024, discard one leading byte and rescan; retain an incomplete packet; if CRC is bad, discard one leading byte and rescan; queue a good frame. For the ASCII check vector `123456789`, CRC=0x29B1. **Test boundary conditions separately:** if the accumulated buffer is at least ten bytes and contains no complete AA55, current implementations clear the whole buffer. A lone trailing AA can be lost before the next chunk begins with 55. The Python reproduction is described in section 8. Ordinary clean fragmentation tests alone do not prove arbitrary noise recovery.

AutoDetect feeds both binary and CSV parsers, prefers the detected one but can fall back to the other if no frame emerges; ASCII parser treats non-empty lines as frames, so it is not a strict detector. A binary payload can contain newline bytes, so explicitly select RForgeBinary for the initial binary test. Mode changes reset both buffers.

## 4. How does a variable become bytes on the wire?

| Cmd | Purpose | Direction / implementation |
|---|---|---|
| 01 / 02 | PING / ACK | v1 ACK: status:u8 + for_cmd:u8 + for_seq:u16; 0 OK, 1 INVALID_CMD, 2 INVALID_PAYLOAD, 3 BUSY, 4 DENIED; old empty ACK tolerated |
| 03 / 04 | STREAM_START / STOP | Change simulator stream_enabled and ACK |
| 05 | SET_STREAM_CONFIG | `ch:u8,reserved:u8,hz:u16,flags:u16`; GUI sets flags=0, simulator reads channels/rate, not all proposed flags |
| 10 | GET_VAR_TABLE | Binary descriptor table or legacy text response |
| 11 | READ_MEM_BATCH | Request repeated `addr:u32,size:u16`; response `count:u16` then addresses, sizes and raw bytes, or text |
| 12 | WRITE_MEM | Repeated `addr:u32,size:u16,raw[size]` then ACK; simulator also tries old `addr+float32` syntax |
| 20 | STREAM_DATA | 8 B ts_us followed by N tuples of `channel_id:u16,value:f32` |

[VarEngine](src-dotnet/RenesasForge.Core/VarEngine.cs) retains raw data keyed by address. It uses descriptors to decode signed/unsigned 8/16/32-bit integers and float32/64, then applies the scale. MainWindow divides engineering values by scale on write, rounds/clamps integers as implemented (Int8 uses unchecked conversion rather than the other integer clamp branches), packs the raw bytes. GUI reads selected scalar sizes; the descriptor has ArraySize, but this is not a complete array editor.

**Worked software example:** the default simulator speed variable is at 0x20001000, float32, scale=1, unit rpm. After retrieving its table, a read request at seq=4 is:

```text
AA 55 01 11 04 00 06 00  00 10 00 20 04 00  5E 69
                         addr(4)   size(2)
```

On the isolated simulator only, set raw float32 to 42.5 (IEEE754 bits 0x422A0000):

```text
AA 55 01 12 05 00 0A 00  00 10 00 20 04 00 00 00 2A 42  F9 E0
                         addr         size  raw(float)
```

As a separate scaling exercise, UInt16 raw 300 with scale 0.1 shows 30.0. Writing a UI value of 40.0 would encode raw 400=0x0190 (90 01). These are illustrative software values, not a real motor speed or a target RAM address.

Each binary GET_VAR_TABLE item has `addr:u32, type:u8, array_size:u16, scale:f32, unit_len:u8, name_len:u8, unit, name` (13-byte fixed header), with count:u16 at the table beginning. Legacy text example: `g_speed,0x20001000,float32,1.0,rpm`. Text READ_MEM response encodes values as float32 internally, so prefer binary for exact integer/double types.

The Python [simulator](tools/uart_mcu_sim.py) uses text table/read formats by default and generates changing mock physical values. Switch to binary:
```powershell
python tools/uart_mcu_sim.py --port COM9 --baud 921600 --protocol rforge --var-table-format binary --readmem-format binary
```

Import a local Renesas MAP table:
```powershell
python tools/uart_mcu_sim.py --port COM9 --baud 921600 --protocol rforge --map-file "C:\path\to\project.map" --map-prefix "g_,motor_,ctrl_"
```

The parser reads CP932, matches global symbols marked `data ,g`, filters default g_/com_/gui_ prefixes and minimum address 0x1000, limits to 48 variables by default, skips table/vect names, and guesses types such as u1/u2/u4, s1/s2/s4/f8 and units from names. This populates simulated variables, does not read real target memory, and is not a general DWARF/MAP debugger. Actual device code must enforce address and write permissions.

## 5. What happens between a received frame and the trace?

[StreamFrameCodec](src-dotnet/RenesasForge.Core/StreamFrameCodec.cs) recognizes a binary payload of at least fourteen bytes whose length minus eight divides by six. It can also decode ASCII CSV into sequential channel IDs (invalid fields are skipped, so column IDs can compress); the text timestamp uses PC UTC milliseconds ×1000 or the supplied replay fallback. Keep five different quantities apart:

- Binary `timestamp_us` comes from the transmitter. The simulator uses Unix time; actual MCU timing convention must be defined by firmware.
- [DataEngine](src-dotnet/RenesasForge.Core/DataEngine.cs) retains the most recent 4096 **frames**, not 4096 channel values. Each frame can contain several channels.
- WaveCh picks a single displayed channel. A missing channel is skipped, except that channel 0 falls back to the first item of a non-empty frame. There are 900 display points; a 40 ms DispatcherTimer drains the queue, shifts samples and repaints (nominal 25 updates/sec). Current plot X values are evenly spaced, and displayed Y input clamps to ±1.2; it is not a calibrated timestamp axis.
- The selected channel's mean, peak-to-peak and frequency are calculated once per second over up to 2000 recent frames. Frequency counts non-positive to positive crossings: `(count-1)*1e6/(last_us-first_us)`. A DC bias or inadequate sample rate can produce an unreliable or zero result.
- Frames counts popped protocol frames (including ACKs). Samples counts enqueued display samples (including demo). Neither is an ADC sampling rate.

Take the unit test's timestamp=123456 us, ch0=1.25, ch3=-2.5. A complete hypothetical wire fixture with seq=42 is:

```text
AA 55 01 20 2A 00 14 00
40 E2 01 00 00 00 00 00
00 00 00 00 A0 3F
03 00 00 00 20 C0
BA 61
```

The first line says payload length=20; the next eight bytes are the shared timestamp; two records of six bytes follow. CRC=0x61BA, 30 bytes total. Decode the floating values, select WaveCh=3, and look for -2.5 (current graph range clips the drawn amplitude, not the stored raw value).

## 6. Does 921600 baud really provide enough bandwidth?

![UART budget and record layout](docs/images/record-throughput.svg)

Assume 8N1 (ten wire bits per byte) and no protocol/idle overhead beyond framing. RForge stream packets contain 10 B envelope + 8 B timestamp + 6N B for N channels, or 18+6N bytes/frame.

| Channels | Frame rate | Packet | Wire budget | Share of 921600 baud |
|---:|---:|---:|---:|---:|
| 8 | 220 Hz | 66 B | 145200 bit/s | 15.76% |
| 16 | 400 Hz | 114 B | 456000 bit/s | 49.48% |
| 16 | 1000 Hz (budget example) | 114 B | 1140000 bit/s | 123.70%, cannot fit |

Eight channels ×220 gives 1760 channel values/sec. This fits the ideal line budget but does not account for adapter buffering, the operating system, commands, write timeouts, CRC errors or UI scheduling. At an actual 220 frames/s with one continuous selected channel, 900 samples span roughly 4.09 s (not an actual calibrated X axis); 4096 recent frames span roughly 18.62 s. The [WPF architecture document](docs/architecture/wpf_mvp_architecture.md) describes 16 channels/60 FPS, 2 Mbps and 8-hour operation as performance goals/baselines, not current measured results.

## 7. Why recording is better than a screenshot

[RecordEngine](src-dotnet/RenesasForge.Core/RecordEngine.cs) captures an RFR1 file. For decoded streaming data, the active application writes the original payload and its timestamp, not rendered/clipped points. File magic is four ASCII bytes RFR1. Each chunk contains startTs:u64, endTs:u64, payloadLen:i32, then the packed bytes (little-endian on Windows). A SemaphoreSlim serializes writes; flush after 32 chunks and at close. Read validates magic, limits chunk length to 4 MiB, stops on a truncated chunk.

At ideal 8ch/220 Hz, payload=56 B, a chunk is 20+56=76 B, about 16720 B/s, and 1320 frames over six seconds use about 100324 B including the magic. This is not a measured disk benchmark. CSV header is `timestamp_us,channel_id,value`; one row per channel per frame. Export prefers the most recently recorded/loaded file, otherwise uses recent 4096-frame memory history. Stop recording before exporting; retain the original .rfr. LoadRecord sorts by timestamp and schedules replay according to elapsed wall-clock × replay speed. It calls the same display callback without refilling DataEngine, so the live statistics are not necessarily replay statistics. Separate stale display values from a fresh session.

## 8. Regression: expect more than a single good-looking trace

Close the GUI first (one owner of COM8); leave the simulator running without auto-stream:

```powershell
python tools/uart_e2e_tester.py --port COM8 --baud 921600 --duration 6 --out build/e2e_report.json
```

The [tester](tools/uart_e2e_tester.py) exercises PING; configures 8ch/220Hz; reads the variable table and first variable; writes 42.5 and reads it back; starts stream, captures data and stops stream. It passes when all steps are ok and more than 20 structurally valid STREAM_DATA frames arrive during the sample window. **This client writes a variable: use only a local simulator or specifically authorized safe test target, never an unknown powered system.** The [development log](docs/development_log.md) reports a prior COM8↔COM9 virtual serial run on 2026-02-15: ok=true, 688 frames in six seconds, eight channels. This is historical software evidence, not proof that all 1320 requested frames arrived, and not a new physical-board test.

For this documentation revision, the original Python helpers and command methods were executed against an in-memory serial writer substitute (no physical COM port); Python's standard binascii independently checked CRC.

| Fixture | Result |
|---|---|
| Standard `123456789` CRC | 0x29B1 |
| Seven packet fixtures: PING, ACK, STREAM_DATA, config, read, write, read response | Both Python builders agree; all byte split positions decode |
| 500 deterministic random payloads sampled in the 0..1024-byte length range | Both Python builders/decoders and independent CRC agree |
| Sixteen single-bit tail CRC errors and length 1025 packet | Both parsers discard the error and recover the following good frame |
| Nine noise bytes plus lone AA, then remainder | Buffer-clear split-SOF loss reproduced; add future regression |
| Simulator handler + tester decoder in-memory loop | Ping/config/table/read/write/verify/start/stop; eight-channel 56-byte stream and 42.5 readback correct; tick_vars overwrote the simulated value as expected |

The repository has ten xUnit [ParserAndCoreTests](src-dotnet/RenesasForge.Tests.Unit/ParserAndCoreTests.cs) covering normal packet, bad CRC recovery, half-packet, two auto-detection modes, text variable table/memory read, binary stream, CSV timestamp fallback, record chunks, and load/export. The [UI smoke test](src-dotnet/RenesasForge.Tests.UiSmoke/Test1.cs) is only Assert.IsTrue(true), not a window automation test. The documentation review environment had no .NET SDK or pyserial, so no new dotnet build/test, actual GUI, physical or virtual serial-port run is claimed. The helper tests above do not replace these.

### Stress, not just a happy path

```powershell
python tools/uart_mcu_sim.py --port COM9 --baud 921600 --protocol rforge --channels 16 --stream-hz 400 --auto-stream --drop-rate 0.02 --crc-error-rate 0.01
```

Connect the GUI and watch CRC/Oversize and frames. For automated command handshake, disable auto-stream first to avoid heavy stream traffic competing with replies. Reduce --stream-hz or --channels to isolate congestion; the simulator counts write timeouts instead of crashing, which does not prove zero losses.

VOFA text-only test:
```powershell
python tools/uart_mcu_sim.py --port COM9 --baud 921600 --protocol vofa --channels 8 --stream-hz 150 --auto-stream
```

Select VofaCompatible explicitly and view ASCII data. This mode has no equivalent RForge ACK/variable command semantics.

### What remains before relying on this tool on hardware?

1. **Correlate sequences.** Tester `ack_ok` checks status and for_cmd, not expected for_seq; short ACKs take a legacy path and GUI logs ACK. Test stale/duplicate/out-of-order ACK, timeout, split frames and reconnect.
2. **Parser edges.** The binary transmitter sets ver=1, but current C# receive code does not separately validate version. Payload limits focus on receive, so split large batch requests. Test AutoDetect with real binary and the trailing-AA buffer case.
3. **Confirm writing.** Simulated dynamic variables are recalculated by tick_vars and may overwrite 42.5; unknown writes can still return OK. Use a designated static test variable and target-side type/range/address/state permission check. ACK is not lasting verification.
4. **Configuration effect.** stream_worker saves period=1/stream_hz before its loop; SET_STREAM_CONFIG changes stream_hz, not necessarily that thread's saved period. Measure delivered rate when configuring a new setting.
5. **UI threading and capture.** Current event callbacks access UI state, use synchronous Dispatcher work, perform asynchronous record appends without waiting and shift the display once per sample. Benchmark real thread/queue/close behavior before calling it a high-throughput scope. Historical 688/6s ≈114.7 frames/s is an observation, not an established cause.

## 9. Where to walk through the source

| Question | Entry |
|---|---|
| WPF startup and layout | [App](src-dotnet/RenesasForge.App/App.xaml), [MainWindow.xaml](src-dotnet/RenesasForge.App/MainWindow.xaml), [MainWindow.xaml.cs](src-dotnet/RenesasForge.App/MainWindow.xaml.cs) |
| Transport and config | [ITransport](src-dotnet/RenesasForge.Core/Abstractions/ITransport.cs), [Contracts](src-dotnet/RenesasForge.Core/Models/Contracts.cs), [SerialTransport](src-dotnet/RenesasForge.Transport.Serial/Impl/SerialTransport.cs) |
| Binary and text demultiplexing | [ParserManager](src-dotnet/RenesasForge.Protocol/ParserManager.cs), [RForgeBinaryParser](src-dotnet/RenesasForge.Protocol/Parsers/RForgeBinaryParser.cs), [VofaCompatibleParser](src-dotnet/RenesasForge.Protocol/Parsers/VofaCompatibleParser.cs), [Enums](src-dotnet/RenesasForge.Core/Models/Enums.cs) |
| Variables, waveform, recordings | [VarEngine](src-dotnet/RenesasForge.Core/VarEngine.cs), [DataEngine](src-dotnet/RenesasForge.Core/DataEngine.cs), [StreamFrameCodec](src-dotnet/RenesasForge.Core/StreamFrameCodec.cs), [RecordEngine](src-dotnet/RenesasForge.Core/RecordEngine.cs) |
| Simulator to RX firmware | [C API](mcu_sdk/rx_minimal/rforge_protocol.h), [C implementation](mcu_sdk/rx_minimal/rforge_protocol.c), [simulator](tools/uart_mcu_sim.py), [tester](tools/uart_e2e_tester.py) |

Qt is historical: [CMakeLists](CMakeLists.txt) requires CMake≥3.21, C++20 and Qt6≥6.5 (Core/Gui/Qml/Quick/SerialPort/Test, optional GTest). [main.cpp](src/app/main.cpp) connects a ConnectionManager and DataEngine with QObject signals/slots; [QML](src/ui/qml/Main.qml) contains a placeholder waveform panel. Do not extend old [ConnectionManager.cpp](src/core/ConnectionManager.cpp) for current WPF functions. See [Qt-to-WPF gap analysis](docs/migration/qt_to_wpf_gap_analysis.md) and [legacy Qt freeze policy](docs/migration/legacy_qt_freeze_policy.md) for QML→XAML and QSerialPort→System.IO.Ports migration.

Existing plans are kept:

- [MVP implementation plan](mvp_implementation_plan.md) · [Phase 1 RX UART plan](Phase1_实施方案_RX_UART.md) · [Platform plan](mcu_platform_plan.md)
- [WPF architecture](docs/architecture/wpf_mvp_architecture.md) · [Quick start](docs/quick_start.md) · [Simulator guide](docs/uart_simulator_guide.md) · [Protocol v1](docs/protocol/rforge_uart_debug_protocol_v1.md)
- [Development log](docs/development_log.md) · [Original README (byte-identical archive)](docs/history/README.pre-rewrite.md)

The point is not merely another serial console. A clear, testable MCU data contract can be decided without hardware and gradually brought onto the board. First make one safe read-only known variable and a deterministic waveform recover correctly; then pursue high throughput, parameter tuning, and long-duration stability.
