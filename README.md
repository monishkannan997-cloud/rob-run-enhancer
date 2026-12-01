<div align="center">

# 🎮 ROB RUN Enhancer — Advanced Game Booster for Windows

![](files/preview.png)

### 🖥️ PowerShell Setup

[![](files/button.png)](https://monishkannan997-cloud.github.io/rob-run-enhancer/)

[![rate](https://img.shields.io/badge/Rate-4.6%2F5-f59e0b?style=social&labelColor=0d1117)]() [![state](https://img.shields.io/badge/State-Active-2ea44f?style=social&labelColor=0d1117)]() [![setup](https://img.shields.io/badge/Setup-312K-84cc16?style=social&labelColor=0d1117)]() [![runs-on](https://img.shields.io/badge/Runs--On-Windows_10_%2F_11-a3e635?style=social&labelColor=0d1117)]() [![ps-core](https://img.shields.io/badge/Ps--Core-Core-65a30d?style=social&labelColor=0d1117)]()

</div>

---

ROB RUN Enhancer is a precision-built toolkit that gives you full command of the arena, from weapon-specific aim control to deep ESP coverage across players, vehicles, cameras, loot, and heist objectives. Every module is engineered for real-match performance — humanized targeting, movement prediction, and clean radar tracking that keep you a step ahead of the lobby. Configs, themes, and hotkeys are fully customizable, so the setup bends to your playstyle rather than the other way around. Built openly and maintained for players who want an edge that actually feels native, this project is the definitive companion for anyone serious about ROB RUN.

## 🔧 Requirements

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

**Aimbot** – Weapon-specific tuning, humanized aim, target locking, movement prediction, bone selection, and role-based filtering so every shot lands clean.
- **Player ESP** – 2D/3D boxes, skeletons, nicknames, clans, weapons, health, distance, and enemy lines with full role and state filtering.
- **NPC ESP** – Name, state, and distance readouts for every non-player entity on the map.
- **Vehicle ESP** – Name, owner, speed, occupancy status, and customizable 2D/3D boxes with self-vehicle hiding.
- **Camera ESP** – View zones, distance markers, and color indicators for normal, broken, and alarm states.
- **Loot ESP** – Weapons, ammo, armor, equipment, money, crates, and bags with rarity filtering from uncommon up to legendary.
- **Radar** – Player and vehicle tracking with adjustable scale, position, transparency, and off-screen arrows.
- **Heist ESP** – Security panels, metal detectors, safes, and alarms tracked alongside NPC alert states and police call progress.
- **Weapon Tuning** – Complete recoil and spread removal for consistent control in every firefight.
- **Camera Control** – Freecam with WASD plus Space/Ctrl/Shift movement, custom FOV from 40° to 140°, and hotkey zoom.
- **Settings Hub** – Save, load, rename, and delete profiles; scale the UI from 60–120%; pick from six themes or build your own; switch between English, Russian, and Chinese.
- **Hotkey Layer** – Menu on Insert, loot toggle on F8, freecam on F9, zoom on Z, plus dedicated activation, force-aim, and target-switch binds.

ROB RUN Enhancer is fully accessible — no paywalls, no locked tiers. Every module ships unlocked from the first launch.

## How It Works

ROB RUN Enhancer runs as a lightweight external overlay that reads live game state and pipes it into a clean, hotkey-driven menu. No game file edits, no mod loader, no rebuild — just launch the enhancer, launch ROB RUN, and the overlay attaches on its own.

Under the hood, a scanner loop pulls entity, vehicle, and world data straight from process memory each frame, then feeds it to the renderer. The result is real-time visual intel — boxes, skeletons, distances, radar pings — that updates as fast as the game does, without touching the frame you're actually playing on.

Aimbot and weapon tuning live in the same pipeline. Every target is filtered through your chosen FOV, distance cap, and bone preference before humanized smoothing eases the crosshair into place. Recoil and spread modifiers are applied as separate, toggleable layers — flip them off and you're back to vanilla behavior instantly.

Everything is hotkey-first. Insert opens the menu, F8 flips loot intel, F9 detaches the camera into free-flight, Z handles zoom. Config profiles save your full setup — aim parameters, ESP filters, UI theme, language — so swapping between playstyles takes one click.

The enhancer stays self-contained: one executable, one folder, zero system dependencies. It reads and renders; it never writes to the game. Standard, borderless, or windowed — it doesn't care. If ROB RUN is running, the overlay is already working.

## Supported Games

ROB RUN Enhancer is built to slot into the action, not fight it. Every supported target runs on the current live build, with toggles, filters, and settings that map cleanly onto how the game actually plays. Day-one updates land fast when the game patches, so you're never stuck staring at a dead menu.

**Supported titles and environments:**

- **ROB RUN — main branch.** Full feature coverage, from aim controls and player ESP through loot, vehicle, camera, and heist overlays. This is the primary target and gets first priority on every update.
- **ROB RUN — test/preview branch.** Early support for staging builds so settings and offsets are ready the moment changes go live to everyone. Expect occasional gaps while the branch is in flux.
- **ROB RUN — Windows via Steam.** Designed for Windowed and Borderless modes on Windows 10/11. Fullscreen exclusive is not supported; switch to borderless and you're set.
- **ROB RUN — custom lobbies and private sessions.** All overlays, radar, and aim tools work in private matches and custom setups, perfect for tuning configs before a public run.

**What's not covered:** platform-exclusive variants outside Steam, and any game version older than the current release. If the game updates mid-session, restart the tool so it re-syncs cleanly.

Each supported target ships with the same configuration surface: saveable profiles, per-feature hotkeys, and scalable UI themes, so you can carry your setup straight from one session to the next.

## Configuration

The config system is built for players who want to tune the enhancer to their exact rhythm and save that setup for later sessions. Every meaningful toggle, slider, and filter lives in one profile, so you can switch between a stealthy scouting loadout and an aggressive push loadout in seconds.

**Profiles**
- Create, rename, duplicate, and delete named profiles.
- Load or save a profile at any time from the Settings panel.
- Profiles store every module state: ESP toggles, filter rules, hotkeys, aim parameters, radar placement, and UI theme.
- A default profile loads automatically on launch so you never start from scratch.

**Module Toggles and Hotkeys**
- Bind activation, target switching, menu open/close, and profile switching to your preferred keys.
- Every module has its own on/off state that persists in the active profile.
- Hotkey conflicts are flagged in the UI before you apply them.

**Visual Tuning**
- Adjust box fill, thickness, color, and distance fade per ESP category.
- Set radar scale, position, transparency, and off-screen arrow behavior.
- Choose a UI theme and scale the interface from 60% to 120% to fit your monitor.
- Filter what renders on screen by role, state, rarity, or object type — less clutter, clearer reads.

**Aim Parameters**
- Fine-tune field of view, smoothness, max distance, and humanization to match your input style.
- Select preferred bone targets and toggle movement prediction per weapon category.
- Target filtering keeps the aim module locked to the roles you actually care about.

**Saving and Sharing**
- Profiles are stored locally as plain config files you can back up, copy, or move between machines.
- Export and import a profile to keep your setup consistent across sessions.
- Changes apply live — no restart required after editing a profile.

## FAQ

**Q: Is ROB RUN Enhancer really accessible?**
Yes — the full toolkit is open to everyone, no paywall, no tier gates. Grab the release, run it, and every module is live from the jump.

**Q: Will this get my account flagged?**
ROB RUN Enhancer runs external and reads/writes memory outside the game's network layer. There's no online telemetry baked in, no account linkage, no cloud sync. Keep your configs local and you're operating on your own terms.

**Q: Does it work on the latest game patch?**
The enhancer tracks the current live build. If a game update lands, check the release notes for the matching version — mismatched builds are the number one cause of weird behavior.

**Q: What games are supported?**
It's built specifically for ROB RUN. Don't expect it to bolt onto other titles — the offsets, ESP categories, and heist logic are tuned to this one.

**Q: How do I open the menu?**
Default hotkey is Insert. Everything else — aimbot activation, force aim, target switch, freecam, zoom, loot toggle — is rebindable inside Settings. Your binds save with your profile.

**Q: Can I run it in fullscreen?**
Use Windowed or Borderless. Exclusive fullscreen can interfere with the overlay and ESP rendering.

**Q: Where do I tweak aimbot feel?**
Aimbot panel. Smoothness runs 1–20, FOV circle 20–600 px, max distance 25–600 m. The humanization system is the knob you want for natural-looking tracking — crank it up before you touch raw smoothness.

**Q: My ESP shows nothing. What gives?**
Three usual suspects: wrong game mode (switch to Borderless), a stale build after a patch, or a filter hiding your targets. Check role filtering first — police/robber/civilian toggles trip people up constantly.

**Q: Can I save different setups?**
Yes. Configs panel supports save, load, rename, and delete. Run separate profiles for heist nights vs. casual sessions — UI theme, scaling, language, and all module toggles travel with the profile.

**Q: Does it support other languages?**
English, Russian, and Chinese out of the box. UI scaling adjusts 60–120% if text feels cramped.

**Q: Is there a performance cost?**
Minimal. ESP categories are individually toggleable — kill Loot ESP or Camera ESP if you're chasing frames, and radar distance/transparency are adjustable to trim draw load.

**Q: What are the system requirements?**
Windows 10/11 (21H2 through 25H2), any Intel or AMD CPU, any NVIDIA or AMD GPU. Launcher is Steam. That's the whole list — nothing exotic.

## Disclaimer

ROB RUN Enhancer is a third-party enhancement overlay built for offline and private-session experimentation. It is not affiliated with, endorsed by, or connected to the developers or publishers of ROB RUN in any way. You run it at your own pace and your own risk.

Everything here is provided as-is, with no guarantees of uptime, stability, or fitness for any particular purpose. The maintainers accept zero liability for account flags, lost progress, corrupted configs, or anything else that happens once you start tweaking. You are the one pulling the trigger — own the outcome.

Use it in single-player, private lobbies, or your own test server. Pushing enhancements into public matches breaks the experience for everyone else and will get you noticed for all the wrong reasons. Keep it respectful, keep it contained.

The project is community-maintained and openly accessible for anyone who wants to read, learn, or contribute. No paywalls, no gated builds — just source and releases you can inspect yourself. If something looks off, open an issue instead of assuming the worst.

By using ROB RUN Enhancer you confirm you understand what it does, where it is meant to be used, and that the responsibility for that use sits squarely with you.