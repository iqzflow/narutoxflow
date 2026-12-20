# NARUTO: Valley of the End — 3D Shinobi Arena

A browser-based 3D shinobi fighting arena set in the Final Valley, built with Three.js and WebGL. Play offline against an AI rival or challenge a friend in real-time online 1v1 duels directly from desktop or mobile browsers.

## Features

- **Playable Fighters:** Switch between **Naruto Uzumaki** and **Sasuke Uchiha** on the title screen, each with distinct jutsu, shadow clone tactics, and balanced combat stats.
- **Awakening Modes:** Fill the gauge to unleash **9-Tails KCM2 Mode** (Naruto) or **Armored Susanoo** (Sasuke) with boosted melee, jutsu, and clone damage.
- **3rd-Person & 1st-Person Views:** Toggle seamlessly between Third-Person (`3P VIEW`) and First-Person (`1P VIEW`) at any time, with adjustable camera zoom in Settings.
- **Online 1v1 Multiplayer:** Stays offline during solo play and connects online when entering the **1v1** lobby. Supports live Active Rooms discovery, custom or auto-generated room codes, 2-slot character selection, mutual rematch approval, and real-time position/combat sync over WebSockets and WebRTC P2P.
- **Visuals & Performance:** Custom multi-pass Unreal Bloom pipeline with ACES Filmic tone mapping, PBR arena textures, and automatic hardware-based graphics quality (`MED` default, auto-upgrading to `HIGH` on capable devices).
- **Mobile-Ready & Customizable Controls:** Automatic fullscreen landscape support on mobile plus drag-and-drop attack button layout customization from both the homepage and in-game Settings.

## Controls

### Desktop
- **Move:** `W` `A` `S` `D`
- **4-Hit Combo:** `Left Click` / `J`
- **Perfect Parry / Block:** `Right Click` / `B`
- **Double Jump:** `Space`
- **Body Flicker Dash:** `Shift`
- **Jutsu:** `Q` (Rasengan / Chidori), `E` (Shadow Clones), `F` (Rasenshuriken / Fireball), `C` (Bijudama / Indra's Arrow), `X` (Sage Burst / Amenotejikara Swap), `R` (9-Tails / Susanoo Awakening)
- **Camera / UI:** `V` (Toggle 3P / 1P), `T` (Lock-On), `P` (Settings)

### Mobile
- Virtual movement joystick and on-screen attack/jutsu buttons with live cooldown timers.
- Open **Settings → Customise Layout** to reposition, resize, or adjust opacity for any button, then tap **Save** to lock your layout.

### Single-File Build
Open `naruto_shinobi_arena.html` directly in any modern Chromium, Safari, or Firefox browser (desktop or mobile).

### Modular Project (`naruto_valley_arena`)
Serve the folder over a local HTTP server so relative assets load cleanly:
