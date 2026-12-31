# clash-rust

A native, cross-platform **Clash / Mihomo** desktop proxy client built with Rust and [GPUI](https://www.gpui.rs/), modeled on [clash-verge-rev](https://github.com/clash-verge-rev/clash-verge-rev).

## Download

Download the latest release archives and `SHA256SUMS.txt` from the **[Releases page](https://github.com/jinweijie/clash-rust-releases/releases/latest)**:

- **Windows (`x86_64`)**: `clash-rust-v*-windows-x86_64.zip` (bundles `mihomo.exe`)
- **Linux GUI (`x86_64`)**: `clash-rust-v*-linux-x86_64.tar.gz`
- **Linux Headless TUI (`x86_64`)**: `clash-rust-tui-v*-linux-x86_64.tar.gz`
- **macOS (`arm64`, `x86_64`)**: `clash-rust-v*-macos-*.zip` *(when included in the release)*

Verify downloads with `sha256sum -c SHA256SUMS.txt` (or `Get-FileHash` on Windows).

## Features

- **Home Dashboard**: Mihomo core status & lifecycle controls (Start / Stop / Restart / One-click Core Download), active profile quota progress bar, quick Routing Mode switcher (`Rule` / `Global` / `Direct`), System Proxy, TUN, and Allow LAN toggles, real-time Download/Upload throughput chart, and Direct vs. Proxy Exit IP checker.
- **Proxies**: Collapsible proxy groups (`Selector`, `URLTest`, `Fallback`, `LoadBalance`), responsive node grid with protocol & UDP badges, click-to-switch selection, single-node and full-group concurrent latency testing with color-coded RTT pills, sorting (Default / Latency / Name), Hide Timeout filter, and Proxy Providers update.
- **Profiles & YAML Merge Pipeline**:
  - Import remote subscription URLs (parses `Subscription-Userinfo` traffic quota/expiry and `Content-Disposition` filename; supports raw & base64 Clash YAML), local `.yaml` files, or create new local profiles.
  - Non-invasive Clash Verge Rev YAML merge engine supporting `prepend-rules`, `append-rules`, `prepend-proxies`, `append-proxies`, `prepend-proxy-groups`, `append-proxy-groups`, and recursive deep merge (`merge.yaml` + per-profile `.merge.yaml`).
  - Atomic `runtime.yaml` generation with automatic rollback if Mihomo rejects a reload, plus built-in Runtime YAML inspector.
- **Connections & Rules**: Real-time active connection monitor with search, sort, pause, single/bulk close, and Connection Detail Inspector; routing rule viewer with search, rule-type filter pills (`Domain`, `IP-CIDR`, `GeoIP`, `RuleSet`, `Process`, `Match`), and Rule Provider updater.
- **Logs & Endpoint Tests**: Live streaming diagnostic viewer combining Mihomo `/logs`, sidecar output, and app events with level filters, search, pause, clear, and export; end-to-end latency tests through the local proxy port.
- **Settings & System Integration**: Managed Sidecar or External Controller mode, cross-platform OS System Proxy with automatic cleanup on exit, TUN stack & privilege diagnostics, FakeIP cache flush, GeoIP/GeoSite update, Launch at Startup, Minimize to System Tray, Local & WebDAV Backup/Restore, and **6 Themes** (Dark, Light, Ocean, Emerald, Nord, Monochrome).

## Keyboard Shortcuts

| Shortcut | Action |
| --- | --- |
| `1` – `8` | Switch between sidebar views (`1` Home … `8` Settings) |
| `Ctrl+F` | Focus search box (Proxies, Connections, Rules, Logs) |
| `Ctrl+R` | Refresh Mihomo core state |
| `T` | Cycle color theme |

## License & Distribution

This repository hosts **public binary releases** only; the source code is private.

Distributed under the **WTFPL v2** license — see [LICENSE](./LICENSE) for details.
