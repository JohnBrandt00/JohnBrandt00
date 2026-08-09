# John Brandt

Developer Team Lead on Long Island. C# and React during the day. At night it's usually radio hardware, voxels, or an LLM wired into something that didn't ask for one.

Three things I'm working on right now.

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
</table>

---

**Usually working in:** C# / .NET · React · TypeScript · Semantic Kernel + MCP · Unreal · three.js · Azure · Docker

If any of it looks interesting, open an issue. Fair warning, I'll talk about DSP for too long.
