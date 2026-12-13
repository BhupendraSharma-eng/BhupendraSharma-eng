# Bhupendra Sharma

> *I build agentic AI systems and the infrastructure that keeps them running.*

---

## What I do

I build systems where AI agents do real work — tool-calling, memory, multi-provider orchestration — and the pipelines and infra underneath that make them dependable.

Right now that's:
- **morphy** — an Android home screen with no icon grid. You say what you want, an AI agent does it, drawing native UI when it needs to show you something.
- **scout ROM bring-up** — LineageOS for Motorola Edge 60 Fusion (scout), from device tree to bootable build.
- **Scout Drop** — AirDrop that actually lives in the OS: system app + daemon + AWDL Wi-Fi driver, phone-to-iPhone.

What pulls me in is reliability: how agents fail, how ROMs fail to boot, and what it takes to make them work in the real world, not just in a demo.

---

## Featured builds

### 1. [morphy](https://github.com/BhupendraSharma-eng/morphy) — say it, done
An Android home screen with no icon grid: an AI agent that draws native UI, operates apps, screens urgent messages and handles replies.
- Kotlin · Jetpack Compose · Material 3 Expressive
- Agent-drawn UI (`render_ui`), ask-with-UI (`ask_user`), operator mode via AccessibilityService, auto-replies, emergency triage, activity log
- Two brains like people think: fast decision model for triage + LLM for conversation and planning

### 2. [scout LineageOS bring-up](https://github.com/motorola-scout/android_scout_lineage_bringup) — Moto Edge 60 Fusion custom ROM
LineageOS 23.2 / 24.0 (Android 16/17) bring-up for Motorola Edge 60 Fusion (`scout`, XT2503, MediaTek Dimensity 7400 / mt6878) on stock firmware `A17VCH.41-15`.
- Device tree, vendor blobs, kernel workflow, local manifests, patch series, build scripts, install guide
- Org: [motorola-scout](https://github.com/motorola-scout) — device + kernel + proprietary vendor + frameworks/base + Launcher3 forks

### 3. [Scout Drop](https://github.com/motorola-scout/android_packages_apps_ScoutDrop) — AirDrop on Android, built into the OS
Ground-up AirDrop-compatible stack integrated deep into the scout ROM — not a sideloaded app, a platform feature.
- System app (`android_packages_apps_ScoutDrop`, Java, `system_ext` priv-app) + native daemon (`scoutdropd` in [owly](https://github.com/motorola-scout/owly) fork) + AWDL-enabled MediaTek gen4m Wi-Fi driver (`android_kernel_modules_wlan_core_gen4m`) + frameworks/base + av integration
- Talks Apple's AWDL / AirDrop flow phone-to-iPhone, staged from daemon to UI over a socket protocol

### 4. [AE-MCP](https://github.com/BhupendraSharma-eng/AE-MCP) — After Effects, minus the clicking
A model-agnostic Model Context Protocol server exposing 90+ tools for After Effects automation, separating agent reasoning from application execution.

### 5. [Hinglish Subtitle Pipeline](https://github.com/BhupendraSharma-eng/hinglish-subtitle-pipeline) — code-mixed audio to karaoke subs
Fault-tolerant pipeline for Hindi-English audio: ASR, Gemini-based semantic correction, idempotent retries, staged batch execution.

> Also: [AI-Launcher](https://github.com/BhupendraSharma-eng/AI-Launcher) (30+ tools, persistent memory, Claude/Gemini/OpenAI/Ollama) — the predecessor that morphed into morphy. And [Hindi Video Module Analyzer](https://github.com/BhupendraSharma-eng/hindi-video-module-analyzer) for educational video breakdowns.

---

## How I build

I don't start with code. I start with system design.

Before implementation, I map the moving parts and design around how they behave under real load — provider outages, malformed inputs, retries, concurrency, failed boots.

That's why my projects ship with schema-validated stages, fault-tolerant batch execution, and bounded concurrency rather than happy-path glue code.

---

## Under the abstraction

I'm a systems person. I run a Proxmox homelab with VFIO GPU passthrough, maintain a [Hackintosh EFI](https://github.com/BhupendraSharma-eng/EFI-OpenCore-Macmini7-1), and live in the terminal.

Currently going deeper into **Kubernetes, Go, and GPU infrastructure** — where AI systems meet real hardware.

---

*Based in Bhopal, India · BCA (AI specialization), class of 2028.*

*GitHub: [@BhupendraSharma-eng](https://github.com/BhupendraSharma-eng) · LinkedIn: [bhupendra-sharma-ai](https://www.linkedin.com/in/bhupendra-sharma-ai/)*
