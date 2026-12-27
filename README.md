<p align="center">
  <img src="logo.png" width="110" alt="PyQt UI Designer">
  <h1 align="center">PyQt UI Designer</h1>
  <p align="center">A Python visual HMI designer for hardware engineers · built on <a href="https://github.com/zhiyiYo/PyQt-Fluent-Widgets">PyQt-Fluent-Widgets</a></p>
  <p align="center">English · <a href="README_zh.md">简体中文</a> · <a href="https://hmi.modusignal.cn/#python">Website</a> · <a href="https://hmi.modusignal.cn/guide/">User guide</a> · <a href="https://github.com/txp666/PyQt-UI-Designer/releases/latest">Download</a></p>
</p>

> [!IMPORTANT]
> **PyQt UI Designer is no longer maintained.** Version 0.7.0 was the final release. The source code and documentation remain available for existing projects. There will be no further updates or bug fixes.
>
> For new projects, see [FluentHMI Studio](https://github.com/txp666/FluentHMI-Studio). If you’re moving an existing project, open a copy of the `.uidp` file and check its widgets and communication settings before switching.

PyQt UI Designer is the Python/PyQt5 visual HMI designer in the [modusignal](https://github.com/txp666/modusignal) tool family. Drag widgets onto a canvas, configure their properties and bind serial, TCP, UDP, MQTT or classic S7comm data, then export **editable Python source** and package a standalone Windows or macOS app with Nuitka. It shares the `.uidp` format with [FluentHMI Studio](https://github.com/txp666/FluentHMI-Studio) and the supported Custom Device features in modusignal.

> **Language**: choose English or Simplified Chinese in Settings → Language.

## Demo video

<a href="https://www.bilibili.com/video/BV13KHG6VEvL"><img src="images/video-cover.jpg" width="720" alt="PyQt UI Designer demo video"></a>

Click the image to watch it on Bilibili (narrated in Chinese). The video walks through the whole workflow, from drag-and-drop design, data binding and live preview to export and packaging; every shot is a screen recording of the software itself.

## Screenshots

### Designer

Drag widgets onto the canvas, and edit their properties and data bindings on the right:

<picture><source media="(prefers-color-scheme: dark)" srcset="images/designer-en-dark.jpg"><img src="images/designer-en-light.jpg" alt="Designer"></picture>

### Live preview

The same project runs live once it is connected to a device (the data in the screenshot comes from a simulated MQTT device):

<picture><source media="(prefers-color-scheme: dark)" srcset="images/preview-en-dark.jpg"><img src="images/preview-en-light.jpg" alt="Live preview"></picture>

## C++ version: FluentHMI Studio

[FluentHMI Studio](https://github.com/txp666/FluentHMI-Studio) is the native C++/Qt 6 counterpart, built on [FluentQtWidgets](https://github.com/txp666/FluentQtWidgets). The two designers exchange `.uidp` projects within their supported widget and protocol features; Studio also has native CAN support that this Python designer does not provide.

| Workflow | PyQt UI Designer | FluentHMI Studio |
| --- | --- | --- |
| Export | Generates editable Python source; Nuitka can package it as an executable app | Copies a prebuilt runtime and adds the project and its assets; no Python or compiler is needed to export |
| Preview | Runs inside the designer; standalone code is generated for export | Uses the same runtime for preview and exported apps |
| Further development | Edit the exported Python project | Develop against the C++ repository; C++ source-project export is on its roadmap |

Studio includes the live chart cursor and CSV/JSON history save/load. For platform packaging, feature scope and recorded measurements, see [Compared with the Python version](https://github.com/txp666/FluentHMI-Studio/blob/main/README.md#compared-with-the-python-version).

## Quick start

### Download and run

Download the archive for your platform from [Releases](https://github.com/txp666/PyQt-UI-Designer/releases/latest) or the [website](https://hmi.modusignal.cn/#download-py). The archives include Python and Qt, so there is nothing else to install.

| Platform | File | How to run |
| --- | --- | --- |
| Windows 10/11 | `PyQt-UI-Designer-vX.Y.Z-windows-x64.zip` | Unzip and run `main.exe` |
| macOS (Apple Silicon) | `PyQt-UI-Designer-vX.Y.Z-macos-arm64.zip` | Unzip and open the `.app` |
| macOS (Intel) | `PyQt-UI-Designer-vX.Y.Z-macos-x64.zip` | Unzip and open the `.app` |

Each archive comes with a `.sha256` checksum file. The packages are not code-signed, so the system may block them the first time you open them; see the [FAQ](#faq) for what to do.

### Try it without hardware

The [demo](demo/README.md) in this repository contains an editable `.uidp` project, the complete code the designer exported from it, and a simulated serial device. After installing the dependencies as described in [Run from source](#run-from-source), run this from the repository root:

```bash
python demo/simulate.py
```

Choose the `DEMO` port and connect to see temperature and pressure readings, a two-channel live chart, the running status and command sending. To connect a real device, run `python demo/main.py`. The whole `demo` folder can also be copied out of the repository and run on its own.

### Run from source

Requirements: Python 3.10+, Windows 10/11 or macOS (Apple Silicon / Intel).

Windows:

```bash
git clone https://github.com/txp666/PyQt-UI-Designer.git
cd PyQt-UI-Designer
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python main.py
```

macOS:

```bash
git clone https://github.com/txp666/PyQt-UI-Designer.git
cd PyQt-UI-Designer
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python main.py
```

To use S7 from source, initialize the Snap7 submodule and build its platform library with `python scripts/build_snap7.py`; this requires CMake, Ninja and a C++ compiler. See [S7 dependency setup](docs/s7.md#build-the-native-dependency). Packaged builds include the native library.

On Apple Silicon use a native arm64 Python; on an Intel Mac use an x86_64 Python. The requirements file already has the conditions that pick a Qt 5 runtime with Apple Silicon support, so don't pin an older Qt that only has Intel packages.

## Features

### Visual design

- Drag-and-drop UI design, what you see is what you get
- Grid snapping and alignment helpers (align left / right / top / bottom, distribute horizontally / vertically)
- Any canvas size, with zoom
- Dark and light themes, Mica effect on Windows 11
- English and Simplified Chinese interface: Language on the Settings page follows the system or is set to 简体中文 or English, and takes effect after a restart
- Projects saved and loaded as `.uidp` files

### Widget library

| Category | Widgets |
| --- | --- |
| **Basic** | Button, label, line edit, combo box, switch, slider, spin box |
| **Layout** | Horizontal layout, vertical layout, flex layout, group box, tab widget, separator, card container |
| **Display** | LED indicator, numeric display, progress bar, progress ring, image |
| **Charts** | Live chart (multiple channels, cursor, data save / load), gauge, data table |
| **Communication** | Serial config card, TCP config card, UDP config card, MQTT config card, send card, receive card, log box |
| **Industrial instruments** | 12 instruments including pressure, flow, temperature, level and electrical meters |
| **Industrial equipment** | 25 devices including pumps, tanks, directional valves, conveyors, drives and stack lights |
| **Automotive electronics** | 13 controls including vehicle and BMS cell feedback |
| **Electronics DIY** | 14 controls including rotary encoders and DC supplies |
| **Embedded systems** | 14 controls including shared-profile status words and sample-order digital timing charts |

[Pump station and feedback replay projects](examples/industrial)

### Receiving and binding data

- **Serial ports**: scans ports automatically; baud rate, data bits, parity, stop bits and flow control are configurable
- **TCP client / server**: connect to a device as a client, or listen on a port and let devices connect in; the server accepts several devices at once and frames each connection separately
- **UDP**: bind a local port and send commands to a remote host and port, or, with no remote, reply to the last sender; each datagram is one frame, each sender is framed separately, and a broadcast address broadcasts
- **MQTT subscribe / publish**: connect to a broker and subscribe to one or more topics (with `+` and `#` wildcards) to receive data, and publish commands to a chosen topic; supports username and password, QoS 0/1/2 and TLS
- All four links share the same parser modes, data bindings, charts, tables and logs, and commands go to every connected link
- Every link card has a link of its own, so a project can hold several cards of one kind, each connected on its own: two serial ports, say, a TCP server next to a TCP client, or two MQTT brokers
- **Key-value matching**: parses `key1=value1,key2=value2`, top-level JSON fields, or CSV (channels are named `ch0`, `ch1`… automatically)
- **JSON path**: parses JSON data, including nested paths
- **HEX byte extraction**: extracts data from binary frames by offset, with several data types
- **Modbus RTU**: full register parsing with several data types, byte orders and function code filtering; the CRC is checked on both normal and exception responses
- **Modbus TCP**: frames by the MBAP header and outputs exactly the same dictionary as RTU, so the same binding settings work for both
- **Modbus ASCII**: frames by `:` and `\r\n` and checks the LRC, with the same output as RTU; Modbus commands are framed as ASCII on a `modbus_ascii` link
- **Binding by register address**: read requests sent from here are remembered, so the registers in a response are also named by address (holding register 100 is `hr100`) and a binding can pick a register table and an address; polling several address blocks of a PLC doesn't mix them up
- Serial, TCP, UDP and MQTT all offer five parser modes (line text, binary HEX frame, Modbus RTU, Modbus TCP, Modbus ASCII) and can detect the format of a line protocol automatically; binary HEX frames are framed by header and footer, length field, checksum, fixed length or idle gap, set for the project or for each link card

- **Classic S7comm**: typed absolute DB/M/I/Q reads and targeted writes through an S7 connection card, including native single-bit BOOL writes. Preview, source export and Nuitka use the same backend. See [S7 setup and example](docs/s7.md); use [FluentPLC Simulator](https://github.com/txp666/FluentPLC-Simulator) for local PLC simulation.

Follow the [S7 video tutorial](https://hmi.modusignal.cn/tutorials/12-s7-plc/?lang=en) with the [English walkthrough](docs/tutorials/13-s7-plc.en.md) and [bilingual example projects](examples/tutorials/README.md#13-s7-plc-联调). This lesson is aligned with desktop HMI 0.7.0, Simulator 0.1.1 and UIDP 1.1. The Bilibili video has Chinese narration and captions; the walkthrough and example projects are available in Chinese and English.

### Sending commands

- **Text mode**: optional line ending
- **HEX mode**: frame header and trailer, and packing values by data type
- **Modbus mode**: builds frames automatically and can poll; the frame format is chosen per link: links whose parser mode is `modbus_tcp` send MBAP frames, `modbus_ascii` links send ASCII frames, the others send RTU frames with a CRC. FC16 write multiple registers writes int16, 32-bit integers and float32 values by data type
- **Automatic Modbus polling**: pick a Modbus parser on the link card and bind widgets to register addresses, and they are read automatically: once the link connects, neighbouring addresses are merged into read blocks and the widgets on screen are read at each binding's own period; control writes go out between two reads instead of colliding with them. The polling parameters (default period, reply timeout, default slave) are set on the link card, whose status line shows the polling state (missing replies, the exception codes a device returns)
- **Modbus RTU / TCP slave**: set a serial, TCP or UDP card's Modbus role to 从站 (slave) and it answers an external master from the coil, discrete input, holding register and input register areas you set (01–06, 0F, 10); bound widgets show the data table, and switches, sliders, Modbus write commands and the slave register table write into it, while the log box records every request and reply
- **Command templates**: insert a widget's current value with the `{value}` placeholder

### Export and packaging

- Exported applications scale the complete canvas to fit the window, including controls, text and charts, with centered margins when the aspect ratio differs. Canvas size and widget coordinates remain the design reference, so existing projects need no changes. Export older applications again to include this behavior.
- One-click export to a standalone Python project (`main.py`, `ui.py`, `comm_hub.py`, `serial_handler.py`, `tcp_handler.py`, `mqtt_handler.py`, `data_binding.py`, `theme_support.py`, `i18n.py`)
- Built-in one-click packaging with Nuitka, showing the compiler output live; when it finishes it cleans up the build cache, renames the output and zips it
- A custom app name, used for the window title and the packaged output

### Let AI write the project

A `.uidp` file is JSON. Give Claude, Codex or another AI your requirements together with this link, and it can write the project file directly:

```text
https://raw.githubusercontent.com/txp666/PyQt-UI-Designer/main/docs/uidp-format.md
```

The [Python .uidp entry](docs/uidp-format.md) links the shared format, task-specific rules and reusable templates, then lists Python checks, export steps and local tutorial projects. Exact Python widget properties live in the generated [widget reference](docs/uidp-widgets.md). Check a project with `python tools/check_uidp.py project.uidp`, then open, preview and export it in the designer.

### Open projects in the browser

[The Custom device page on modusignal.cn](https://modusignal.cn/#custom) opens, edits and runs the same `.uidp` with nothing to install: serial cards use the browser's serial support (Chrome, Edge), MQTT cards connect to the broker's WebSocket address and TCP cards connect over WebSocket. UDP, the image widget and the Modbus slave role work only in the designer, and code export and packaging are done there too.

## Supported protocols

| Protocol | Status | Notes |
| --- | --- | --- |
| **Classic S7comm** | ✅ Supported | S7-300/400; PUT/GET and non-optimized DB access on S7-1200/1500. Absolute BOOL/BYTE/SINT/WORD/INT/DWORD/DINT/REAL; [native dependency and example](docs/s7.md) |
| **Serial** | ✅ Supported | RS-232/485/TTL, with line text, HEX frame and Modbus RTU parsing |
| **TCP Client/Server** | ✅ Supported | TCP client or server; the server accepts several devices. Same parser modes as serial, plus Modbus TCP (MBAP): with `modbus_tcp` selected, Modbus commands are framed as MBAP automatically |
| **MQTT** | ✅ Supported | Subscribe / publish, with wildcard topics, username and password, QoS 0/1/2 and TLS; each message is parsed as one frame, and a payload that is just a number can be bound by its topic name |
| **UDP** | ✅ Supported | Local port and remote host / port; with no remote, replies go to the last sender. Each datagram is one frame, each sender is framed separately; Modbus TCP over UDP, RTU and ASCII too, as master or slave; broadcast by entering a broadcast address |

The raw communication layer is modular: serial/TCP/UDP/MQTT implement the same set of signals, and `CommHub` gathers them for bindings, charts, tables and logs, which makes it easy to add more protocols. PRs are welcome. See [docs/protocol.md](docs/protocol.md#六传输链路串口tcpmqtt) for details of each link.

## How to use it

The full illustrated guide is on the [website](https://hmi.modusignal.cn/guide/), and the protocol formats are in [docs/protocol.md](docs/protocol.md). The interface is in Chinese, so the names of buttons and fields below are followed by their Chinese labels.

1. **Design the UI**: drag widgets from the widget panel on the left onto the canvas, and set their properties in the property editor on the right.
2. **Bind data**: select a display widget (numeric display, LED, progress bar and so on) and set its binding key (绑定键, the field name in the device's data) and parse mode (解析模式: key-value matching, JSON path, HEX byte extraction or Modbus).
3. **Configure commands**: select an interactive widget (button, switch, slider and so on) and set the send mode (text, HEX, JSON or Modbus), the command, and optionally a `{value}` command template.
4. **Preview**: switch to the Preview page (预览运行) and click Run preview (运行预览), then connect to the device with a serial, TCP, UDP or MQTT config card to test it live.
5. **Export and package**: the shortcut for exporting code is `Ctrl+Shift+E` on Windows and `⌘⇧E` on a Mac, or click Export code (导出代码) in the navigation bar. On the Preview page, click Package (一键打包) and choose a folder; it exports, compiles with Nuitka and zips the result automatically. Packaging needs a C/C++ compiler on the machine: the Xcode Command Line Tools on macOS, and on Windows a compiler that Nuitka supports (MSVC for Python 3.13+).

<details>
<summary><b>Data parsing rules</b></summary>

Line text ends with the line terminator (LF `\n` by default, CRLF works too; the frame format can change it to `;` and so on), and JSON is split where its brackets close, without a terminator. A partial packet waits for the next bytes, and several frames in one batch are all processed in order. An escaped `\n` inside a JSON string stays part of the content. The CRC is checked on both normal and exception Modbus responses, and a corrupted frame doesn't update any widget.

Sliders, spin boxes, progress bars, progress rings and gauges ignore data that can't be converted: integer widgets reject values outside Qt's integer range, and gauges reject NaN and Infinity, while the other bindings in the same frame keep updating. Switches accept explicit boolean text and numbers, and unknown text leaves their state unchanged; an LED's custom on and off values take precedence. The preview and standalone exports follow the same rules, and odd-length hex text in a HEX frame header or trailer gets a leading zero.

The default parser mode (默认解析模式) of the serial, TCP, UDP and MQTT config cards can be `line`, `hex`, `modbus`, `modbus_tcp`, `modbus_ascii` or project settings (项目设置). Project settings uses `serial.parser` / `parserConfig` from the `.uidp`, which defaults to line text, and the four links share this one frame format configuration. Data bits, parity, stop bits, flow control and the parser mode use the same implementation in the preview and in exported programs. Switching to another parser mode uses that mode's configuration, and choosing project settings brings back the project's.

The TCP server frames each connected device separately, and commands are written to every connected device. UDP treats each datagram as one frame, framed separately per sender, and sends each command as one datagram. MQTT treats each message as one frame: in line text mode, payloads without a trailing line terminator are parsed too; a payload that is a single plain number is also given a second time with the topic name as its key, so you can bind to the topic name directly; HEX frames buffer partial packets per topic. When several links are connected at once, commands go to every connected link.

</details>

<details>
<summary><b>Live chart and history</b></summary>

The live chart redraws in batches about every 33 ms, and its display buffer holds up to 10,000 points per channel. Every sample is also written to a temporary file, so Save (保存) exports the full history as CSV or JSON, including what no longer fits in the display buffer. Clearing the chart, stopping the preview or closing the widget releases the temporary record, so save the data you want to keep first. CSV is recommended for large files; loading CSV and exporting history are both streamed.

Loading a history file keeps the current acquisition bindings, parser mode and which curves are shown or hidden (click a curve's line in the chart legend to switch). A chart that is already configured requires the file's channel names and count to match, though unique names may come in any order; if they don't match, it reports an error and keeps its data. A blank default chart that hasn't been configured can still import new channels.

An invalid value doesn't interrupt the other chart channels in the same frame, and isn't written to the history. History files containing non-finite or invalid values are rejected, and the current data stays as it was. When channel names are unique, JSON still uses an object that maps names to sample arrays; channels with duplicate names use an ordered array of `name` / `values` entries so that duplicate keys don't lose data, and the old format can still be read.

</details>

<details>
<summary><b>Preview, commands and project editing</b></summary>

Switches, sliders and spin boxes can be updated from received data. Updates from the device don't send commands, while user actions still send as configured. When you disconnect and reconnect quickly, data and errors queued from the old connection are ignored.

Changing the design, opening another project or creating a new one stops the old preview and disconnects; running it again uses the current design, so old commands are never sent. Stopping the preview releases the widgets along with their timers and signal connections, so it can be started and stopped repeatedly.

A Modbus button only uses the protocol settings currently visible, and an invalid address, quantity or value isn't sent. HEX content, frame headers and trailers and binary values use the same encoding rules in the preview and in exports. A failed or short write is reported by the link as a send failure. When a link parses `modbus` / `modbus_tcp` / `modbus_ascii`, a Modbus command waits in the link's request queue for the device's reply or the timeout before the next one goes out. In both the preview and exports, a Modbus switch can write a coil (default, FC05) or a holding register (FC06: ON writes 1, OFF writes 0). Bind its state to a holding register. In the switch properties, choose an ON condition: Nonzero is ON (default), or Equals comparison value and enter the value.

New, Open and Quit offer Save / Don't Save / Cancel (保存 / 不保存 / 取消). Cancelling the save, or a failed save, stops the switch. Projects are validated before saving and loading, and a failure keeps the current canvas and the existing file. Saving replaces the file atomically through a temporary file in the same folder, so an interrupted write can't corrupt the original. Resizing respects each widget's minimum width and height, and each tab page keeps its own layout and child widget positions.

A tab name is applied when you leave the edit box, or when you save, preview or export, so a half-typed name doesn't change which page a widget belongs to. When the number of pages is reduced, widgets on the removed pages move to the last page; an empty name keeps one default page. Aligning across containers uses canvas coordinates, and children of automatic layouts stay managed by their layout.

</details>

<details>
<summary><b>Export details and themes</b></summary>

Exports keep a button's disabled state, a line edit's default text and read-only state, and a combo box's default item. Custom properties of the send, receive, table, log and Modbus widgets and of the serial / TCP / UDP / MQTT config cards carry over to the exported program. Tables and logs receive data from all links automatically, and text such as `<` and `>` in the receive area is shown as it is.

Exports and packages inherit the theme (light, dark or follow system), theme color and language currently set on the Settings page, so the standalone program starts looking like the designer's preview; with the language set to follow the system, the standalone program follows the system language of the computer it runs on. Follow system updates when the standalone program starts and when the system appearance changes. Switching themes updates the design canvas, the running preview, native Qt widgets and chart colors together, and keeps widget values, chart history, check states and custom font sizes and colors; the receive and log terminals keep a dark background so that existing colored messages stay readable.

Local files used by image widgets are copied to `assets/` in the export folder, so they still load after the whole project is moved. Relative image paths are resolved against the folder of the saved project, or the current working directory for an unsaved one. If an image file doesn't exist or can't be read, export reports an error.

Widget IDs in imported projects may contain spaces, quotes and Chinese characters, and export keeps them as dictionary keys. Files are written to the target folder only after code generation and the syntax check have finished, so a configuration error never overwrites existing exported files.

</details>

<details>
<summary><b>macOS tips</b></summary>

- New, Open and Save are `⌘N`, `⌘O` and `⌘S`.
- Select a widget on the canvas and press `Delete (⌫)` to delete it; `Fn+Delete` works too.
- Scroll with two fingers on the trackpad to pan the canvas, and hold `⌘` while scrolling to zoom.
- Serial ports usually appear as `/dev/cu.usbserial-*` or `/dev/cu.usbmodem*`, and the device path's case is kept. Install USB-to-serial drivers as the chip vendor requires.
- Open output folder (打开输出目录) uses Finder; the Mica effect is only available on Windows 11.
- When running from source, one-click packaging prefers the current virtual environment. One-click packaging in the standalone `.app` still needs Python and build tools installed separately; you can activate a virtual environment with this project's dependencies in Terminal and start the app from there.
- If the Python it finds is missing the packaging dependencies, it creates `.build-venv` in the export folder and installs them there, which works with Homebrew's protection of its system Python; later packaging can reuse that environment.

</details>

## FAQ

**Windows says "Windows protected your PC"**: the exe has no digital signature (code-signing certificates cost money); it is not a virus. Click "More info" → "Run anyway".

**macOS says the developer can't be verified**: the `.app` isn't signed with an Apple Developer ID or notarized. After it's blocked the first time, go to System Settings → Privacy & Security and click "Open Anyway".

For more questions (no serial port found, widgets not updating, saving chart data and so on), see the [FAQ on the website](https://hmi.modusignal.cn/guide/#faq).

## Development

### Running the tests

```bash
python -m unittest discover -s tests -v
python tests/smoke_gui.py
```

The second one needs a working desktop session: it opens the designer and an exported test program, then quits by itself. The frameless window on macOS relies on Cocoa, so the Qt `offscreen` plugin can't stand in for checking the native window.

### Packaging the designer itself

```bash
python deploy.py
```

Before packaging on macOS for the first time, install the build tools:

```bash
xcode-select --install
source .venv/bin/activate
python deploy.py
open "build/PyQt UI Designer.app"
```

The output is `build/PyQt UI Designer.app` and a zip of the same name; on Windows it is `build/PyQt UI Designer/main.exe` and a zip of the same name. Both include Python, Qt and the icon resources, so they run without Python installed. Packaging builds for the architecture of the local Python, and building the Mac app on Windows isn't supported. The minimum macOS version depends on the Python, Qt and build tools used for the build; check the Nuitka build log.

The `.app` is zipped with macOS `ditto`, which keeps executable permissions and framework symlinks. The default build isn't signed with an Apple Developer ID or notarized; do that separately before distributing it.

### Releasing a new version

Bring the version in `app/common/metadata.py` and `docs/release-notes/vX.Y.Z.md` in line, commit, then push the matching `vX.Y.Z` tag. GitHub Actions builds for all three platforms, verifies the archive checksums and that the unpacked apps start, and only publishes the GitHub Release when everything passes.

### Project structure

```
PyQt-UI-Designer/
├── main.py              # Entry point
├── deploy.py            # Packages the designer itself (Nuitka)
├── requirements.txt     # Dependencies
├── app/
│   ├── common/          # Config, version info, packaging support, update check
│   ├── core/            # Project I/O, data binding, protocol parsing, serial / TCP / UDP / MQTT runtime, code generation
│   ├── designer/        # Design canvas, widget panel, property editor, selection and alignment
│   ├── resource/        # Widget panel icons
│   ├── view/            # Main window, and the designer, preview and settings pages
│   └── widgets/         # Widget definitions: basic, layout, display, chart, communication, composite
├── demo/                # Standalone exported example, its source project and a simulated device
├── examples/tutorials/  # Projects built in the video tutorials (.uidp) and their data formats
├── docs/
│   ├── protocol.md      # Communication protocol reference
│   ├── uidp-format.md   # Project format guide, for writing projects by hand or with AI
│   ├── uidp-widgets.md  # Every property of every widget, generated from the widget definitions
│   └── release-notes/   # Release notes for each version
├── images/              # README images
├── tools/               # check_uidp.py checks a project; uidp_reference.py regenerates the widget reference and list
└── tests/               # Unit and smoke tests
```

## Built with

- [PyQt5](https://www.riverbankcomputing.com/software/pyqt/): GUI framework
- [PyQt-Fluent-Widgets](https://github.com/zhiyiYo/PyQt-Fluent-Widgets): Fluent Design widget library
- [pyqtgraph](https://github.com/pyqtgraph/pyqtgraph): fast live charts
- [pyserial](https://github.com/pyserial/pyserial): serial communication
- [paho-mqtt](https://github.com/eclipse-paho/paho.mqtt.python): MQTT client
- [truststore](https://github.com/sethmlarson/truststore): verifies HTTPS and MQTT TLS connections with the operating system's certificate store
- [Nuitka](https://nuitka.net/): compiles and packages Python into a Windows exe / macOS `.app`

## Related projects

| Project | Role |
| --- | --- |
| [FluentHMI Studio](https://github.com/txp666/FluentHMI-Studio) | Native C++/Qt 6 HMI designer with standalone runtime export |
| [PyQt UI Designer](https://github.com/txp666/PyQt-UI-Designer) | Python/PyQt5 HMI designer with editable Python source export and Nuitka packaging |
| [modusignal](https://github.com/txp666/modusignal) | Browser device debugger and `.uidp` Custom Device editor, within browser transport limits |
| [FluentPLC Simulator](https://github.com/txp666/FluentPLC-Simulator) | Independent desktop and CLI classic S7comm server for testing S7 clients |

The HMI tools share `.uidp` projects where their widgets and transports are supported. FluentPLC Simulator uses its own `.plcsim.json` format. PyQt UI Designer includes a classic S7comm client; see [S7 setup](docs/s7.md). The browser editor does not support S7. Check FluentHMI Studio for its current protocol scope.

## License

This project is open source under the [GPLv3](LICENSE) license.
