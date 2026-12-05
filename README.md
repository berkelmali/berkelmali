<div align="center">

# 💫 Berk Elmalı
### 💻 Computer Engineer · Systems & Low-Level · Security & Network Architect · Open Source Contributor

[![Profile Views](https://komarev.com/ghpvc/?username=berkelmali&label=Profile%20Views&color=0ea5e9&style=for-the-badge)](https://github.com/berkelmali)
[![GitHub Followers](https://img.shields.io/github/followers/berkelmali?style=for-the-badge&color=6366f1&logo=github)](https://github.com/berkelmali)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/berkelmali)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:berk9elmali9@gmail.com)

<br/>

> *"Turning complex low-level concepts, operating systems, and network protocols into elegant, secure, and resilient software."*

</div>

---

## 🏆 Open Source Highlights & Upstream Contributions

<div align="center">

### ⚔️ [OpenFrontIO](https://github.com/openfrontio/OpenFrontIO)  Online Browser RTS Game Engine
**23 Merged Pull Requests** directly into the upstream core game engine, server architecture, and client rendering pipeline.

[![Merged PRs](https://img.shields.io/badge/Merged%20PRs-23-22c55e?style=for-the-badge&logo=git&logoColor=white)](https://github.com/openfrontio/OpenFrontIO/pulls?q=is%3Apr+author%3Aberkelmali+is%3Amerged)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://github.com/openfrontio/OpenFrontIO)
[![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white)](https://github.com/openfrontio/OpenFrontIO)
[![WebSocket](https://img.shields.io/badge/WebSocket-Realtime-orange?style=for-the-badge)](https://github.com/openfrontio/OpenFrontIO)

</div>

| Category | Key Merged Works & Innovations | PR Links |
|:---|:---|:---:|
| 🛡️ **Security & Reliability** | **SnapshotCodec Bounds Checking & Desync DoS Patch**: Added array/object count bounds-checks against malformed/truncated snapshots in `SnapshotCodec`, resolved Desync DoS via strict majority consensus, removed duplicate `express.json()` middleware, and guarded WebSocket `readyState`/disconnect crashes. | [#6526](https://github.com/openfrontio/OpenFrontIO/pull/6526) · [#3956](https://github.com/openfrontio/OpenFrontIO/pull/3956) · [#3947](https://github.com/openfrontio/OpenFrontIO/pull/3947) · [#3939](https://github.com/openfrontio/OpenFrontIO/pull/3939) · [#3936](https://github.com/openfrontio/OpenFrontIO/pull/3936) · [#3879](https://github.com/openfrontio/OpenFrontIO/pull/3879) |
| 🚀 **Core Engine & Gameplay Logic** | **Execution & Balance Integrity**: Restricted `DeleteUnitExecution` to unmarked structures (preventing deletion of in-flight units/nukes or newly captured structures), floored transport ship troops & rejected 0-troop launches, computed donation goodwill/relation from actual sender balance, cancelled in-flight MIRVs/warheads on alliance acceptance, recalculated `PortExecution` trade ship spawn rates per roll, preserved null gold in `DonateGoldExecution`, implemented converge-until-stable `handleDeadDefender`, and fixed MIRV separation calc. | [#6525](https://github.com/openfrontio/OpenFrontIO/pull/6525) · [#6524](https://github.com/openfrontio/OpenFrontIO/pull/6524) · [#6523](https://github.com/openfrontio/OpenFrontIO/pull/6523) · [#5054](https://github.com/openfrontio/OpenFrontIO/pull/5054) · [#5015](https://github.com/openfrontio/OpenFrontIO/pull/5015) · [#4892](https://github.com/openfrontio/OpenFrontIO/pull/4892) · [#4890](https://github.com/openfrontio/OpenFrontIO/pull/4890) · [#3940](https://github.com/openfrontio/OpenFrontIO/pull/3940) |
| 🎨 **Client, Rendering & UX** | **Dynamic Coastline & Privacy Enforcement**: Synchronized ocean color shifts with instant coastline shader recalculations, prevented trade-friendly ships from rendering as hostile red warships, enforced Anonymous Names in tactical event logs, and resolved i18n/UI issues. | [#5107](https://github.com/openfrontio/OpenFrontIO/pull/5107) · [#4923](https://github.com/openfrontio/OpenFrontIO/pull/4923) · [#4377](https://github.com/openfrontio/OpenFrontIO/pull/4377) · [#4021](https://github.com/openfrontio/OpenFrontIO/pull/4021) · [#4017](https://github.com/openfrontio/OpenFrontIO/pull/4017) · [#3946](https://github.com/openfrontio/OpenFrontIO/pull/3946) |
| ⚙️ **Game Rules & AI** | Fixed defensive post tile capture mechanics (demolish on capture instead of ownership transfer) and patched bot self-invasion loops. | [#4016](https://github.com/openfrontio/OpenFrontIO/pull/4016) · [#4014](https://github.com/openfrontio/OpenFrontIO/pull/4014) |

---

## 🌟 Flagship Projects & Latest Versions

<table>
<tr>
<td width="50%" valign="top">

### 🖥️ [BotOS Core](https://github.com/berkelmali/BotOS) `v0.3.0`
*Custom 64-bit Linux Operating System Platform & Window Manager*

[![Version](https://img.shields.io/badge/Release-v0.3.0-a855f7?style=flat-square&logo=git)](https://github.com/berkelmali/BotOS)
[![Kernel](https://img.shields.io/badge/Kernel-Linux%20LTS-eab308?style=flat-square&logo=linux)](https://github.com/berkelmali/BotOS)
[![Stars](https://img.shields.io/github/stars/berkelmali/BotOS?style=flat-square&color=3b82f6)](https://github.com/berkelmali/BotOS)

- **Micro-Window Environment (`BotDesk`)**: Tailored X11-based compositor and display environment with zero bloated desktop dependencies.
- **`PyBridge` Runtime Architecture**: Dynamic shell REPL C-to-Python runtime integration bridge (`!` prefix execution, inline evaluation).
- **Custom SDK (`BotUI`)**: Anti-aliased FreeType font rendering, hardware event dispatching, Terminal RPG subsystem, and visual package manager (`BotPkg`).

```
C11 · Python 3.10+ · Linux Kernel · X11 · FreeType · CMake · QEMU
```

</td>
<td width="50%" valign="top">

### ⚡ [NetFire-DNS](https://github.com/berkelmali/NetFire-DNS) `v3.10.1`
*Native WinDivert DPI Bypass, Split-DNS & Encrypted DoH Orchestration Suite*

[![Version](https://img.shields.io/badge/Release-v3.10.1-0ea5e9?style=flat-square&logo=github)](https://github.com/berkelmali/NetFire-DNS/releases)
[![Build](https://img.shields.io/badge/WinDivert-2.2-green?style=flat-square)](https://github.com/berkelmali/NetFire-DNS)
[![Stars](https://img.shields.io/github/stars/berkelmali/NetFire-DNS?style=flat-square&color=3b82f6)](https://github.com/berkelmali/NetFire-DNS)

- **Native DPI Bypass & Strategy Finder**: Standalone WinDivert 2.2 packet engine (no external GoodbyeDPI process) performing TLS ClientHello SNI splitting, fake packet injection, and out-of-order segmentation, paired with an automated profiler that validates bypass strategies against real TLS handshakes.
- **Encrypted Local DoH & Split-DNS**: Built-in `127.0.0.1:53` / `::1` DNS-over-HTTPS resolver with corporate/campus split-DNS routing (preventing internal domain leaks to public resolvers) and multi-provider latency benchmarking.
- **Zero-Touch Startup & Safe Failover**: Silent launch with background adapter discovery (`~2.8s` paint), Heartbeat Guard failover, safe DHCP restoration on exit (preserving VPN/WSL/Docker adapters), and one-click diagnostic proof reports.

```
Python · WinDivert 2.2 · DoH · Split-DNS · Network Packet Surgery · CustomTkinter
```

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🛡️ [NotificationKeeper](https://github.com/berkelmali/NotificationKeeper) `v2.0.3`
*Zero-Cloud Android Vault with Heuristic Recall Detection & Code Shredding*

[![Version](https://img.shields.io/badge/Release-v2.0.3-emerald?style=flat-square&logo=android)](https://github.com/berkelmali/NotificationKeeper)
[![Room DB](https://img.shields.io/badge/Database-Room%20v7-blueviolet?style=flat-square)](https://github.com/berkelmali/NotificationKeeper)
[![Stars](https://img.shields.io/github/stars/berkelmali/NotificationKeeper?style=flat-square&color=3b82f6)](https://github.com/berkelmali/NotificationKeeper)

- **Material 3 Vault & Resilient Listener**: Messenger-style Chats view with Material 3 UI, AES-256-CBC vault backups derived with PBKDF2-HMAC-SHA256 (120,000 iterations), PIN + native BiometricPrompt auth, and auto-reconnecting `NotificationListenerService`.
- **Recall Radar™**: Heuristic detection engine flagging silently retracted and deleted push notifications in real time.
- **Code Shredder**: Auto-destruct background worker destroying ephemeral OTP/2FA verification tokens once expired.

```
Flutter · Dart · Kotlin Native Bridge · Android Jetpack WorkManager · Room DB · AES-256
```

</td>
<td width="50%" valign="top">

### 🌙 [Lunaris](https://github.com/berkelmali/Lunaris) `v2.3.2`
*Deterministic Ephemeris & 17-Layer ML Engine for Celestial Prediction*

[![Version](https://img.shields.io/badge/Release-v2.3.2-f59e0b?style=flat-square&logo=javascript)](https://github.com/berkelmali/Lunaris/releases)
[![Live](https://img.shields.io/badge/Live-lunaris.web.app-7B2FBE?style=flat-square&logo=googlechrome&logoColor=white)](https://lunaris.web.app/)
[![Mobile](https://img.shields.io/badge/Mobile-Capacitor%20(iOS%20%2B%20Android)-blue?style=flat-square&logo=capacitor)](https://github.com/berkelmali/Lunaris)
[![Stars](https://img.shields.io/github/stars/berkelmali/Lunaris?style=flat-square&color=3b82f6)](https://github.com/berkelmali/Lunaris)

- **Pure JS ML Architecture (v3.0) & Neural Tarot (v3.1)**: 3-layer Multi-Layer Perceptron (MLP) with Leaky ReLU, 8D Major Arcana archetype embeddings, natal attention vectors, and spatial cosine similarity with zero external dependencies.
- **Astronomical Precision**: Keplerian planetary orbits, lunar perturbation modeling (evection, variation), Gaussian aspect orbs ($\exp(-\Delta\theta^2 / 2\sigma^2)$), and full TR/EN/RU localization.
- **Cross-Platform**: Capacitor-powered Android & iOS deployment alongside live web hosting with haptic feedback and safe-area optimization.

```
Vanilla JavaScript · Machine Learning · Astronomical Ephemeris · Capacitor · Firebase
```

</td>
</tr>
</table>

### 🧩 Additional Highlights
- 📋 **[Vertex_Kanban](https://github.com/berkelmali/Vertex_Kanban)** ([Live Demo](https://vertex-kanban.vercel.app)): Modular zero-dependency Kanban SPA with multi-project workspaces, drag-and-drop task lifecycle, ID-linked notification & deadline reminder feed, fuzzy search/filtering, and multi-user partitioned persistence. *(JavaScript ES6+ · HTML5 · CSS3)*
- 🎬 **[SQL_FPDMS](https://github.com/berkelmali/SQL_FPDMS)** `v1.0.0`: Film Production Database Management System migrated from Electron to a native **Rust + Tauri v2** Windows `.exe` (`5.25 MB`), connecting to **Neon Serverless PostgreSQL** over HTTPS `/sql` (`rustls`) with real-time financial analytics, executive contracts, and Rust backend session guards. *(Rust · Tauri v2 · Neon PostgreSQL)*
- 🗄️ **[SQL_University_DBMS](https://github.com/berkelmali/SQL_University_DBMS)**: Relational university database architecture, normalized schemas, and high-performance transactional procedures. *(PostgreSQL / T-SQL)*

---

## 🛠️ Technical Arsenal

<div align="center">

### Core & Systems Programming
![C](https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=c-sharp&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)

### Web & Fullstack Engineering
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white)
![Tauri](https://img.shields.io/badge/Tauri_v2-24C8D8?style=for-the-badge&logo=tauri&logoColor=black)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)

### Low-Level, Security & Systems
![Linux Kernel](https://img.shields.io/badge/Linux_Kernel-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![QEMU](https://img.shields.io/badge/QEMU-FF6600?style=for-the-badge&logo=qemu&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-06B6D4?style=for-the-badge&logo=cmake&logoColor=white)
![Network / DPI](https://img.shields.io/badge/Network-DPI%20%26%20Packets-purple?style=for-the-badge)
![Cryptography](https://img.shields.io/badge/Crypto-AES--256%20%2F%20PBKDF2-blueviolet?style=for-the-badge)
![Unity](https://img.shields.io/badge/Unity_Engine-101010?style=for-the-badge&logo=unity&logoColor=white)

### DevOps & Data
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)

</div>

---

## 📊 GitHub Analytics & Activity

<div align="center">

<!-- Official & Highly Reliable Contribution Graph -->
### 📅 Contribution Graph
<img src="https://ghchart.rshah.org/0ea5e9/berkelmali" alt="Berk's GitHub Contribution Graph" width="100%" />

<br/><br/>

<!-- Verified Active GitHub Stats & Top Languages -->
<img src="https://github-stats-extended.vercel.app/api?username=berkelmali&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" alt="Berk's GitHub Stats" width="49%" />
<img src="https://github-stats-extended.vercel.app/api/top-langs/?username=berkelmali&layout=compact&theme=tokyonight&hide_border=true" alt="Top Languages" width="47%" />

<br/><br/>

<!-- Active Demolab Streak Stats -->
<img src="https://streak-stats.demolab.com/?user=berkelmali&theme=tokyonight&hide_border=true" alt="Berk's GitHub Streak" />

</div>

---

<div align="center">

📫 **Let's connect and build something extraordinary!**  
[LinkedIn](https://linkedin.com/in/berkelmali) · [Email](mailto:berk9elmali9@gmail.com) · [GitHub](https://github.com/berkelmali)

<br/>

*Designed & maintained with care by [@berkelmali](https://github.com/berkelmali)*

</div>
