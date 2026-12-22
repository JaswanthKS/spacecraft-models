# Spacecraft models

Free 3D models of the International Space Station and China's Tiangong station and the spacecraft that visit them, plus 43 matching spacecraft icons. Made for [spacecuriosity.com](https://www.spacecuriosity.com/).

![International Space Station](previews/iss.jpg)
![Tiangong space station](previews/tiangong.jpg)

## 3D models

| Model | Standard file | Small web file | Triangles |
|---|---|---|---|
| International Space Station | [iss.glb](models/iss.glb) (21.9 MB) | [iss.web.glb](models/iss.web.glb) (5.2 MB) | 306,000 |
| Tiangong | [tiangong.glb](models/tiangong.glb) (6.6 MB) | [tiangong.web.glb](models/tiangong.web.glb) (2.1 MB) | 153,000 |
| Shenzhou | [shenzhou.glb](models/shenzhou.glb) (1.0 MB) | [shenzhou.web.glb](models/shenzhou.web.glb) (0.4 MB) | 14,000 |
| Tianzhou | [tianzhou.glb](models/tianzhou.glb) (0.7 MB) | [tianzhou.web.glb](models/tianzhou.web.glb) (0.3 MB) | 11,000 |

- **Standard files** are plain glTF 2.0 with no extensions. Use them in 3D apps and game engines.
- **Web files** are compressed with Meshopt and WebP. The viewer needs a Meshopt decoder.
- Units are metres in every file. For the stations, +X is forward, +Y points away from Earth and +Z is starboard.

### Use one in three.js

```js
import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';
import { MeshoptDecoder } from 'three/addons/libs/meshopt_decoder.module.js';

const loader = new GLTFLoader().setMeshoptDecoder(MeshoptDecoder);
const { scene: station } = await loader.loadAsync('iss.web.glb');
scene.add(station); // your own three.js scene
```

## Visiting spacecraft

![The 11 visiting spacecraft](previews/visiting-spacecraft.jpg)

Current and planned spacecraft for the two stations. These are simplified models built by Space Curiosity, with approximate sizes and details.

| Spacecraft | Station | Standard file | Small web file |
|---|---|---|---|
| Crew Dragon | ISS | [crew-dragon.glb](models/crew-dragon.glb) (464 KB) | [crew-dragon.web.glb](models/crew-dragon.web.glb) (110 KB) |
| Cargo Dragon | ISS | [cargo-dragon.glb](models/cargo-dragon.glb) (356 KB) | [cargo-dragon.web.glb](models/cargo-dragon.web.glb) (83 KB) |
| Starliner | ISS | [starliner.glb](models/starliner.glb) (602 KB) | [starliner.web.glb](models/starliner.web.glb) (145 KB) |
| Soyuz | ISS | [soyuz.glb](models/soyuz.glb) (1.0 MB) | [soyuz.web.glb](models/soyuz.web.glb) (286 KB) |
| Progress | ISS | [progress.glb](models/progress.glb) (1.0 MB) | [progress.web.glb](models/progress.web.glb) (251 KB) |
| Cygnus | ISS | [cygnus.glb](models/cygnus.glb) (715 KB) | [cygnus.web.glb](models/cygnus.web.glb) (192 KB) |
| HTV-X | ISS | [htv-x.glb](models/htv-x.glb) (780 KB) | [htv-x.web.glb](models/htv-x.web.glb) (195 KB) |
| Dream Chaser with cargo module | ISS | [dream-chaser.glb](models/dream-chaser.glb) (1.3 MB) | [dream-chaser.web.glb](models/dream-chaser.web.glb) (317 KB) |
| Mengzhou | Tiangong | [mengzhou.glb](models/mengzhou.glb) (1.1 MB) | [mengzhou.web.glb](models/mengzhou.web.glb) (282 KB) |
| Qingzhou | Tiangong | [qingzhou.glb](models/qingzhou.glb) (786 KB) | [qingzhou.web.glb](models/qingzhou.web.glb) (210 KB) |
| Haolong | Tiangong | [haolong.glb](models/haolong.glb) (890 KB) | [haolong.web.glb](models/haolong.web.glb) (194 KB) |

The docking port is at the origin, and the spacecraft extends along +X.

## Spacecraft icons

![All 43 spacecraft icons](previews/icons.png)

Each icon is an SVG on a 100 x 100 grid, in two styles:

- [icons/color](icons/color): blue with light lines, for dark backgrounds
- [icons/outline](icons/outline): lines only. Pasted into a page, they take the text colour.

[icons.json](icons/icons.json) lists every file and spacecraft name.

## Accuracy

These are for websites, teaching and art, not engineering. The models are simplified, and the icons are not to scale. The ISS has no visiting spacecraft docked.

## Licence and credit

Free to use, including commercially, under [CC BY 4.0](LICENSE), with credit. NASA's original ISS model is free of copyright. See [CREDITS.md](CREDITS.md) for every source.

**ISS:** `ISS model: NASA, modified by Space Curiosity (spacecuriosity.com)`

**Tiangong, Shenzhou or Tianzhou:** `"tianGong" by w29572227, CC BY 4.0, modified by Tiangong Explorer and Space Curiosity (spacecuriosity.com)`

**Other visiting spacecraft:** `Spacecraft model by Space Curiosity (spacecuriosity.com), CC BY 4.0`

**Icons:** `Spacecraft icons by Space Curiosity (spacecuriosity.com), CC BY 4.0`

Not affiliated with or endorsed by NASA, CMSA or any other space agency or spacecraft maker. Spacecraft names belong to their owners.
