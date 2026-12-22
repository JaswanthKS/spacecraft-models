# Spacecraft models

Free 3D models of the International Space Station and China's Tiangong station, plus 43 matching spacecraft icons. Made for [spacecuriosity.com](https://www.spacecuriosity.com/).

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
- Units are metres. For the stations, +X is forward, +Y points away from Earth and +Z is starboard.

### Use one in three.js

```js
import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';
import { MeshoptDecoder } from 'three/addons/libs/meshopt_decoder.module.js';

const loader = new GLTFLoader().setMeshoptDecoder(MeshoptDecoder);
const { scene: station } = await loader.loadAsync('iss.web.glb');
scene.add(station); // your own three.js scene
```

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

**Icons:** `Spacecraft icons by Space Curiosity (spacecuriosity.com), CC BY 4.0`

Not affiliated with or endorsed by NASA, CMSA or any other space agency.
