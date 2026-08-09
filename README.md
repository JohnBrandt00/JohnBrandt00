### john brandt

developer team lead on long island. c# and react during the day. at night it's usually radio hardware, voxels, or an llm wired into something that didn't ask for one.

three things i'm working on right now.

**[radiohub](https://github.com/JohnBrandt00)**
an sdr receiver pointed at the local pd dispatch channel. it clips every transmission on its own and files them. live spectrum, waterfall, and a tunable audio chain on top. all of it runs off one i/q stream, because the dongle only lets one process own the radio and i wanted the scope, the audio and the recorder up at the same time. squelch gates on rssi instead of audio level, which killed the false triggers.

![radiohub's receiver view: live spectrum and waterfall on the left, audio filter chain with high cut, low cut, gain, de-emphasis and notch controls on the right.](docs/radiohub.png)

<table>
<tr>
<td width="50%"><img src="docs/unfit-for-print.png" alt="unfit for print main menu: bold display type with new game, join game, quick play and labs tiles in yellow, pink, cyan and green."></td>
<td width="50%"><img src="docs/drift.png" alt="drift: a procedurally generated voxel archipelago with forested islands, snow-capped mountains and open ocean."></td>
</tr>
<tr>
<td valign="top"><b><a href="https://github.com/JohnBrandt00">unfit for print</a></b><br>a party card game in unreal. lobby codes, public games, and a labs tab for the decks that aren't ready yet.</td>
<td valign="top"><b><a href="https://github.com/JohnBrandt00">drift</a></b><br>last boat afloat. procedural islands and storm cells that wander the map, so the calm water keeps moving. runs in the browser.</td>
</tr>
</table>

usually working in: c# / .net, react, typescript, semantic kernel + mcp, unreal, three.js, azure, docker.

if any of it looks interesting, open an issue. fair warning, i'll talk about dsp for too long.
