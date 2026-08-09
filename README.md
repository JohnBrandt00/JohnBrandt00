<h1 align="center">John Brandt</h1>

<p align="center">
  Developer Team Lead by day, radio nerd and game dev by night.<br>
  C# / .NET · React / TypeScript · AI-integrated systems · Long Island, NY
</p>

---

I build things that sit close to the metal and still have a nice front end — SDR pipelines, procedural worlds, multiplayer netcode, and LLM-integrated tooling. Most of what's here started as "I wonder if I can" and turned into something I actually use.

## RadioHub

A live SDR receiver and auto-clip library for the local PD dispatch channel. Real-time spectrum, waterfall, tunable audio chain, and automatic transmission capture — all from a single I/Q stream.

![RadioHub receiver view: live spectrum and waterfall display on the left, audio filter chain with high cut, low cut, gain, de-emphasis and notch controls on the right, with signal strength and clip library panels below.](docs/radiohub.png)

- **Single-stream DSP in-process** — an RTL-SDR dongle only allows one owning process, so demodulation, spectrum analysis, and recording all run off one `rtl_tcp` I/Q feed instead of shelling out to `rtl_fm` / `rtl_power`. Antenna work needs the scope, the audio, and the recorder live at the same time.
- **RSSI-gated squelch** — gating on pre-demodulation signal strength rather than audio RMS, which kills the false triggers you get from FM noise floor.
- **Decimates 1.024 Msps → 16 kHz**, matching Whisper's native input rate so transcription can drop in later without resampling.
- Scales from a single box on SQLite and local disk up to Postgres / Redis / object storage behind N API replicas.

`C# · .NET 9 · ASP.NET Minimal API · SignalR · EF Core · React · Vite · D3 · Framer Motion`

## Unfit For Print

A multiplayer party card game in Unreal Engine. The party game that shouldn't.

![Unfit For Print main menu: large display-type title with New Game, Join Game, Quick Play, Labs, Settings and Browse Games tiles in bright yellow, pink, cyan and green.](docs/unfit-for-print.png)

- Online sessions with short lobby codes, public lobby browser, and quick play matchmaking.
- Custom GameMode / GameState / PlayerController / PlayerState stack over Unreal's session interface.
- **Labs** — a sandbox for experimental decks and rule variants that aren't ready for the main game.

`Unreal Engine · C++ · Online Subsystem · Steam`

## Drift

Last boat afloat. A multiplayer voxel survival game with procedural islands and weather that hunts you.

![Drift: a procedurally generated voxel archipelago with forested green islands, snow-capped grey mountains, an orange autumn forest, and open blue ocean, with a minimap in the corner.](docs/drift.png)

- Procedural island generation with distinct biomes and coastline shaping.
- Localized storm cells that move independently across the map — the safe water changes minute to minute.
- Boat physics and buoyancy running in the browser.

`three.js · TypeScript · WebGL`

## Also in the toolbox

Semantic Kernel and MCP servers · hybrid search with Lucene.NET + sqlite-vec (BM25, vector similarity, RRF fusion) · VS Code extensions · Azure (Container Apps, Key Vault, Graph) · Docker and self-hosted infrastructure · Entra ID / MSAL auth including on-behalf-of flows

<details>
<summary>Smaller things I've built</summary>

- **DataTips** — VS Code extension combining hover providers, inline decorations, and a WebviewView panel.
- **Copilot Kit** — a GitHub Copilot customization kit tuned for a C# / React codebase.
- **Stream Deck XL plugin** for UniFi Protect cameras, with live snapshots and zoom-to-grid.
- **Planetoids** — a Wear OS app rendering a procedural daily planet with OpenGL ES raymarching.

</details>

---

<p align="center">
  <sub>Open to talking about DSP, netcode, or anything that involves an antenna.</sub>
</p>
