# 3D Models — licenses & sources

All external 3D models used by `game.html` come from a single MIT-licensed
repository and are loaded at runtime from CDN (not vendored into this repo):

| File | Source repository | License |
| --- | --- | --- |
| `Flamingo.glb` | [mrdoob/three.js](https://github.com/mrdoob/three.js) `@r160`, `examples/models/gltf/` | MIT |
| `Parrot.glb` | [mrdoob/three.js](https://github.com/mrdoob/three.js) `@r160`, `examples/models/gltf/` | MIT |
| `Stork.glb` | [mrdoob/three.js](https://github.com/mrdoob/three.js) `@r160`, `examples/models/gltf/` | MIT |
| `Horse.glb` | [mrdoob/three.js](https://github.com/mrdoob/three.js) `@r160`, `examples/models/gltf/` | MIT |
| `GLTFLoader.js` | [mrdoob/three.js](https://github.com/mrdoob/three.js) via `npm three@0.128.0` | MIT |

The three.js repository LICENSE is the MIT License
(<https://github.com/mrdoob/three.js/blob/dev/LICENSE>), verified via the
GitHub API (`license.spdx_id = MIT`) at integration time.

Runtime URL pattern:

```
https://cdn.jsdelivr.net/gh/mrdoob/three.js@r160/examples/models/gltf/<file>
```

If the CDN or loader is unavailable (offline), the game silently falls back
to its procedural animals/structures — no gameplay depends on the downloads.

Everything else in `game.html` (terrain, trees, boars, wolves, tribe NPCs,
buildings) is generated procedurally in code in this repository.
