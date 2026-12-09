# News Inbox

Auto-collected inbox of news, upstream updates, security fixes, and ideas relevant to this repo, appended daily by News Bot.
A Cursor planning agent should review these items and fold the useful ones into BUILD_PLAN; entries are append-only, newest at the bottom.


## 2026-11-13

**News and updates**

- .NET November servicing (10.0.15 / 9.0.23 / 8.0.34) fixes ~25 CVEs; CVE-2026-118747 also needs a System.Formats.Cbor NuGet update. [source](https://devblogs.microsoft.com/dotnet/dotnet-and-dotnet-framework-november-2026-servicing-updates/)
- .NET 11 is GA, including WPF/WinForms/Windows Desktop. [source](https://devblogs.microsoft.com/dotnet/announcing-dotnet-11/)

**Tasks for the planning agent**

- [x] Rebuild on .NET 8.0.34 and bump Microsoft.* packages — Ships the November .NET security fixes in the WinUI app. Label: `[AGENT]` · Priority: P1 · https://devblogs.microsoft.com/dotnet/dotnet-and-dotnet-framework-november-2026-servicing-updates/ (synced to BUILD_PLAN)
- [ ] Plan a .NET 11 target migration — Keeps the app on a current runtime line. Label: `[AGENT]` · Priority: P3 · https://devblogs.microsoft.com/dotnet/announcing-dotnet-11/

## 2026-11-14

**News and updates**

- GitHub secret scanning now detects Cloudflare Access service tokens. [source](https://github.blog/changelog/2026-11-12-secret-scanning-adds-a-detector-for-cloudflare)
- Apex Neural Rendering (ANR): cross-vendor frame-generation beta that replaces DLSS-FG via a proxy nvngx_dlssg.dll (OptiScaler). [source](https://github.com/apex-compute/ANR/releases)

**Tasks for the planning agent**

- [ ] Confirm secret scanning is on before wiring the Cloudflare token — The new Cloudflare detector will catch an accidentally committed Worker token. Label: `[AGENT]` · Priority: P3 · https://github.blog/changelog/2026-11-12-secret-scanning-adds-a-detector-for-cloudflare
- [ ] Detect OptiScaler/ANR proxy DLLs and warn about injection conflicts — Proxy DLLs can clash with ReShade/UEVR/TrueGame 3D injection. Label: `[AGENT]` · Priority: P3 · https://github.com/apex-compute/ANR/releases

## 2026-11-18

Catch-up for Nov 17–18 (the daily brief did not run those mornings).

**News and updates**

- ANR frame-generation FG V.B19 fixes crashes on CPUs without AVX2 and in MSFS when DLSS-G did not start, fixes garbled Vulkan images on AMD GPUs presented as NVIDIA, and is up to 7% faster on Blackwell. [source](https://github.com/apex-compute/ANR/releases/tag/FG-V.B19)

**Tasks for the planning agent**

- [ ] Re-check OptiScaler/ANR injection against FG V.B19 and note the non-AVX2 and Vulkan AMD fixes — B19 changes crash and image-quality behavior of the same proxy DLLs the existing P3 wants to detect. Label: `[AGENT]` · Priority: P3 · https://github.com/apex-compute/ANR/releases/tag/FG-V.B19

## 2026-11-19

**News and updates**

- Windows App SDK 2.7.0 adds GPU support for the on-device LanguageModel, moves ONNX Runtime to 1.28.3, and fixes WinUI issues: DPI-aware input offset, a crash reading Window.DispatcherQueue after XAML shutdown, ContentDialog/MenuFlyout glitches and ARM64EC startup. This repo is on 2.2.0. [source](https://github.com/microsoft/WindowsAppSDK/releases/tag/v2.7.0)

**Tasks for the planning agent**

- [ ] Bump Microsoft.WindowsAppSDK 2.2.0 to 2.7.0 and smoke-test the WinUI shell (dialogs, flyouts, window close/reopen, high-DPI input) — five minors of WinUI fixes, including the DPI input and DispatcherQueue crash fixes, at low risk. Label: `[AGENT]` · Priority: P3 · https://github.com/microsoft/WindowsAppSDK/releases/tag/v2.7.0

## 2026-11-25

**News and updates**

- Socket found 13 malicious NuGet packages (Nov 23) that pose as WinUI 3 and WPF button controls in fake 'home assessment' job projects for Windows .NET developers; building or running them pulled a further payload and staged a DLL side-loading pair. No action unless someone installs an unsolicited assessment zip; do not add those packages. [Socket](https://socket.dev/blog/malicious-nuget-packages-fake-job-assessments)

## 2026-12-09

**News and updates**

- .NET 8 and .NET 9 reached end of support on Nov 10, 2026, and Microsoft's [December 8 servicing update](https://devblogs.microsoft.com/dotnet/dotnet-and-dotnet-framework-december-2026-servicing-updates/) is the first Patch Tuesday they don't get. It fixes 26 CVEs in .NET 10 ([10.0.16](https://github.com/dotnet/core/releases/tag/v10.0.16)) and .NET 11 (11.0.1), including a .NET remote code execution bug (CVE-2026-133293), two Microsoft QUIC RCEs (CVE-2026-135352, CVE-2026-139922), a NuGet client RCE in the .NET 10 SDK (CVE-2026-136567), two .NET security feature bypasses and a long list of ASP.NET Core denial-of-service fixes; Microsoft's advice is to move to .NET 10 or 11 immediately. 3d-game-optimizer targets `net8.0` and `net8.0-windows10.0.19041.0` (WinUI 3 on Windows App SDK 2.2.0) and its CI installs `dotnet-version: "8.0.x"`, so the app and its elevated helper now run on an unpatched runtime. The open 2026-11-13 "Rebuild on .NET 8.0.34" rows are superseded: 8.0.x gets no more fixes.

- Windows App SDK [2.7.2](https://github.com/microsoft/WindowsAppSDK/releases/tag/v2.7.2) (Dec 8) updates Windows ML to 2.5.103, so `ExecutionProviderCatalog.FindAllProviders` now returns the WebGPU execution provider by default. The repo is on Windows App SDK 2.2.0; worth folding into the .NET 10 move as a package bump, no separate task.

**Tasks for the planning agent**

- [x] Move 3d-game-optimizer to .NET 10 LTS: retarget `net8.0`/`net8.0-windows10.0.19041.0` to `net10.0`/`net10.0-windows10.0.19041.0`, switch CI `setup-dotnet` to 10.0.x, bump Microsoft.* packages (and Windows App SDK) and rebuild the app and elevated helper — Since Nov 10 .NET 8 gets no security fixes, and December's 26 CVEs (incl. .NET and QUIC RCEs) are fixed only in .NET 10/11. Label: `[AGENT]` · Priority: P1 · https://devblogs.microsoft.com/dotnet/dotnet-and-dotnet-framework-december-2026-servicing-updates/ (synced to BUILD_PLAN)
