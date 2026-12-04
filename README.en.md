# uMouse SDK — USB HID / BLE Smart Mouse Integration

[简体中文](README.md) | **English**

[![release](https://img.shields.io/badge/release-v0.5.0-blue)](https://github.com/SonicloudTech/mouse-sdk/releases/tag/v0.5.0) ![ABI](https://img.shields.io/badge/ABI-pure%20C-9cf) [![samples](https://img.shields.io/badge/demo%20samples-MIT-green)](LICENSE)

**SoniCloud Smart Mouse SDK (uMouse SDK)** connects USB HID and BLE devices through a unified C ABI, providing device discovery, connection management, key events, JSON device information, and PCM audio for hardware vendors, application developers, and system integrators. Since 0.5.0 it also supports the **standalone clip-on microphone (clipMic, new V1.x protocol)** out of the box — coexisting with smart mice in one process, with zero changes to existing integrations. Call it from C/C++, C#, Python, or Electron / Node.js.

Requires compatible SoniCloud hardware or your own hardware adapted through RAW mode; installing the SDK does not add these capabilities to an arbitrary mouse. This repository provides **binary SDK packages, a public header, documentation, and MIT-licensed sample code**. See the [license scope](#license-scope) for SDK binaries and proprietary protocols.

[Downloads](#downloads-and-developer-resources) · [Quick start](#quick-start) · [Compatibility & FAQ](#faq) · [Hardware & support](#hardware-access)

## Downloads and Developer Resources

| Resource | Link |
|---|---|
| Windows 10 / 11 x64 · SDK 0.5.0 | [Download Windows ZIP](https://github.com/SonicloudTech/mouse-sdk/releases/download/v0.5.0/uMouseSdk_0.5.0_Windows_10-11_x64.zip) |
| Linux x86_64 (UOS / Kylin / FangDe / generic distros) · SDK 0.5.0 | [Download Linux x64 tar.gz](https://github.com/SonicloudTech/mouse-sdk/releases/download/v0.5.0/uMouseSdk_0.5.0_Linux_x64.tar.gz) |
| Linux ARM64 (Phytium / Kunpeng, etc.) · SDK 0.5.0 | [Download Linux arm64 tar.gz](https://github.com/SonicloudTech/mouse-sdk/releases/download/v0.5.0/uMouseSdk_0.5.0_Linux_arm64.tar.gz) |
| macOS 11+ ARM64 · SDK 0.4.20 | [Download Apple Silicon ZIP](https://github.com/SonicloudTech/mouse-sdk/releases/download/v0.4.20/uMouseSdk_0.4.20_macOS_11_arm64.zip) |
| Release notes and all releases | [GitHub Releases](https://github.com/SonicloudTech/mouse-sdk/releases) |
| Full integration documentation v2.3 | [English guide](docs/Integration-Guide.en.md) · [中文指南](docs/第三方接入说明.md) |
| C samples and public API | [Choose a sample](#examples) · [umouse_sdk.h](include/umouse_sdk.h) |
| Compatible hardware and evaluation units | [Access and technical support](#hardware-access) |

## Quick Start

1. Get the sample source code:

   ```sh
   git clone https://github.com/SonicloudTech/mouse-sdk.git
   cd mouse-sdk
   ```

2. Download the package matching your OS and architecture above. Extract it into the repository root: Windows/macOS yield `uMouseSdk/` (header in `uMouseSdk/include/`, libraries in `bin\` / `lib\`); Linux yields `linux-x64/` or `linux-arm64/`. All platform packages are also available in [packages/](packages/).
3. Connect compatible hardware, then build and run the minimal sample from the repository root. On Windows, use an **x64 MSVC developer command prompt**; on macOS, install Xcode Command Line Tools; on Linux, gcc/clang.

**Windows x64:**

```bat
cl /I uMouseSdk\include demo\demo.c /Fe:uMouseSdk\bin\umouse-demo.exe /link /LIBPATH:uMouseSdk\lib uMouseSdk.lib
uMouseSdk\bin\umouse-demo.exe
```

**macOS ARM64:**

```sh
cc -IuMouseSdk/include demo/demo.c -LuMouseSdk -luMouseSdk -Wl,-rpath,@executable_path/uMouseSdk -o umouse-demo
./umouse-demo
```

**Linux x64 / ARM64 (UOS / Kylin / FangDe / generic distros):**

```sh
tar -xzf uMouseSdk_0.5.0_Linux_x64.tar.gz          # use the arm64 package on ARM machines
sudo bash linux-x64/udev/install_udev_rule.sh        # one-time: hidraw access (replug the dongle)
cc -Ilinux-x64/include -Llinux-x64/lib demo/demo.c -luMouseSdk \
   -Wl,-rpath,'$ORIGIN/../lib' -o linux-x64/bin/umouse-demo
./linux-x64/bin/umouse-demo
```

Keep the packaged runtime libraries alongside the main SDK library. The 0.5.0 Windows package no longer bundles VC runtime DLLs — install the [VC++ 2015-2022 Redistributable (x64)](https://aka.ms/vs/17/release/vc_redist.x64.exe) if `MSVCP140/VCRUNTIME140` are missing. On macOS, allow Bluetooth access when first using BLE. Linux packages bundle their FFmpeg libraries (same-directory `$ORIGIN` lookup with the main library), so no separate installation is needed; they also include the `umouse_v1_test` protocol regression and the `umouse_demo6` clip-on mic sample, ready to run after extraction.

The sample prints the SDK version, followed by `[connected]` when a device comes online, then device events and audio lengths. Received PCM is saved to `out.pcm`. Press Enter to exit. **A version string confirms library loading; use device connection events and callback data to confirm the hardware connection.**

Core sequence: **register callbacks → `um_sdk_init()` → run your application → `um_sdk_close()`**. The SDK supplies key events, device events, and audio; speech recognition and key-to-action mapping belong to your application. See the [full integration guide](docs/Integration-Guide.en.md) for details and troubleshooting.

<a id="examples"></a>

## Choose a Sample

| Use case | Sample |
|---|---|
| SoniCloud device basics: keys, device information, and PCM audio | [demo.c](demo/demo.c) — minimal FULL-mode integration |
| Raw frames from a SoniCloud device, parsed by your application | [demo2.c](demo/demo2.c) — RAW mode, handshake, and channel switching |
| SoniCloud devices and custom devices connected together | [demo3.c](demo/demo3.c) — multiple rules and devices, FULL / RAW coexistence |
| External hardware with custom identifiers, handshake, and parsing | [demo4.c](demo/demo4.c) — complete example replacing the default rule |

`demo4.c` currently uses real SoniCloud identifiers and protocol messages to demonstrate the integration flow. For your own hardware, replace its `HW_*` configuration, handshake, and parsing logic. A custom USB hardware data channel must occupy the selected interface's first HID top-level collection or a dedicated interface, and support Output Report or Feature Report writes. See the [sample guide (Chinese)](demo/README.md) for the complete prerequisites and sample selection; arbitrary USB / BLE hardware still requires adaptation.

## Capabilities

- **Device discovery and connection:** plug-and-play USB 2.4G receivers, BLE scanning and automatic takeover, USB-preferred channel selection, and runtime switching with stable device identity (SN) across channels.
- **Standalone clip-on microphone (clipMic, 0.5.0):** built-in support for new-protocol V1.x devices — online TX count / per-channel battery, single-click-alternate voice key, noise-suppression and capture-gain control (`um_set_noise_suppression`), meeting pause/resume, production SN writing; coexists with smart mice in one process, with zero changes to existing integrations.
- **Multiple devices:** units of the same model can share a rule; configurable defaults are 4 devices per rule and 8 globally, with independent parsing per device.
- **Key events:** speech / translation / M / AI / capture keys with down, up, hold, and click actions (double-click additionally on the new protocol). Unsupported key types pass through as raw `code` values, without application-specific mapping.
- **JSON device events:** SN, battery, meeting state, DPI broadcasts, meeting lifecycle and exclusive scheduling, plus pairing, device-count, and BLE-link-count warnings.
- **Audio:** built-in SBC / ADPCM and other decoding to PCM (16 kHz / 16-bit / mono), or raw encoded blocks for application-side decoding (the clip-on mic's product audio flows through a standard UAC microphone captured by the application — a reference implementation ships in the package).
- **RAW mode:** custom handshake, device matching, SN extraction, and protocol parsing, with bidirectional transfer through `um_write_raw`.
- **Diagnostics:** process crash records excluding application data, internal logging controls, and queue-health reporting.

## Platforms and Architectures

| OS | Architecture | USB | BLE | Distribution |
|---|---|---|---|---|
| Windows 10 / 11 | x64 | ✅ | ✅ | [Public download (0.5.0)](https://github.com/SonicloudTech/mouse-sdk/releases/download/v0.5.0/uMouseSdk_0.5.0_Windows_10-11_x64.zip) |
| UOS / Kylin / FangDe / generic Linux | x86_64 | ✅ | ✅ | [Public download (0.5.0)](https://github.com/SonicloudTech/mouse-sdk/releases/download/v0.5.0/uMouseSdk_0.5.0_Linux_x64.tar.gz) |
| UOS / Kylin / FangDe / generic Linux | ARM64 | ✅ | ✅ | [Public download (0.5.0)](https://github.com/SonicloudTech/mouse-sdk/releases/download/v0.5.0/uMouseSdk_0.5.0_Linux_arm64.tar.gz) |
| macOS 11+ | ARM64 (Apple Silicon) | ✅ | ✅ | [Public download (still 0.4.20)](https://github.com/SonicloudTech/mouse-sdk/releases/download/v0.4.20/uMouseSdk_0.4.20_macOS_11_arm64.zip) |
| macOS (Intel) | x86_64 | ✅ | ✅ | [Contact us](#hardware-access) |

The internal SDK source uses CMake to build for different operating systems and architectures, with a shared public C ABI and JSON event protocol. **This repository distributes packages and integration resources, not the complete SDK source.** Binaries are built separately for each OS and architecture and are not interchangeable; **Linux packages are per CPU architecture only** — one binary per architecture covers any system with glibc ≥ 2.28 (glibc 2.28 baseline build, C++ runtime statically linked, FFmpeg bundled), verified on real UOS x64 / ARM64 (Phytium D2000) machines. Linux and Windows packages are currently 0.5.0; the macOS package is still 0.4.20 (no clipMic support).

## Language Integration

| Language | Integration method |
|---|---|
| C / C++ | Header and import library, MSVC / MinGW / clang / gcc |
| C# / .NET | P/Invoke |
| Python | Standard-library `ctypes` |
| Electron / Node.js | FFI libraries such as `koffi` |

Language snippets, callback lifetime rules, and API details are available in the [English integration guide](docs/Integration-Guide.en.md) and [Chinese integration guide](docs/第三方接入说明.md). The standalone compilable samples in this repository are the four C programs above.

## Use Cases and Related Project

- Hardware input for voice typing, translation tools, and meeting-note applications.
- Hardware vendors integrating their own device protocols through RAW mode.
- System integrators deploying device connectivity on x86_64 / ARM64 UOS, Kylin, FangDe, and other Chinese domestic IT platforms.

For AI agents operating a physical mouse, see [mouse-mcp (uMouse MCP server)](https://github.com/SonicloudTech/mouse-mcp). It exposes mouse actions and voice-input integration through MCP and compatible uMouse USB hardware, **currently on Windows x64**. This SDK serves application and hardware integration; consult the MCP repository for its own platform and hardware requirements.

## Repository Layout

```text
├── README.md                    Chinese README
├── README.en.md                 English README
├── docs/第三方接入说明.md        Chinese integration guide v2.3
├── docs/Integration-Guide.en.md  English integration guide v2.3
├── include/umouse_sdk.h          Public C ABI header
├── demo/                        demo.c / demo2.c / demo3.c / demo4.c
├── packages/                    SDK 0.5.0: Windows x64 ZIP / Linux x64·arm64 tar.gz
│                                (plus a macOS ARM64 ZIP, still 0.4.20)
├── img/                         Contact QR code
├── LICENSE                      MIT sample-code license
├── THIRD_PARTY_LICENSES.txt      Third-party notices
├── COPYING.LGPLv2.1             FFmpeg license text
└── LICENSE.hidapi-bsd            HIDAPI license text
```

<a id="hardware-access"></a>

## Hardware, Other Platform Packages, and Support

Contact **SoniCloud (安徽声云智能科技有限公司)** for compatible hardware specifications, evaluation units, the full protocol, Linux / Chinese domestic OS and other architecture packages, commercial licensing, or technical support. Include your target OS and architecture, device model, expected volume, and use case.

- Business and technical contact: [xu_heng_yu@sinicloud.com](mailto:xu_heng_yu@sinicloud.com)
- Website: [sinicloud.com](https://sinicloud.com/)
- Speech open platform: [open.sinicloud.com](https://open.sinicloud.com/)

<img src="img/微信.png" alt="SoniCloud technical and business contact WeChat QR code" width="200">

<a id="license-scope"></a>

## License Scope and Third-Party Components

Sample code under `demo/` is released under the [MIT License](LICENSE). SDK binaries, proprietary device protocols, and some documents may contain proprietary content belonging to SoniCloud or its partners; the project is not open source as a whole. Commercial use is governed by the accompanying notices and the agreement between the parties. The SDK does not replace application-side speech recognition or business mapping. Do not use proprietary protocols for unauthorized hardware or products.

SDK binaries dynamically link FFmpeg (LGPL-2.1+, shipped as separate libraries that end users can replace) and statically embed HIDAPI (BSD-3-Clause), cpp-httplib (MIT), mbed TLS (Apache-2.0), and yyjson (MIT, audio-upload builds). The Linux and macOS packages use minimal FFmpeg builds containing only the required audio decoders and no GPL components; the Linux build configuration (FFmpeg 4.4.4) is in the package's THIRD_PARTY_LICENSES.txt and reproducible. See the [third-party notices](THIRD_PARTY_LICENSES.txt), [LGPL text](COPYING.LGPLv2.1), and [HIDAPI license](LICENSE.hidapi-bsd) for attribution and use requirements.

<a id="faq"></a>

## USB HID / BLE SDK: frequently asked questions

### Is this a universal driver for any USB or Bluetooth mouse?

No. FULL mode handles compatible SoniCloud devices. Your own hardware requires RAW-mode adaptation of device matching, handshake, and frame parsing. Start with the [sample selection guide](demo/README.md) and `demo4.c`; having a USB or BLE connection alone is insufficient.

### Can I use the SDK from Python, Electron, or C#?

Yes, through the public C ABI: Python uses `ctypes`, Electron / Node.js can use an FFI library such as `koffi`, and C# uses P/Invoke. Match the application's process architecture to the native package. Keep callback objects alive, copy callback buffers before returning if retaining them, and follow the lifecycle rules in the [integration guide](docs/Integration-Guide.en.md). The standalone samples in this repository are C programs, not packaged applications for every language.

### Why does the library fail to load even when uMouseSdk.dll exists?

Check the process architecture, library search path, and all runtime dependencies in the downloaded package. Keep the bundled FFmpeg DLLs with the main library — same directory (`bin\` in the 0.5.0 package) or on `PATH` — and do not copy only the main DLL; the 0.5.0 package no longer bundles VC runtime DLLs, so install the VC++ 2015-2022 Redistributable (x64) when `MSVCP140/VCRUNTIME140` are missing. On macOS, keep the bundled dylibs together and allow Bluetooth access when using BLE; on Linux, keep `libuMouseSdk.so*` in the same directory as the bundled FFmpeg (loaded via the `$ORIGIN` rpath).

### Where are the Linux and ARM64 downloads?

Since the [v0.5.0 release](https://github.com/SonicloudTech/mouse-sdk/releases/tag/v0.5.0), Linux packages are publicly downloadable and **per CPU architecture** (x86_64 / aarch64): one binary per architecture covers UOS V20, Kylin V10, FangDe 5.0, and generic distros with glibc ≥ 2.28, and is interchangeable across those distros (verified by ABI audit and real-machine testing on UOS, both architectures); x86 ↔ ARM binaries are not interchangeable. macOS Intel remains available through [technical support](#hardware-access).

### Does the SDK include speech recognition or an MCP server?

The SDK supplies device events and audio; your application implements speech recognition and business actions. For AI-agent hardware mouse control, use the separate [mouse-mcp server](https://github.com/SonicloudTech/mouse-mcp), whose published packages target Windows x64 and require compatible hardware. SDK binary licensing is separate from the [MIT sample-code license](#license-scope).

## Reporting Issues

Open a [GitHub issue](https://github.com/SonicloudTech/mouse-sdk/issues) with your target OS and architecture, device model, SDK version (`um_sdk_version()`), reproduction steps, and relevant logs enabled by `um_sdk_init(1)`.
