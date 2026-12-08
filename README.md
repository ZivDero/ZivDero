# Kirill Andriiashin

I'm a **C++ gameplay and engine programmer**. I co-lead [OpenTS](https://github.com/OpenTS-Developers/OpenTS), an open-source rebuild of the *Tiberian Sun* engine, and lead [Vinifera](https://github.com/Vinifera-Developers/Vinifera), an engine extension that adds gameplay systems and modding features. By day, I'm a C#/.NET software engineer with over three years of commercial experience.

📍 Moscow · open to relocation · [kirill.andriiashin@gmail.com](mailto:kirill.andriiashin@gmail.com)

---

<p align="center">
  <a href="https://github.com/OpenTS-Developers/OpenTS"><img src="https://raw.githubusercontent.com/OpenTS-Developers/.github/main/assets/opents-logo.png" alt="OpenTS" width="380"></a>
</p>

**[OpenTS](https://github.com/OpenTS-Developers/OpenTS)**: co-lead & lead developer · C++20, CMake · Mar 2024–present

A standalone, open-source rebuild of the *Command & Conquer: Tiberian Sun* engine, made by a core team of two.
- [Released](https://github.com/OpenTS-Developers/OpenTS/releases) in August 2026 and playable: campaigns, skirmish, save/load and LAN. 650+ stars.
- Reconstructed game logic and data structures from x86 binaries. We've matched about 11,150 functions. The overall instruction-level match is about 98%.
- **Rendering & platform:** replaced DirectDraw with a bgfx renderer that runs on Direct3D 11/12, Vulkan and OpenGL, and moved the window and input to SDL3.
- **Audio:** wrote a new audio engine. It has its own 64-voice, 48 kHz mixer with ramped levels and soft clipping, streams WAV, OGG, FLAC, MP3 and the original AUD format, and keeps movie audio in sync.
- **UI:** built an RmlUi + Dear ImGui interface layer and moved the game's menus, dialogs, tooltips and objectives screen onto it.
- **Gameplay & modding:** shipped dozens of features, among them transports that carry vehicles, a diplomacy panel with shared unit control between allies, and weapons and theaters declared in the rules files.

<p align="center">
  <a href="https://github.com/Vinifera-Developers/Vinifera"><img src="https://i.imgur.com/whXZZOp.png" alt="Vinifera" width="460"></a>
</p>

**[Vinifera](https://github.com/Vinifera-Developers/Vinifera)**: project lead · C++ · Jun 2024–present

An engine extension for *Tiberian Sun* that adds new gameplay systems and fixes engine bugs.
- Redesigned the production sidebar into tabs for structures, infantry, vehicles and aircraft, reworked the queue controls, and separated the UI from game state.
- Extended the mission trigger system with integer variables and new actions and events. Ported carrier and missile-launcher mechanics from *Red Alert 2*.
- Built Dear ImGui tools for inspecting live game state. I run code review and technical design, and work with mod authors and testers.

<p align="center">
  <img src="assets/vinifera-sidebar.png" alt="Vinifera's tabbed production sidebar, one panel per tab" width="702"><br>
  <sub>The tabbed sidebar in Dawn of the Tiberium Age, which runs on Vinifera.</sub>
</p>

---

### Other projects

- **[diffzilla](https://github.com/OpenTS-Developers/diffzilla)** (C++, Qt): a desktop and CLI tool for comparing rebuilt 32-bit Windows binaries against the originals and tracking matching progress by function, data and module.
- **[World-Altering Editor](https://github.com/CnCNet/WorldAlteringEditor)** (C#): built *Connected Tiles*, an A\*-based tool that lays compatible terrain tiles along a drawn path. Also wrote voxel vehicle rendering with lighting and independent turret/barrel transforms.
- **[Phobos](https://github.com/Phobos-developers/Phobos)** (C++): senior maintainer since 2025. Adapted the extension architecture and minidump crash diagnostics for *Yuri's Revenge*.
### Skills

**Languages:** C++, C#, Python, SQL<br>
**Areas:** gameplay and engine development, desktop UI, developer tools, crash diagnostics, x86 reverse engineering<br>
**Stack:** C++20, .NET, Qt, Dear ImGui, RmlUi, CMake, GitHub Actions, IDA Pro
