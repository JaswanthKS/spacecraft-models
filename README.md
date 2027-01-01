# Spacecraft models

Free 3D models of spacecraft, ready for websites, apps and games. Made for [spacecuriosity.com](https://www.spacecuriosity.com/), where you can see them [in the Deep Space Network tracker](https://www.spacecuriosity.com/deep-space-network/).

![Deep-space spacecraft](previews/deep-space.jpg)

## What's here

| Group | What you get | Folder |
|---|---|---|
| [Space stations](#space-stations) | The ISS and Tiangong, plus Shenzhou and Tianzhou | [models](models) |
| [Visiting spacecraft](#visiting-spacecraft) | 11 crew and cargo ships | [models](models) |
| [Deep-space spacecraft](#deep-space-spacecraft) | 26 missions, from Voyager to Webb, made from NASA's files | [models/deep-space](models/deep-space) |
| [Our own deep-space spacecraft](#our-own-deep-space-spacecraft) | 19 more missions, built by us from published sizes and pictures | [models/deep-space](models/deep-space) |
| [General stand-ins](#general-stand-ins) | 6 generic spacecraft for missions with no public model | [models/deep-space](models/deep-space) |
| [Icons](#spacecraft-icons) | 43 matching SVG drawings in two styles | [icons](icons) |

## Which file to use

Every model comes in two versions:

- **Standard** (`name.glb`): glTF 2.0. The high-detail Europa Clipper GLB uses KHR_mesh_quantization to fit the upload limit. All other standard files use no extensions. Use it in Blender, 3D apps and game engines.
- **Web** (`name.web.glb`): much smaller, compressed with Meshopt and WebP. The viewer needs a Meshopt decoder.

To download one, open its link in the tables below and choose **Download raw file**.

**In three.js:**

```js
import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';
import { MeshoptDecoder } from 'three/addons/libs/meshopt_decoder.module.js';

const loader = new GLTFLoader().setMeshoptDecoder(MeshoptDecoder);
const { scene: spacecraft } = await loader.loadAsync('voyager.web.glb');
scene.add(spacecraft); // your own three.js scene
```

## Credit

Free to use, including commercially, under [CC BY 4.0](LICENSE), as long as you give credit. Copy the line for what you use:

| Model | Credit line |
|---|---|
| ISS | `ISS model: NASA, modified by Space Curiosity (spacecuriosity.com)` |
| Tiangong, Shenzhou, Tianzhou | `"tianGong" by w29572227, CC BY 4.0, modified by Tiangong Explorer and Space Curiosity (spacecuriosity.com)` |
| Visiting spacecraft, our own deep-space spacecraft and general stand-ins | `Spacecraft model by Space Curiosity (spacecuriosity.com), CC BY 4.0` |
| Deep-space spacecraft from NASA's files | `Spacecraft model: NASA, modified by Space Curiosity (spacecuriosity.com)` |
| Icons | `Spacecraft icons by Space Curiosity (spacecuriosity.com), CC BY 4.0` |

NASA's original models are free of copyright. Every source and change is in [CREDITS.md](CREDITS.md).

## Space stations

![International Space Station](previews/iss.jpg)
![Tiangong space station](previews/tiangong.jpg)

| Model | Standard file | Small web file | Triangles |
|---|---|---|---|
| International Space Station | [iss.glb](models/iss.glb) (21.9 MB) | [iss.web.glb](models/iss.web.glb) (5.2 MB) | 306,000 |
| Tiangong | [tiangong.glb](models/tiangong.glb) (6.6 MB) | [tiangong.web.glb](models/tiangong.web.glb) (2.1 MB) | 153,000 |
| Shenzhou | [shenzhou.glb](models/shenzhou.glb) (1.0 MB) | [shenzhou.web.glb](models/shenzhou.web.glb) (0.4 MB) | 14,000 |
| Tianzhou | [tianzhou.glb](models/tianzhou.glb) (0.7 MB) | [tianzhou.web.glb](models/tianzhou.web.glb) (0.3 MB) | 11,000 |

Units are metres. +X is forward, +Y points away from Earth and +Z is starboard. The ISS has no visiting spacecraft docked.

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

The docking port is at the origin, and the spacecraft extends along +X. Units are metres.

## Deep-space spacecraft

The December 2026 high-detail update covers the mission models and six stand-ins below, except Perseverance and Ingenuity. Both formats retain the standard geometry. They include baked contact shading, revised finishes and selected solar-cell and foil textures. The patterns are illustrative. The web files use Meshopt and WebP. File sizes are rounded to decimal KB. [File hashes and sizes](models/deep-space/checksums.csv).

Pictured at the top. Real missions, made from NASA's own public 3D files. We reduced their size and set metal, foil and solar-cell finishes from NASA's material names. New Horizons is assembled from NASA's 3D-print parts. Perseverance has its mast up and its arm out, as in NASA's own animation. Orion is NASA's capsule with a simplified service module by Space Curiosity.

| Spacecraft | Standard file | Small web file | Triangles |
|---|---|---|---|
| ACE | [ace.glb](models/deep-space/ace.glb) (1912 KB) | [ace.web.glb](models/deep-space/ace.web.glb) (539 KB) | 25,778 |
| Chandra X-ray Observatory | [chandra.glb](models/deep-space/chandra.glb) (1781 KB) | [chandra.web.glb](models/deep-space/chandra.web.glb) (552 KB) | 30,132 |
| Curiosity | [curiosity.glb](models/deep-space/curiosity.glb) (3273 KB) | [curiosity.web.glb](models/deep-space/curiosity.web.glb) (1525 KB) | 48,492 |
| DSCOVR | [dscovr.glb](models/deep-space/dscovr.glb) (538 KB) | [dscovr.web.glb](models/deep-space/dscovr.web.glb) (182 KB) | 8,786 |
| Europa Clipper | [europa-clipper.glb](models/deep-space/europa-clipper.glb) (11641 KB) | [europa-clipper.web.glb](models/deep-space/europa-clipper.web.glb) (4457 KB) | 175,833 |
| Hubble Space Telescope | [hubble.glb](models/deep-space/hubble.glb) (570 KB) | [hubble.web.glb](models/deep-space/hubble.web.glb) (318 KB) | 7,672 |
| Juno | [juno.glb](models/deep-space/juno.glb) (3233 KB) | [juno.web.glb](models/deep-space/juno.web.glb) (1390 KB) | 17,124 |
| Ingenuity Mars Helicopter | [ingenuity.glb](models/deep-space/ingenuity.glb) (3648 KB) | [ingenuity.web.glb](models/deep-space/ingenuity.web.glb) (382 KB) | 9,124 |
| James Webb Space Telescope | [jwst.glb](models/deep-space/jwst.glb) (7213 KB) | [jwst.web.glb](models/deep-space/jwst.web.glb) (2069 KB) | 99,239 |
| Lunar Reconnaissance Orbiter | [lro.glb](models/deep-space/lro.glb) (5919 KB) | [lro.web.glb](models/deep-space/lro.web.glb) (1685 KB) | 76,349 |
| MAVEN | [maven.glb](models/deep-space/maven.glb) (3250 KB) | [maven.web.glb](models/deep-space/maven.web.glb) (1300 KB) | 44,915 |
| Mars Odyssey | [mars-odyssey.glb](models/deep-space/mars-odyssey.glb) (1643 KB) | [mars-odyssey.web.glb](models/deep-space/mars-odyssey.web.glb) (813 KB) | 8,642 |
| MMS | [mms.glb](models/deep-space/mms.glb) (8213 KB) | [mms.web.glb](models/deep-space/mms.web.glb) (1961 KB) | 132,397 |
| Mars Reconnaissance Orbiter | [mro.glb](models/deep-space/mro.glb) (1215 KB) | [mro.web.glb](models/deep-space/mro.web.glb) (492 KB) | 14,753 |
| New Horizons | [new-horizons.glb](models/deep-space/new-horizons.glb) (2084 KB) | [new-horizons.web.glb](models/deep-space/new-horizons.web.glb) (618 KB) | 22,214 |
| Orion (Artemis) | [orion.glb](models/deep-space/orion.glb) (5068 KB) | [orion.web.glb](models/deep-space/orion.web.glb) (1335 KB) | 54,224 |
| OSIRIS-APEX (formerly OSIRIS-REx) | [osiris-apex.glb](models/deep-space/osiris-apex.glb) (7677 KB) | [osiris-apex.web.glb](models/deep-space/osiris-apex.web.glb) (2008 KB) | 176,537 |
| Parker Solar Probe | [parker.glb](models/deep-space/parker.glb) (2053 KB) | [parker.web.glb](models/deep-space/parker.web.glb) (710 KB) | 39,257 |
| Perseverance | [perseverance.glb](models/deep-space/perseverance.glb) (9205 KB) | [perseverance.web.glb](models/deep-space/perseverance.web.glb) (1813 KB) | 156,168 |
| Roman Space Telescope | [roman.glb](models/deep-space/roman.glb) (2296 KB) | [roman.web.glb](models/deep-space/roman.web.glb) (667 KB) | 37,680 |
| SOHO | [soho.glb](models/deep-space/soho.glb) (1858 KB) | [soho.web.glb](models/deep-space/soho.web.glb) (483 KB) | 26,547 |
| STEREO | [stereo.glb](models/deep-space/stereo.glb) (2231 KB) | [stereo.web.glb](models/deep-space/stereo.web.glb) (580 KB) | 41,169 |
| TESS | [tess.glb](models/deep-space/tess.glb) (1015 KB) | [tess.web.glb](models/deep-space/tess.web.glb) (298 KB) | 18,314 |
| THEMIS | [themis.glb](models/deep-space/themis.glb) (936 KB) | [themis.web.glb](models/deep-space/themis.web.glb) (282 KB) | 11,424 |
| Voyager 1 and 2 | [voyager.glb](models/deep-space/voyager.glb) (992 KB) | [voyager.web.glb](models/deep-space/voyager.web.glb) (492 KB) | 20,390 |
| Wind | [wind.glb](models/deep-space/wind.glb) (1509 KB) | [wind.web.glb](models/deep-space/wind.web.glb) (432 KB) | 25,844 |

Sizes follow NASA's files, whose units differ, so scale each model to fit your scene.

## Our own deep-space spacecraft

Also pictured at the top. Simplified models of real missions, built by Space Curiosity from published sizes and space agency pictures. Small details and hidden sides are approximate. For CAPSTONE, Danuri, SWFO-L1, MMX and most of Carruthers, the proportions were judged from pictures. Units are metres.

| Spacecraft | Standard file | Small web file | Triangles |
|---|---|---|---|
| BepiColombo (Mercury Planetary Orbiter) | [bepicolombo.glb](models/deep-space/bepicolombo.glb) (887 KB) | [bepicolombo.web.glb](models/deep-space/bepicolombo.web.glb) (226 KB) | 12,104 |
| BioSentinel | [biosentinel.glb](models/deep-space/biosentinel.glb) (788 KB) | [biosentinel.web.glb](models/deep-space/biosentinel.web.glb) (172 KB) | 6,036 |
| CAPSTONE | [capstone.glb](models/deep-space/capstone.glb) (611 KB) | [capstone.web.glb](models/deep-space/capstone.web.glb) (145 KB) | 1,542 |
| Carruthers Geocorona Observatory | [carruthers.glb](models/deep-space/carruthers.glb) (631 KB) | [carruthers.web.glb](models/deep-space/carruthers.web.glb) (156 KB) | 2,100 |
| Chandrayaan-2 orbiter | [chandrayaan-2.glb](models/deep-space/chandrayaan-2.glb) (954 KB) | [chandrayaan-2.web.glb](models/deep-space/chandrayaan-2.web.glb) (255 KB) | 15,396 |
| Chandrayaan-3 lander | [chandrayaan-3.glb](models/deep-space/chandrayaan-3.glb) (1018 KB) | [chandrayaan-3.web.glb](models/deep-space/chandrayaan-3.web.glb) (280 KB) | 16,922 |
| Danuri | [danuri.glb](models/deep-space/danuri.glb) (904 KB) | [danuri.web.glb](models/deep-space/danuri.web.glb) (243 KB) | 13,452 |
| ESCAPADE | [escapade.glb](models/deep-space/escapade.glb) (838 KB) | [escapade.web.glb](models/deep-space/escapade.web.glb) (212 KB) | 11,040 |
| Gaia | [gaia.glb](models/deep-space/gaia.glb) (941 KB) | [gaia.web.glb](models/deep-space/gaia.web.glb) (258 KB) | 11,324 |
| Hayabusa2 | [hayabusa2.glb](models/deep-space/hayabusa2.glb) (963 KB) | [hayabusa2.web.glb](models/deep-space/hayabusa2.web.glb) (252 KB) | 14,524 |
| Hope (Emirates Mars Mission) | [hope.glb](models/deep-space/hope.glb) (939 KB) | [hope.web.glb](models/deep-space/hope.web.glb) (244 KB) | 15,200 |
| IMAP | [imap.glb](models/deep-space/imap.glb) (698 KB) | [imap.web.glb](models/deep-space/imap.web.glb) (176 KB) | 5,184 |
| Lucy | [lucy.glb](models/deep-space/lucy.glb) (1019 KB) | [lucy.web.glb](models/deep-space/lucy.web.glb) (277 KB) | 15,256 |
| Mars Express | [mars-express.glb](models/deep-space/mars-express.glb) (980 KB) | [mars-express.web.glb](models/deep-space/mars-express.web.glb) (259 KB) | 14,760 |
| MMX | [mmx.glb](models/deep-space/mmx.glb) (1261 KB) | [mmx.web.glb](models/deep-space/mmx.web.glb) (363 KB) | 26,812 |
| Psyche | [psyche.glb](models/deep-space/psyche.glb) (901 KB) | [psyche.web.glb](models/deep-space/psyche.web.glb) (233 KB) | 9,724 |
| SWFO-L1 (now SOLAR-1) | [swfo-l1.glb](models/deep-space/swfo-l1.glb) (987 KB) | [swfo-l1.web.glb](models/deep-space/swfo-l1.web.glb) (274 KB) | 15,071 |
| Trace Gas Orbiter (ExoMars) | [trace-gas-orbiter.glb](models/deep-space/trace-gas-orbiter.glb) (1178 KB) | [trace-gas-orbiter.web.glb](models/deep-space/trace-gas-orbiter.web.glb) (336 KB) | 22,152 |
| XMM-Newton | [xmm-newton.glb](models/deep-space/xmm-newton.glb) (953 KB) | [xmm-newton.web.glb](models/deep-space/xmm-newton.web.glb) (250 KB) | 11,876 |

The Chandrayaan-3 lander is shown landed, with its ramp down. BepiColombo is ESA's Mercury orbiter alone, as it flies since the mission's parts separated in 2026.

## General stand-ins

Generic spacecraft by Space Curiosity, for missions that have no public model. They are not any real spacecraft, so label them if you use them that way. Units are metres.

| Type | Standard file | Small web file | Triangles |
|---|---|---|---|
| Orbiter with two solar wings | [standin-orbiter.glb](models/deep-space/standin-orbiter.glb) (789 KB) | [standin-orbiter.web.glb](models/deep-space/standin-orbiter.web.glb) (197 KB) | 8,832 |
| Deep-space probe with a large dish | [standin-probe.glb](models/deep-space/standin-probe.glb) (796 KB) | [standin-probe.web.glb](models/deep-space/standin-probe.web.glb) (198 KB) | 8,944 |
| Spinning drum | [standin-drum.glb](models/deep-space/standin-drum.glb) (603 KB) | [standin-drum.web.glb](models/deep-space/standin-drum.web.glb) (143 KB) | 1,216 |
| Space telescope | [standin-telescope.glb](models/deep-space/standin-telescope.glb) (886 KB) | [standin-telescope.web.glb](models/deep-space/standin-telescope.web.glb) (224 KB) | 13,108 |
| CubeSat | [standin-cubesat.glb](models/deep-space/standin-cubesat.glb) (580 KB) | [standin-cubesat.web.glb](models/deep-space/standin-cubesat.web.glb) (137 KB) | 656 |
| Lander | [standin-lander.glb](models/deep-space/standin-lander.glb) (800 KB) | [standin-lander.web.glb](models/deep-space/standin-lander.web.glb) (198 KB) | 9,462 |

## Spacecraft icons

![All 43 spacecraft icons](previews/icons.png)

Each icon is an SVG on a 100 x 100 grid, in two styles:

- [icons/color](icons/color): blue with light lines, for dark backgrounds
- [icons/outline](icons/outline): lines only. Pasted into a page, they take the text colour.

[icons.json](icons/icons.json) lists every file and spacecraft name.

## Accuracy

These are for websites, teaching and art, not engineering. The models are simplified, and the icons are not to scale.

Not affiliated with or endorsed by NASA, CMSA or any other space agency or spacecraft maker. Spacecraft names belong to their owners.
