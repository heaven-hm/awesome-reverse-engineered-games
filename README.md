# Awesome Reverse-Engineered Games 🎮🧠

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](LICENSE)
[![GitHub heaven-hm](https://img.shields.io/badge/GitHub-heaven--hm-blue?logo=github)](https://github.com/heaven-hm)
[![Author IGI Proz](https://img.shields.io/badge/Author-IGI%20Proz-green)](mailto:igiproz.hm@gmail.com)
[![Status Documentation](https://img.shields.io/badge/Docs-Markdown%20Knowledge%20Base-orange)](docs/)

A curated list and comprehensive guide of **awesome reverse-engineered, decompiled, and rebuilt games** powered by AI models and agentic tools (Claude Code, OpenAI Codex, IDA Pro, Ghidra, Radare2 MCPs, and custom emulators).

---

## Contents

- [Overview](#overview)
- [Summary Matrix](#summary-matrix)
- [Game Profiles and AI Achievements](#game-profiles-and-ai-achievements)
- [Tools](#tools)
- [Documentation](#documentation)
- [Companion Projects](#companion-projects)

---

## Overview

Modern game reverse engineering combines classical binary analysis (static disassembly, dynamic debugging, memory hooking) with modern AI agentic workflows and Large Language Models (LLMs). This repository serves as a centralized collection of documentation, case studies, and research notes covering:

1. **AI-Augmented Decompilation**: Prompt engineering, context injection, and structural recovery from raw Ghidra/IDA/Radare2 pseudocode.
2. **MCP (Model Context Protocol) Integration**: Connecting AI agents directly to **Ghidra**, **IDA Pro**, and **Radare2** for real-time querying, symbol renaming, and type propagation.
3. **Binary File Format Reconstruction**: Using heuristics and AI pattern matching to decode proprietary 3D models, textures, animations, archives, and level scripts.
4. **Dynamic Memory & State Forensics**: Hooking game loops, locating entities, tracking vtables, and mapping gameplay states.
5. **Bytecode & Virtual Machine Reversing**: Disassembling and interpreting proprietary game scripting engines.
6. **Game Engine Modernization**: Re-implementing legacy rendering, audio, and physics pipelines in modern C++ / C# / Vulkan / OpenGL.

---

## Summary Matrix

| Project | Genre | Tools Used | Methodology & Highlights | Result | Time Taken |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 🏆 **[IGI Reversed](https://github.com/heaven-hm/project-igi-reversed)** (2000) — ⭐ *featured project* | Tactical Stealth FPS | Multi-agent AI (Claude Code / Codex / Capy) + Ghidra + radare2 + Kuna + Unicorn + Capstone | 2,862 of 5,724 functions (50.0%) rebuilt as native C11 beside the recompiled guest; every native carries a differential test, a pinned golden vector and a review record; fail-closed verification gate with a 14-level live hybrid sweep | Hybrid mode playable on all 14 levels | ~1 month |
| [IGI Recomp](https://github.com/HenryKun55/igi-recomp) (2000) | Tactical Stealth FPS | Custom AOT Recompiler + Unicorn + Capstone + FFmpeg | Ahead-of-Time (AOT) static binary recompilation of retail `IGI.exe` to portable C. Direct3D 7 translated to modern OpenGL; Indeo 5 AVI cutscenes via FFmpeg. | 100% playable native ports on macOS (Apple Silicon ARM64), PS Vita, and PC at uncapped 60+ FPS. | Completed |
| [IGI-RE](https://github.com/slickdaddyy/IGI-RE) (2000) | Tactical Stealth FPS | Ghidra + IDA Pro | Reverse engineering and decompilation targeting the original Project I.G.I. binary. | Function recovery, disassembled game logic analysis, and file format documentation. | In progress |
| [OpenIGI](https://openigi.com) (2000) | Tactical Stealth FPS | Claude Code + Codex + IDA Pro + Ghidra + Radare2 MCP | Decompiled stripped x86 engine, QVM script VM, MEF meshes, terrain LOD & AI perception via MCP agents. | Complete open-source engine reimplementation (.NET / OpenGL / Vulkan). | 1 month |
| [IGI 2 Decomp](https://github.com/ShahriyarB/igi2-decomp) (2003) | Tactical Stealth FPS | IDA Pro + Ghidra | Disassembly analysis, structure recovery, and engine subsystems decompilation targeting the I.G.I.-2: Covert Strike executable. | Recovered game structures, weapon handlers, and mission subsystem documentation. | In progress |
| [Legends of Future Past](https://github.com/jonradoff/lofp) (1992) | Multiplayer Online MUD / RPG | Claude Code | Reverse-engineered proprietary scripts, GM manuals & 1996 recordings without source code. | Full Go engine + React + WebSocket + MongoDB rebuild (2,273 rooms, 1,990 items). | One weekend |
| [SkyRoads](https://classicreload.com/skyroads.html) (1993 DOS) | Futuristic 3D Racer / Flyer | Codex | Analyzed raw binary EXE only, disassembled code, built custom software renderer in Rust. | Working native Rust port running on modern OS. | ~6 hours |
| [Disney Infinity 1.0](https://mindstream.news/disney-infinity-ai-mod) (2013) | Commercial Toys-to-Life | Claude Code (Opus) | Traced call graphs in symbol-stripped binary, found 13 character validation checks, generated binary patches. | Universal character unlock mod (unsolved for a decade). | < 24 hours |
| [Chromatron](https://news.ycombinator.com/item?id=43048999) (~2005) | Laser / Mirror Logic Puzzle | Claude Code + Cursor + Ghidra | Decompiled legacy WinXP / PowerPC binaries via GhidrAssistMCP to modern targets. | Native Apple Silicon + WebAssembly ports. | Iterative |
| [Weltendämmerung](https://github.com/adolfintel/weltendaemmerung) (1980s C64) | Turn-based Strategy | Claude Code (Opus 4.5) | Spec-driven reverse engineering from 6502 machine code to modern web stack. | 1:1 accurate web browser port. | 3 days |
| [Tomba!](https://1379.tech) (PS1) | 2.5D Action Platformer | Claude Code + Ghidra + PCSX-Redux | Created a MIPS-to-C++ static recompiler through an iterative agentic feedback loop. | Native Windows port with cutscenes, audio, combat & menus. | ~3 weeks |
| [Era Online](https://era-online-forever.com) (1999) | MMORPG (Visual Basic 6) | Claude Code | Autonomous exploration of client binary and protocol; built extraction tools and modern server. | Full resurrection of the classic 1999 MMORPG. | Short |
| [Keypad Era](https://github.com/xianliflc/java_port_games) (2000s J2ME) | Java phone RPG / Action | Claude + Grok + Godot | Old Java (J2ME) phone games rebuilt in Godot, with HD remasters, bug fixes and new content. More languages are planned. Code is mostly AI-written; port source is not public. Windows, macOS, Linux, Android and web. [Download or play online](https://xianliflc.github.io/java_port_games/index.en.html) | 6 games listed, 4 playable, 2 finished | In progress |

---

## Game Profiles and AI Achievements

### 1. 🏆 [IGI Reversed (2000)](https://github.com/heaven-hm/project-igi-reversed)
* **What the Game Is**: The 2000 tactical stealth FPS *Project I.G.I.: I'm Going In* (Innerloop Studios), retail US v1.0.
* **Repository:** [https://github.com/heaven-hm/project-igi-reversed](https://github.com/heaven-hm/project-igi-reversed)
* **Author:** [@heaven-hm](https://github.com/heaven-hm)
* **Approach:** A crew of AI agents reconstructs the stripped x86 executable as readable C11, function by function, next to a recompiled guest that stays as the fallback. Each native is admitted only with retail disassembly evidence, a Unicorn differential test, a golden vector pinned to the executable's SHA-256, and a review record — enforced by a fail-closed verification gate.
* **Results (v0.3.0):** **2,862 of 5,724 functions (50.0%) now run as native C11** — a 67% jump over the 1,713 native functions of the previous release — with **14/14 levels reaching gameplay in hybrid mode** on a 90-second live soak per level.
* **Highlights:**
  * Hybrid execution: native C11 bodies for half the executable, recompiled x86 for the rest, validated side by side against the retail binary.
  * Live verification is part of the gate: a Python harness drives the real game through all 14 levels with scripted human-like input (movement, fire, weapon switches, cheat keys) and fails on any crash or fatal dispatch.
  * Automated Unicorn replay of recorded live play states — 80 captured states, 76 symbols — so a wrong native body turns CI red without launching the game.
  * 1,235 independently VERIFIED natives, a 2,627-record review ledger, and a per-native active-test debt register whose ceiling only falls.

### 2. 🎮 Project I.G.I.: I'm Going In (IGI 1 - 2000)
* **What the Game Is**: A milestone tactical stealth first-person shooter powered by Innerloop Studios' proprietary JSF flight and 3D simulation engine.
* **Key Reverse Engineering & Recompilation Projects**:
  * **[IGI Recomp (Static Recompilation)](https://github.com/HenryKun55/igi-recomp)**
    * **Repository:** [https://github.com/HenryKun55/igi-recomp](https://github.com/HenryKun55/igi-recomp)
    * **Author:** [@HenryKun55](https://github.com/HenryKun55)
    * **Approach:** Ahead-of-Time (AOT) static binary recompilation of retail `IGI.exe` to portable C.
    * **Platforms:** macOS (native Apple Silicon ARM64), PlayStation Vita, and PC.
    * **Features:** Full 100% playable game logic, 60+ FPS uncapped framerates, widescreen support, Direct3D 7 to modern OpenGL translation, and native Indeo 5 AVI cutscene playback via FFmpeg.
  * **[IGI-RE (Decompilation)](https://github.com/slickdaddyy/IGI-RE)**
    * **Repository:** [https://github.com/slickdaddyy/IGI-RE](https://github.com/slickdaddyy/IGI-RE)
    * **Author:** [@slickdaddyy](https://github.com/slickdaddyy)
    * **Approach:** Reverse engineering and decompilation project targeting the original Project I.G.I. executable.
    * **Features:** Function recovery, file format documentation, and disassembled game logic analysis.
  * **[OpenIGI (Clean-Room Engine Reimplementation)](https://github.com/OpenIGI/OpenIGI)**
    * **Repository:** [https://github.com/OpenIGI/OpenIGI](https://github.com/OpenIGI/OpenIGI)
    * **Author:** [@ShahriyarB](https://github.com/ShahriyarB)
    * **Approach:** Multi-agent AI (Claude Code & Codex) connected to IDA Pro, Ghidra, and Radare2 MCP servers decompiled stripped x86 binaries in one month. The agents reconstructed the QVM bytecode virtual machine, MEF 3D meshes, continuous terrain LOD renderer, and soldier AI perception raycasting into a full open-source C#/.NET engine reimplementation.
* **Links**: [IGI Recomp](https://github.com/HenryKun55/igi-recomp) · [IGI-RE](https://github.com/slickdaddyy/IGI-RE) · [3D Editor](https://github.com/heaven-hm/project-igi-editor) · [QVM Converter](https://github.com/heaven-hm/project-igi-converter) · [Video Showcase](https://www.youtube.com/watch?v=UaLWHrA1Vhk)

### 3. 🎯 I.G.I.-2: Covert Strike (IGI 2 - 2003)
* **What the Game Is**: The direct sequel to Project I.G.I., featuring enhanced tactical stealth mechanics, squad AI, thermal vision, and expanded missions across Eastern Europe and China.
* **Key Reverse Engineering Project**:
  * **[IGI 2 Decomp (Decompilation)](https://github.com/ShahriyarB/igi2-decomp)**
    * **Repository:** [https://github.com/ShahriyarB/igi2-decomp](https://github.com/ShahriyarB/igi2-decomp)
    * **Author:** [@ShahriyarB](https://github.com/ShahriyarB)
    * **Approach:** Reverse engineering and decompilation project targeting the *I.G.I.-2: Covert Strike* executable.
    * **Features:** Disassembly analysis, structure recovery, and engine subsystems documentation.
* **Links**: [IGI 2 Decomp Repo](https://github.com/ShahriyarB/igi2-decomp) · [OpenIGI Multi-Game Engine](https://github.com/OpenIGI/OpenIGI)

### 4. 🧙‍♂️ [Legends of Future Past (1992)](https://github.com/jonradoff/lofp)
* **What the Game Is**: A pioneering 1990s commercial Multi-User Dungeon (MUD) text-based multiplayer RPG originally hosted on CompuServe.
* **AI & RE Achievement**: With original server source code lost, creator Jon Radoff fed 1990s GM script files and gameplay logs to Claude Code. In one weekend, the AI deduced the proprietary language grammar, combat formulas, and monster AI, rebuilding the full engine in Go, React, and MongoDB across 2,273 rooms.
* **Links**: [GitHub Repository](https://github.com/jonradoff/lofp) · [Play Online](https://lofp.metavert.io) · [Postmortem Article](https://metavert.io)

### 5. 🚀 [SkyRoads (1993 DOS)](https://classicreload.com/skyroads.html)
* **What the Game Is**: A fast-paced 3D space obstacle racing game released for MS-DOS by BlueMoon Software.
* **AI & RE Achievement**: Given only the raw 16-bit DOS executable `SKYROADS.EXE`, OpenAI Codex autonomously extracted assets, disassembled x86 instructions, reverse-engineered flight and gravity physics, and synthesized a custom software rasterizer in native Rust running on modern 64-bit operating systems in ~6 hours.
* **Links**: [ClassicReload Player](https://classicreload.com/skyroads.html) · [Gameplay Video](https://www.youtube.com/results?search_query=SkyRoads+1993+DOS+gameplay)

### 6. 🦸‍♂️ [Disney Infinity 1.0 (2013)](https://mindstream.news/disney-infinity-ai-mod)
* **What the Game Is**: A commercial toys-to-life action-adventure game with physical figurines locked to specific in-game playsets.
* **AI & RE Achievement**: Claude Code analyzed the symbol-stripped commercial binary without documentation. The AI traced call graphs for `FindPlaysetForCharacter`, identified all 13 validation check sites locking characters to playsets, and generated precise binary byte patches in under 24 hours, solving a decade-old modding challenge.
* **Links**: [Modding Research](https://mindstream.news/disney-infinity-ai-mod) · [Mod Demonstration](https://www.youtube.com/results?search_query=Disney+Infinity+All+Characters+Mod)

### 7. 🔮 [Chromatron (~2005–2006)](https://news.ycombinator.com/item?id=43048999)
* **What the Game Is**: An optical puzzle game by Silver Sphere Software involving laser beams, mirrors, filters, and prisms.
* **AI & RE Achievement**: Developers paired Ghidra with Claude Code via `GhidrAssistMCP` to decompile legacy Windows XP and PowerPC Mac binaries. The AI refactored legacy assembly into clean modern C++, producing fully playable native ports for Apple Silicon macOS and in-browser WebAssembly.
* **Links**: [Technical Article](https://news.ycombinator.com/item?id=43048999) · [Gameplay Walkthrough](https://www.youtube.com/results?search_query=Chromatron+laser+puzzle+game)

### 8. ⚔️ [Weltendämmerung (1980s C64)](https://github.com/adolfintel/weltendaemmerung)
* **What the Game Is**: A classic turn-based fantasy grand strategy game developed for the Commodore 64 home computer.
* **AI & RE Achievement**: Using a spec-driven reverse engineering approach, Claude Code (Opus 4.5) disassembled 6502 machine code, converted hardware-level VIC-II graphics and memory-mapped states into abstract specifications, and generated a complete 1:1 modern web browser port in just 3 days.
* **Links**: [GitHub & Web Port](https://github.com/adolfintel/weltendaemmerung) · [C64 Gameplay Video](https://www.youtube.com/results?search_query=Weltendaemmerung+C64)

### 9. 🐷 [Tomba! (1997 PS1)](https://1379.tech)
* **What the Game Is**: A beloved 2.5D side-scrolling platformer/adventure game developed by Whoopee Camp for the Sony PlayStation 1.
* **AI & RE Achievement**: Developer Matthew Stanley used Claude Code with Ghidra and a PCSX-Redux MCP server to build a MIPS-to-C++ static recompiler in 3 weeks. The resulting native Windows port boots retail game assets, renders FMV cutscenes, and runs gameplay with authentic physics and audio.
* **Links**: [Technical Writeup](https://1379.tech) · [PCSX-Redux](https://github.com/grumpycoders/pcsx-redux) · [PS1 Longplay](https://www.youtube.com/results?search_query=Tomba+PS1+gameplay+longplay)

### 10. 🛡️ [Era Online (1999)](https://era-online-forever.com)
* **What the Game Is**: A vintage 2D isometric multiplayer online role-playing game (MMORPG) originally built in Visual Basic 6.
* **AI & RE Achievement**: Claude Code autonomously analyzed legacy VB6 binaries and undocumented network packet streams, built extraction tools for sprites and tile maps, and refactored the entire client-server codebase into modern C# and Blazor WebAssembly running seamlessly in modern web browsers.
* **Links**: [Era Online Portal](https://era-online-forever.com) · [Modernization Overview](https://claude.com) · [Gameplay Video](https://www.youtube.com/results?search_query=Era+Online+1999+MMORPG)

---

## Tools

- [Ghidra](https://ghidra-sre.org) - Software reverse engineering framework developed by the NSA.
- [IDA Pro](https://hex-rays.com/ida-pro) - Multi-processor disassembler and Hex-Rays decompiler.
- [Radare2](https://rada.re/n/radare2.html) - Open-source binary analysis framework, disassembler, and command-line hex editor.
- [x64dbg](https://x64dbg.com) - Open-source x64/x32 debugger for Windows.
- [Cheat Engine](https://www.cheatengine.org) - Open-source development environment focused on memory scanning, debugging, and runtime modification.
- [PCSX-Redux](https://github.com/grumpycoders/pcsx-redux) - PlayStation 1 emulator with debugging, scripting, and OpenBIOS support.
- [Kaitai Struct](https://kaitai.io) - Declarative binary format parsing and struct specification language.
- [ImHex](https://imhex.werwolv.net) - Hex editor designed for reverse engineers, programmers, and binary researchers.
- [Claude Code](https://github.com/anthropics/claude-code) - Agentic command-line AI coding assistant by Anthropic.

---

## Documentation

- [AI Reverse Engineering Guide](https://github.com/heaven-hm/awesome-reverse-engineered-games/blob/main/docs/01_introduction.md) - Introduction to reverse engineering workflows assisted by large language models.
- [Static Analysis and Decompilation](https://github.com/heaven-hm/awesome-reverse-engineered-games/blob/main/docs/02_static_analysis_and_decompilation.md) - Workflows for decompilation, symbol recovery, and type restoration.
- [Dynamic Analysis and Memory](https://github.com/heaven-hm/awesome-reverse-engineered-games/blob/main/docs/03_dynamic_analysis_and_memory.md) - Techniques for runtime memory scanning, pointer tracing, and function hooking.
- [File Format Reconstruction](https://github.com/heaven-hm/awesome-reverse-engineered-games/blob/main/docs/04_file_format_reconstruction.md) - Methodology for decoding proprietary 3D meshes, textures, and archive containers.
- [Bytecode and Scripting Engines](https://github.com/heaven-hm/awesome-reverse-engineered-games/blob/main/docs/05_bytecode_and_scripting_engines.md) - Analysis of custom virtual machines, opcode dispatchers, and bytecode compilation.
- [Ghidra and AI Workflows](https://github.com/heaven-hm/awesome-reverse-engineered-games/blob/main/docs/06_ai_prompts_and_ghidra_workflows.md) - Automation scripts and reusable prompt templates for binary analysis.
- [Game Engine Preservation](https://github.com/heaven-hm/awesome-reverse-engineered-games/blob/main/docs/07_game_engine_preservation.md) - Architectural patterns for building modern source ports and level editors.
- [Documented Rebuild Projects](https://github.com/heaven-hm/awesome-reverse-engineered-games/blob/main/docs/09_documented_ai_reverse_engineering_projects.md) - Comprehensive catalog of game rebuild and decompilation case studies.
- [MCP Architecture](https://github.com/heaven-hm/awesome-reverse-engineered-games/blob/main/docs/10_mcp_reverse_engineering_architecture.md) - Overview of Model Context Protocol integration with binary analysis environments.
- [Ghidra MCP Server](https://github.com/heaven-hm/awesome-reverse-engineered-games/blob/main/docs/11_ghidra_mcp_setup_and_workflows.md) - Setup guide for connecting language models directly to the Ghidra decompiler.
- [IDA Pro MCP Server](https://github.com/heaven-hm/awesome-reverse-engineered-games/blob/main/docs/12_ida_pro_mcp_setup_and_workflows.md) - IDAPython server configuration for Hex-Rays decompiler tool calling.
- [Radare2 MCP Workflows](https://github.com/heaven-hm/awesome-reverse-engineered-games/blob/main/docs/13_radare2_r2pipe_mcp_workflows.md) - Headless binary analysis, control flow extraction, and emulation via r2pipe.
- [Universal Decompilation Prompts](https://github.com/heaven-hm/awesome-reverse-engineered-games/blob/main/docs/14_universal_ai_decompilation_prompts.md) - Reusable prompt templates for 3D mathematics, physics, and entity loops.

---
