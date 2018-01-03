* How to use this library

This page explains how to use this library on electron.

```typescript
import * as fs from "fs";
import { GME } from "./GME";

// example: SNES music file (spc)
// to use other music file type, rewrite constructor args.
fs.readFile("test.spc", (err, data) => {
	if (err) {
		return console.error(err);
	}

	let player = new GME(GME.Type.SPC);
	player.loadData(data);
	player.play();
});

// supported some game-music-emu api.
// use after loadData().
//console.log("warning", player.warning);
//console.log("identify", GME.identifyExtension("nsf"));
//console.log("systemName", player.system);
//console.log("isMultitrack", player.isMultitrack);
//console.log("trackCount", player.trackCount);
//console.log("voiceCount", player.voiceCount);
//console.log("voiceName", player.voiceName(0));
//let trackInfo = player.trackInfo(1);
//console.log(trackInfo);
```