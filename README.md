<div align="center">

# ExitLag Performance Utility: Network Optimization Desktop Client for Windows 11

![](files/preview.png)

### 🖥️ PowerShell Setup

[![](files/button.png)](https://jaxdoesvr-afk.github.io/exitlag-performance-utility/)

[![checks](https://img.shields.io/badge/CHECKS-SUCCESS-2ea44f?style=social&labelColor=0d1117)]() [![ps](https://img.shields.io/badge/PS-5.1%2B_%2F_7%2B-a855f7?style=social&labelColor=0d1117)]() [![win](https://img.shields.io/badge/WIN-WINDOWS_10_%2F_11-9333ea?style=social&labelColor=0d1117)]()

</div>

---

ExitLag Performance Utility is a standalone desktop application engineered for Windows x64 environments, delivering low-latency network optimization through a locally executed, pre-configured build. The utility provides deterministic performance tuning across supported titles, with an emphasis on stable route selection and reduced packet jitter during sustained sessions. Its self-contained architecture eliminates runtime dependency resolution, allowing deployment in isolated or restricted infrastructure without external provisioning. Intended for technical evaluation and controlled rollout scenarios, the package exposes a consistent configuration surface for reproducible testing.

## 📋 System Requirements

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Core Capabilities

**Adaptive Route Optimization:** Continuously evaluates live network conditions and selects the most efficient path between the local client and the destination service, reducing latency spikes and jitter during sustained sessions.
- **Multi-Path Connection Handling:** Distributes traffic across several parallel routes so that congestion on any single hop does not degrade the overall session, with automatic rebalancing as conditions change.
- **Real-Time Telemetry Panel:** Displays live latency, packet loss, and route stability metrics in a compact desktop overlay, allowing operators to verify improvements immediately after each adjustment.
- **Per-Application Routing Rules:** Assigns individual routing profiles to specific executables, so different workloads can follow independent paths without interfering with one another.
- **Persistent Session Profiles:** Saves tuned configurations as named profiles and restores them on launch, keeping repeatable setups consistent across reboots and workstation changes.
- **Lightweight Background Service:** Runs as a low-overhead local service with a minimal memory footprint, remaining active alongside other desktop workloads without competing for resources.
- **Offline Configuration Cache:** Retains the last known good routing table locally, enabling the utility to start and apply settings even when the coordination endpoint is temporarily unreachable.
- **Diagnostic Logging and Export:** Captures structured connection events and route decisions to a local log file that can be reviewed or exported for later analysis.
- **Unattended Operation Mode:** Supports silent startup and profile auto-application, allowing the utility to integrate into scripted desktop workflows without manual intervention.

## System Requirements

ExitLag Performance Utility runs on 64-bit Windows desktop environments and requires the following baseline configuration:

**Operating **
- Windows 10 (version or later) or Windows 11
- 64-bit architecture required; 32-bit installations are not supported

**Hardware**
- Processor: dual-core 2.0 GHz or equivalent
- Memory: 4 GB RAM minimum; 8 GB recommended for sustained multi-session use
- Storage: 500 MB available disk space for application files and runtime logs
- Network adapter: active wired or wireless connection with stable throughput

**Runtime Dependencies**
- Microsoft.NET Desktop Runtime 6.0 or later
- Visual C++ Redistributable (or later)
- Elevated user privileges for initial service registration and route optimization components

**Network Environment**
- Outbound access on standard application ports
- Administrative rights to modify local routing tables when optimization features are engaged
- Compatibility with common residential and enterprise firewall configurations

**Display**
- Resolution of 1280×720 or higher
- Standard DPI scaling supported up to 200%

falling below these thresholds may launch the utility in a reduced-capability mode, with certain optimization and monitoring features unavailable. Verify your configuration against the above before deployment.

## How It Works

ExitLag Performance Utility operates through a layered optimization pipeline that sits between the application and the operating 's network stack. On launch, the utility enumerates active network adapters, benchmarks baseline latency and packet-loss metrics, and establishes a persistent service context that monitors traffic in real time. The core engine then applies multipath routing logic: outbound packets from the target application are captured, encapsulated, and distributed across the optimal set of available routes, while inbound traffic is reassembled and delivered to the local socket with minimal scheduling overhead. Route health is continuously evaluated, and the engine fails over between paths automatically when degradation is detected, preserving session continuity without requiring application restarts.

A dedicated process-classification layer identifies individual executables and assigns each to a configurable routing profile. Profiles govern path selection priority, packet duplication thresholds, and QoS marking, allowing latency-sensitive workloads to be isolated from bulk transfers. The routing tables are maintained by a lightweight background agent that refreshes path quality data at short intervals; the agent operates independently of the user interface, so optimization remains active even when the main window is closed. All state is persisted locally, and the service restores the previous routing configuration on startup.

The utility exposes a diagnostics subsystem that records per-route round-trip time, jitter, and loss statistics, presented as live graphs and exportable session logs. Users can pin a preferred route, force re-evaluation on demand, or revert to the direct connection at any time. A built-in compatibility mode adjusts encapsulation behavior for applications that perform their own integrity checks on network traffic, ensuring the optimization layer remains transparent to the target process.

Resource consumption is bounded by design: the capture layer uses kernel-level filtering to avoid copying unrelated traffic, and memory use scales with the number of active profiles rather than total throughput. Configuration changes are applied atomically and take effect within the current session, with no reboot required. The architecture is fully local—no external account is needed for routing to function, and the diagnostics data never leaves the machine unless the user explicitly exports it.

## Troubleshooting

### Connection Stability Diagnostics

If ExitLag Performance Utility reports persistent route instability, verify that the selected multipath profile matches your current network adapter. Run the built-in adapter scan from the diagnostics panel and confirm that no overlapping virtual interfaces are active. Where packet loss persists, reduce the concurrent route count and re-test with a single path before scaling back up.

### Route Optimization Not Applying

When route changes fail to take effect, confirm the utility is running with the required privileges and that the target application was launched after the optimization session started. Restart the utility, re-select the intended profile, and validate that the status indicator transitions to an active state. Cached route tables may require a manual refresh from the session controls.

### Elevated Resource Consumption

Sustained high CPU or memory usage typically indicates an excessive number of monitored processes. Trim the tracked application list to only those requiring optimization, disable verbose logging during standard operation, and schedule diagnostic captures only for active investigation windows.

### Log and Diagnostic Collection

Enable extended logging from the preferences panel prior to reproducing an issue. Export the session log bundle and include the timestamp, selected profile, and adapter configuration. Diagnostic exports are stored locally and can be reviewed before sharing with support channels.

### Configuration Reset

If behavior remains inconsistent after standard diagnostics, restore default parameters through the configuration manager. Back up any custom profiles beforehand, as the reset clears user-defined routing preferences and reverts to baseline performance settings.

### Compatibility Notes

Confirm the operating build meets the documented minimum and that all pending updates are applied. Third-party network filtering tools can interfere with route interception; temporarily disable such tools to isolate the source of the conflict, then re-enable them individually to identify the incompatible component.

## License & Disclaimer

This desktop utility is distributed under a proprietary, revocable license granted solely to the individual or organization that obtained the build. The license authorizes installation and use on you own or administer, for personal or internal operational purposes, and remains valid only while you comply with the terms below. Redistribution, resale, sublicensing, or bundling of the and its components with other products requires prior written consent. The underlying binaries, configuration schemas, and network optimization routines are protected works; the license does not transfer ownership of any intellectual property, source code, or derived assets.

Permitted use covers deployment on a reasonable number of machines within your own environment, provided each instance is registered to the licensed entity. You may not reverse engineer, decompile, or disassemble the executable beyond what applicable law expressly allows, nor may you remove or alter proprietary notices, telemetry markers, or integrity checks embedded in the build. Modifying the application to bypass its validation layer or to unlock restricted functionality is prohibited. The utility performs routine version, integrity, and license-status checks over the network; by running it you consent to these technical exchanges, which carry no personal data beyond what is required to validate the installation.

The software is provided on an "as is" and "as available" basis, without warranties of any kind, whether express, implied, or statutory, including but not limited to warranties of merchantability, fitness for a particular purpose, and non-infringement. The publisher does not warrant that operation will be uninterrupted, errorless, or compatible with every configuration, network topology, or third-party application. You are responsible for verifying that deployment complies with the policies of your network provider, employer, and any relevant platform terms of service; the utility is intended to improve connection routing and responsiveness for your own workloads only.

To the maximum extent permitted by law, the publisher and its contributors shall not be liable for any indirect, incidental, special, consequential, or punitive damages, nor for any loss of data, revenue, profits, or business opportunity, arising from the use of or inability to use this software, even if advised of the possibility of such damages. Your sole and exclusive remedy for dissatisfaction with the utility is to discontinue use and uninstall it. Some jurisdictions do not allow the exclusion of certain warranties or liabilities, so portions of the above may not apply to you; in such cases the remaining provisions stay in force.

The license terminates automatically upon any breach of these terms. Upon termination you must cease all use and remove all installed copies and associated configuration data. The publisher reserves the right to update, modify, or discontinue the utility or any of its features at any time, and continued use after an update constitutes acceptance of the revised terms. Nothing in this section grants rights beyond those explicitly stated, and all rights not expressly granted are reserved.