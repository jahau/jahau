
<h1 align="center">👋 Hi, I'm Jani</h1>

<p align="center">
  <b>Software Developer · AI & Automation · Open Source</b>
</p>

<p align="center">
  Building practical developer tools, AI-powered solutions,
  and open-source software.
</p>

<p align="center">
  <a href="https://jsp-it.fi">🌐 JSP-IT Solutions</a> ·
  <a href="https://github.com/JSP-IT-Solutions-Group">🏢 Organization</a> ·
  <a href="https://github.com/jahau?tab=repositories">💻 Repositories</a>
</p>

## 🚀 What I Do

- 🤖 AI platforms, automation and AI coding tools
- 💻 Software development and system integration
- 📱 React Native and cross-platform applications
- 🖥 Desktop applications and local-first tools
- 🔒 Security, infrastructure and DevOps
- 🌍 Open-source projects and developer tooling

## 🛠 Technologies

Python · TypeScript · JavaScript · Go · Rust · C# · C++ · C · PHP · Kotlin · Swift · and more

React Native · .NET · Avalonia · Qt · Tauri · Jetpack Compose · WordPress · Docker · GitHub Actions

AWS · Azure · Linux · Windows

## ⭐ Featured Open-Source Projects

Original projects I created and maintain (not forks), grouped by what they are used for.

<!-- github-projects:start -->
<!-- Generated from the public GitHub repositories of jahau by the weekly profile sync, grouped by the profile repository's groups file. Edit a description in the repository's About text and a group in the groups file; edits here are overwritten. -->

#### 🤖 AI coding agents

See what AI coding agents may do without asking, what they did in a session, whether a task's acceptance criteria are really met and what their instruction files cost, and generate project-aware instructions for them.

| Project | Description | Details |
|---------|-------------|---------|
| [Agent&nbsp;Claim&nbsp;Check](https://github.com/jahau/agent-claim-check) | Local-first, read-only CLI that checks coding-task acceptance criteria against observable evidence: Git changes, files and JUnit results | TypeScript<br>![Release](https://img.shields.io/github/v/release/jahau/agent-claim-check) |
| [Agent&nbsp;Context&nbsp;Budget](https://github.com/jahau/agent-context-budget) | Local-first .NET CLI that inventories AI coding-agent instruction files and estimates their context cost | C#<br>![Release](https://img.shields.io/github/v/release/jahau/agent-context-budget) |
| [Agent&nbsp;Permission&nbsp;Map](https://github.com/jahau/agent-permission-map) | Read-only, offline map of what your AI coding agents may do without asking — permissions and MCP servers across Claude Code, Codex, Cursor, Gemini CLI and more. | TypeScript<br>![Release](https://img.shields.io/github/v/release/jahau/agent-permission-map) |
| [Agent&nbsp;Session&nbsp;Diff](https://github.com/jahau/agent-session-diff) | Compare two AI coding-agent session exports (Claude Code, Codex CLI): file changes, commands, test runs and timing, using only what the logs record. Offline, deterministic, never executes logged commands. | Go<br>![Release](https://img.shields.io/github/v/release/jahau/agent-session-diff) |
| [AI&nbsp;Repo&nbsp;Rules&nbsp;Generator](https://github.com/jahau/ai-repo-rules-generator) | Generate project-aware instructions for AI coding agents like Codex, Claude Code and GitHub Copilot. | Python<br>![Release](https://img.shields.io/github/v/release/jahau/ai-repo-rules-generator) |

#### 🔧 Builds, CI and developer environments

Explain GitHub Actions trust boundaries, compare build outputs and development environments, keep receipts of Xcode builds and find out why commits are missing from the contribution graph.

| Project | Description | Details |
|---------|-------------|---------|
| [Build&nbsp;Footprint&nbsp;Diff](https://github.com/jahau/build-footprint-diff) | Read-only C++20 CLI that compares two build-output directories by file size, with extension and directory groups, CI size thresholds and per-pattern regression budgets | C++<br>![Release](https://img.shields.io/github/v/release/jahau/build-footprint-diff) |
| [Dev&nbsp;Env&nbsp;Receipt](https://github.com/jahau/dev-env-receipt) | Kotlin/JVM CLI that captures and compares privacy-conscious development-environment manifests, with rule-based compatibility reports | Kotlin<br>![Release](https://img.shields.io/github/v/release/jahau/dev-env-receipt) |
| [GitHub&nbsp;Contribution&nbsp;Doctor](https://github.com/jahau/github-contribution-doctor) | Diagnose why your Git commits don't appear on your GitHub contribution graph. | Python<br>![Release](https://img.shields.io/github/v/release/jahau/github-contribution-doctor) |
| [Workflow&nbsp;Trust&nbsp;Check](https://github.com/jahau/workflow-trust-check) | Read-only, offline explainer for GitHub Actions trust boundaries | Rust<br>![Release](https://img.shields.io/github/v/release/jahau/workflow-trust-check) |
| [Xcode&nbsp;Build&nbsp;Receipt](https://github.com/jahau/xcode-build-receipt) | Swift CLI that creates redacted, versioned receipts from Xcode result bundles and build settings, and compares them as Markdown reports, including build-settings drift | Swift<br>![Release](https://img.shields.io/github/v/release/jahau/xcode-build-receipt) |

#### 🖥 Systems and containers

See which containers use which Docker volumes, which processes write to disk and how much, and what your development tools and containers use of the computer's resources.

| Project | Description | Details |
|---------|-------------|---------|
| [Dev&nbsp;Resource&nbsp;Monitor](https://github.com/jahau/dev-resource-monitor) | Desktop resource monitor for developers (Rust, Tauri, TypeScript): groups processes into Docker, IDE, Node.js and database workloads with history and local alerts. | Rust<br>![Release](https://img.shields.io/github/v/release/jahau/dev-resource-monitor) |
| [Disk&nbsp;Write&nbsp;Watch](https://github.com/jahau/disk-write-watch) | Lightweight Qt 6 desktop app that flags unexpectedly high per-process disk write activity on Linux and Windows, from logical I/O counters. Read-only; never claims to measure SSD wear. | C++<br>![Release](https://img.shields.io/github/v/release/jahau/disk-write-watch) |
| [Docker&nbsp;Volume&nbsp;Inspector](https://github.com/jahau/docker-volume-inspector) | Read-only Docker volume inspector: container-to-volume mapping, unused-volume classification, sizes when available, JSON and terminal reports, snapshot diffs. Never deletes anything. | Go<br>![Release](https://img.shields.io/github/v/release/jahau/docker-volume-inspector) |

#### 🔐 Data and security

Check SQLite databases for integrity and storage problems and scan WordPress sites for common misconfigurations.

| Project | Description | Details |
|---------|-------------|---------|
| [SQLite&nbsp;Health&nbsp;Studio](https://github.com/jahau/sqlite-health-studio) | Read-only SQLite inspection desktop app (C# and Avalonia): integrity checks, foreign keys, page and freelist statistics, index observations, HTML and JSON reports. | C#<br>![Release](https://img.shields.io/github/v/release/jahau/sqlite-health-studio) |
| [WP&nbsp;Security&nbsp;Doctor](https://github.com/jahau/wp-security-doctor) | Lightweight, read-only WordPress security scanner to detect common misconfigurations, risky file permissions and potential security issues. | Python<br>![Release](https://img.shields.io/github/v/release/jahau/wp-security-doctor) |

#### 🔌 APIs and test data

Compare API responses between versions and turn recorded HTTP traffic into deterministic test fixtures.

| Project | Description | Details |
|---------|-------------|---------|
| [API&nbsp;Response&nbsp;Profiler](https://github.com/jahau/api-response-profiler) | Rust CLI that compares HTTP API response size, timing and JSON structure between application versions, with baselines, thresholds and CI-friendly exit codes. | Rust<br>![Release](https://img.shields.io/github/v/release/jahau/api-response-profiler) |
| [Fixture&nbsp;Forge&nbsp;HTTP](https://github.com/jahau/fixture-forge-http) | PHP CLI that turns explicitly supplied HAR and JSON HTTP examples into sanitized, deterministic test fixtures | PHP<br>![Release](https://img.shields.io/github/v/release/jahau/fixture-forge-http) |

#### 🎬 Release and showcase videos

Make short videos and GIFs that show a software release or a GitHub project, without accounts or cloud services.

| Project | Description | Details |
|---------|-------------|---------|
| [Release&nbsp;Reel](https://github.com/jahau/release-reel) | Local-first editor for short software release and GitHub project showcase videos. Exports MP4 and GIF with FFmpeg, no accounts or cloud services. | TypeScript<br>![Release](https://img.shields.io/github/v/release/jahau/release-reel) |

#### 📱 Everyday apps

Small offline apps for personal use, with no accounts or telemetry.

| Project | Description | Details |
|---------|-------------|---------|
| [Pocket&nbsp;Renewals](https://github.com/jahau/pocket-renewals) | Offline-first Android app (Kotlin, Jetpack Compose) for tracking subscriptions and recurring payments, with reminders and JSON backup. No accounts, no telemetry. | Kotlin<br>![Release](https://img.shields.io/github/v/release/jahau/pocket-renewals) |

#### Other published projects

| Project | Description | Details |
|---------|-------------|---------|
| [Browser&nbsp;State&nbsp;Diff](https://github.com/jahau/browser-state-diff) | DevTools panel that compares snapshots of a site's localStorage, sessionStorage and IndexedDB structure to catch storage migration regressions, built with TypeScript and React. | TypeScript<br>![Release](https://img.shields.io/github/v/release/jahau/browser-state-diff) |
| [Sample&nbsp;Library&nbsp;Index](https://github.com/jahau/sample-library-index) | Local-first desktop app that indexes, searches and finds exact duplicates in your own WAV, AIFF and FLAC sample library, built with Rust and Tauri. | Rust<br>![Release](https://img.shields.io/github/v/release/jahau/sample-library-index) |
| [Ssh&nbsp;Config&nbsp;Studio](https://github.com/jahau/ssh-config-studio) | Desktop app that inspects and diagnoses OpenSSH client configuration locally, without connecting to any host. Built with Go, Wails and TypeScript. | Go<br>![Release](https://img.shields.io/github/v/release/jahau/ssh-config-studio) |

Forks and archived repositories are not listed.

<!-- github-projects:end -->

Browse [all original repositories](https://github.com/jahau?tab=repositories&type=source). Forks of other projects are kept separately for reference and contributions: [forks](https://github.com/jahau?tab=repositories&type=fork).

### 🏢 Created by me, now at JSP-IT

I started these projects here, and my company JSP-IT Solutions develops them now.

| Project | Description |
|---------|-------------|
| [Document&nbsp;Privacy&nbsp;Studio](https://github.com/JSP-IT/document-privacy-studio) | Desktop app that shows what a Word, Excel, PowerPoint or OpenDocument file reveals before you share it. |
| [Local&nbsp;Redact&nbsp;Studio](https://github.com/JSP-IT/local-redact-studio) | Desktop app that redacts screenshots and logs before you share them. |

More business software: [JSP-IT on GitHub](https://github.com/JSP-IT).

## 📊 Open Source

I enjoy building lightweight, useful tools that solve
real developer problems.

Explore my repositories and feel free to contribute!

## 🤝 Connect

- 🌐 [JSP-IT Solutions](https://jsp-it.fi)
- 🏢 [JSP-IT GitHub Organization](https://github.com/JSP-IT-Solutions-Group)
- 💻 [All my repositories](https://github.com/jahau?tab=repositories)

---

<p align="center">
  ⭐ If you find my projects useful, consider starring a repository!
</p>
