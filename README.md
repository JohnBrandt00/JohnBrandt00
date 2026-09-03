# John Brandt

Developer Team Lead on Long Island. C# and React during the day. At night it's usually radio hardware, voxels, or an LLM wired into something that didn't ask for one.

Five things I'm working on right now.

---

### RadioHub

An SDR receiver pointed at the local PD dispatch channel. It clips every transmission on its own and files them. Live spectrum, waterfall, and a tunable audio chain on top.

All of it runs off one I/Q stream, because the dongle only lets one process own the radio and I wanted the scope, the audio and the recorder up at the same time. Squelch gates on RSSI instead of audio level, which killed the false triggers.

`C# / .NET 9` `SignalR` `EF Core` `React` `D3`

![RadioHub's receiver view: live spectrum and waterfall on the left, audio filter chain with high cut, low cut, gain, de-emphasis and notch controls on the right.](docs/radiohub.png)

---

<table>
<tr>
<td width="50%"><img src="docs/unfit-for-print.png" alt="Unfit For Print main menu: bold display type with New Game, Join Game, Quick Play and Labs tiles in yellow, pink, cyan and green."></td>
<td width="50%"><img src="docs/drift.png" alt="Drift: a procedurally generated voxel archipelago with forested islands, snow-capped mountains and open ocean."></td>
</tr>
<tr>
<td valign="top">

### Unfit For Print

A party card game in Unreal. Lobby codes, public games, and a Labs tab for the decks that aren't ready yet.

`Unreal` `C++` `Steam`

</td>
<td valign="top">

### Drift

Last boat afloat. Procedural islands and storm cells that wander the map, so the calm water keeps moving. Runs in the browser.

`three.js` `TypeScript` `WebGL`

</td>
</tr>
<tr>
<td width="50%"><img src="docs/VYOHYKE.png" alt="VYOHYKE's zone designer: a canvas split into four numbered zones, zone 1 selected and assigned to chat, file and utilities panes, with split, remove, save and apply controls above."></td>
<td width="50%"><img src="docs/RUOSTE.png" alt="RUOSTE's Spotify sidebar in VS Code: a Now Playing panel with transport controls and volume, and a library tree for Up Next, Playlists, Liked Songs and Devices."></td>
</tr>
<tr>
<td valign="top">

### VYOHYKE

A zone layout designer for VS Code. Draw zones on the window, split and resize them by dragging, assign each one a role — chat, file, utilities — then apply it as the layout.

`TypeScript` `VS Code Extension API` `Webview`

</td>
<td valign="top">

### RUOSTE

A Spotify sidebar for VS Code. Now Playing with transport and volume, quick search and device switching, and a library underneath — playlists, liked songs, devices. Ships in a dark theme (Ruoste, pictured) and a light one (Paperi).

`TypeScript` `VS Code Extension API` `Spotify Web API`

</td>
</tr>
</table>

---

**Usually working in:** C# / .NET · React · TypeScript · Semantic Kernel + MCP · Unreal · three.js · Azure · Docker

If any of it looks interesting, open an issue. Fair warning, I'll talk about DSP for too long.
