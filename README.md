# Spacecraft models

Free 3D models of spacecraft, ready for websites, apps and games. Made for [spacecuriosity.com](https://www.spacecuriosity.com/), where you can see them [in the Deep Space Network tracker](https://www.spacecuriosity.com/deep-space-network/).

![Deep-space spacecraft](previews/deep-space.jpg)

## What's here

| Group | What you get | Folder |
|---|---|---|
| [Space stations](#space-stations) | The ISS and Tiangong, plus Shenzhou and Tianzhou | [models](models) |
| [Visiting spacecraft](#visiting-spacecraft) | 11 crew and cargo ships | [models](models) |
| [Deep-space spacecraft](#deep-space-spacecraft) | 25 missions, from Voyager to Webb, made from NASA's files | [models/deep-space](models/deep-space) |
| [Our own deep-space spacecraft](#our-own-deep-space-spacecraft) | 19 more missions, built by us from published sizes and pictures | [models/deep-space](models/deep-space) |
| [General stand-ins](#general-stand-ins) | 6 generic spacecraft for missions with no public model | [models/deep-space](models/deep-space) |
| [Icons](#spacecraft-icons) | 43 matching SVG drawings in two styles | [icons](icons) |

## Which file to use

Every model comes in two versions:

- **Standard** (`name.glb`): plain glTF 2.0 with no extensions. Use it in Blender, 3D apps and game engines.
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

Pictured at the top. Real missions, made from NASA's own public 3D files. We reduced their size and set metal, foil and solar-cell finishes from NASA's material names. New Horizons is assembled from NASA's 3D-print parts. Orion is NASA's capsule with a simplified service module by Space Curiosity.

| Spacecraft | Standard file | Small web file | Triangles |
|---|---|---|---|
| ACE | [ace.glb](models/deep-space/ace.glb) (1.5 MB) | [ace.web.glb](models/deep-space/ace.web.glb) (272 KB) | 25,800 |
| Chandra X-ray Observatory | [chandra.glb](models/deep-space/chandra.glb) (1.2 MB) | [chandra.web.glb](models/deep-space/chandra.web.glb) (347 KB) | 30,100 |
| Curiosity | [curiosity.glb](models/deep-space/curiosity.glb) (3.0 MB) | [curiosity.web.glb](models/deep-space/curiosity.web.glb) (1.0 MB) | 48,500 |
| DSCOVR | [dscovr.glb](models/deep-space/dscovr.glb) (463 KB) | [dscovr.web.glb](models/deep-space/dscovr.web.glb) (129 KB) | 8,800 |
| Europa Clipper | [europa-clipper.glb](models/deep-space/europa-clipper.glb) (14.4 MB) | [europa-clipper.web.glb](models/deep-space/europa-clipper.web.glb) (1.7 MB) | 62,200 |
| Hubble Space Telescope | [hubble.glb](models/deep-space/hubble.glb) (537 KB) | [hubble.web.glb](models/deep-space/hubble.web.glb) (206 KB) | 7,700 |
| Juno | [juno.glb](models/deep-space/juno.glb) (2.7 MB) | [juno.web.glb](models/deep-space/juno.web.glb) (812 KB) | 17,100 |
| James Webb Space Telescope | [jwst.glb](models/deep-space/jwst.glb) (5.6 MB) | [jwst.web.glb](models/deep-space/jwst.web.glb) (1.2 MB) | 99,200 |
| Lunar Reconnaissance Orbiter | [lro.glb](models/deep-space/lro.glb) (4.2 MB) | [lro.web.glb](models/deep-space/lro.web.glb) (930 KB) | 76,300 |
| MAVEN | [maven.glb](models/deep-space/maven.glb) (2.6 MB) | [maven.web.glb](models/deep-space/maven.web.glb) (808 KB) | 44,900 |
| Mars Odyssey | [mars-odyssey.glb](models/deep-space/mars-odyssey.glb) (1.1 MB) | [mars-odyssey.web.glb](models/deep-space/mars-odyssey.web.glb) (415 KB) | 8,600 |
| MMS | [mms.glb](models/deep-space/mms.glb) (7.2 MB) | [mms.web.glb](models/deep-space/mms.web.glb) (1.5 MB) | 132,400 |
| Mars Reconnaissance Orbiter | [mro.glb](models/deep-space/mro.glb) (670 KB) | [mro.web.glb](models/deep-space/mro.web.glb) (254 KB) | 14,800 |
| New Horizons | [new-horizons.glb](models/deep-space/new-horizons.glb) (1.3 MB) | [new-horizons.web.glb](models/deep-space/new-horizons.web.glb) (336 KB) | 22,200 |
| Orion (Artemis) | [orion.glb](models/deep-space/orion.glb) (4.5 MB) | [orion.web.glb](models/deep-space/orion.web.glb) (1.1 MB) | 54,200 |
| OSIRIS-APEX (formerly OSIRIS-REx) | [osiris-apex.glb](models/deep-space/osiris-apex.glb) (6.0 MB) | [osiris-apex.web.glb](models/deep-space/osiris-apex.web.glb) (1.3 MB) | 176,500 |
| Parker Solar Probe | [parker.glb](models/deep-space/parker.glb) (1.4 MB) | [parker.web.glb](models/deep-space/parker.web.glb) (483 KB) | 39,300 |
| Perseverance | [perseverance.glb](models/deep-space/perseverance.glb) (9.2 MB) | [perseverance.web.glb](models/deep-space/perseverance.web.glb) (1.2 MB) | 156,800 |
| Roman Space Telescope | [roman.glb](models/deep-space/roman.glb) (1.8 MB) | [roman.web.glb](models/deep-space/roman.web.glb) (430 KB) | 37,700 |
| SOHO | [soho.glb](models/deep-space/soho.glb) (1.6 MB) | [soho.web.glb](models/deep-space/soho.web.glb) (363 KB) | 26,500 |
| STEREO | [stereo.glb](models/deep-space/stereo.glb) (1.9 MB) | [stereo.web.glb](models/deep-space/stereo.web.glb) (380 KB) | 41,200 |
| TESS | [tess.glb](models/deep-space/tess.glb) (880 KB) | [tess.web.glb](models/deep-space/tess.web.glb) (228 KB) | 18,300 |
| THEMIS | [themis.glb](models/deep-space/themis.glb) (414 KB) | [themis.web.glb](models/deep-space/themis.web.glb) (130 KB) | 11,400 |
| Voyager 1 and 2 | [voyager.glb](models/deep-space/voyager.glb) (922 KB) | [voyager.web.glb](models/deep-space/voyager.web.glb) (368 KB) | 20,400 |
| Wind | [wind.glb](models/deep-space/wind.glb) (1.2 MB) | [wind.web.glb](models/deep-space/wind.web.glb) (253 KB) | 25,800 |

Sizes follow NASA's files, whose units differ, so scale each model to fit your scene.

## Our own deep-space spacecraft

Also pictured at the top. Simplified models of real missions, built by Space Curiosity from published sizes and space agency pictures. Small details and hidden sides are approximate. For CAPSTONE, Danuri, SWFO-L1, MMX and most of Carruthers, the proportions were judged from pictures. Units are metres.

| Spacecraft | Standard file | Small web file | Triangles |
|---|---|---|---|
| BepiColombo (Mercury Planetary Orbiter) | [bepicolombo.glb](models/deep-space/bepicolombo.glb) (849 KB) | [bepicolombo.web.glb](models/deep-space/bepicolombo.web.glb) (162 KB) | 12,100 |
| BioSentinel | [biosentinel.glb](models/deep-space/biosentinel.glb) (757 KB) | [biosentinel.web.glb](models/deep-space/biosentinel.web.glb) (113 KB) | 6,000 |
| CAPSTONE | [capstone.glb](models/deep-space/capstone.glb) (601 KB) | [capstone.web.glb](models/deep-space/capstone.web.glb) (93 KB) | 1,500 |
| Carruthers Geocorona Observatory | [carruthers.glb](models/deep-space/carruthers.glb) (620 KB) | [carruthers.web.glb](models/deep-space/carruthers.web.glb) (101 KB) | 2,100 |
| Chandrayaan-2 orbiter | [chandrayaan-2.glb](models/deep-space/chandrayaan-2.glb) (912 KB) | [chandrayaan-2.web.glb](models/deep-space/chandrayaan-2.web.glb) (184 KB) | 15,400 |
| Chandrayaan-3 lander | [chandrayaan-3.glb](models/deep-space/chandrayaan-3.glb) (970 KB) | [chandrayaan-3.web.glb](models/deep-space/chandrayaan-3.web.glb) (207 KB) | 16,900 |
| Danuri | [danuri.glb](models/deep-space/danuri.glb) (867 KB) | [danuri.web.glb](models/deep-space/danuri.web.glb) (178 KB) | 13,500 |
| ESCAPADE | [escapade.glb](models/deep-space/escapade.glb) (807 KB) | [escapade.web.glb](models/deep-space/escapade.web.glb) (154 KB) | 11,000 |
| Gaia | [gaia.glb](models/deep-space/gaia.glb) (899 KB) | [gaia.web.glb](models/deep-space/gaia.web.glb) (182 KB) | 11,300 |
| Hayabusa2 | [hayabusa2.glb](models/deep-space/hayabusa2.glb) (918 KB) | [hayabusa2.web.glb](models/deep-space/hayabusa2.web.glb) (183 KB) | 14,500 |
| Hope (Emirates Mars Mission) | [hope.glb](models/deep-space/hope.glb) (898 KB) | [hope.web.glb](models/deep-space/hope.web.glb) (178 KB) | 15,200 |
| IMAP | [imap.glb](models/deep-space/imap.glb) (680 KB) | [imap.web.glb](models/deep-space/imap.web.glb) (120 KB) | 5,200 |
| Lucy | [lucy.glb](models/deep-space/lucy.glb) (969 KB) | [lucy.web.glb](models/deep-space/lucy.web.glb) (198 KB) | 15,300 |
| Mars Express | [mars-express.glb](models/deep-space/mars-express.glb) (937 KB) | [mars-express.web.glb](models/deep-space/mars-express.web.glb) (190 KB) | 14,800 |
| MMX | [mmx.glb](models/deep-space/mmx.glb) (1.2 MB) | [mmx.web.glb](models/deep-space/mmx.web.glb) (281 KB) | 26,800 |
| Psyche | [psyche.glb](models/deep-space/psyche.glb) (865 KB) | [psyche.web.glb](models/deep-space/psyche.web.glb) (166 KB) | 9,700 |
| SWFO-L1 (now SOLAR-1) | [swfo-l1.glb](models/deep-space/swfo-l1.glb) (937 KB) | [swfo-l1.web.glb](models/deep-space/swfo-l1.web.glb) (206 KB) | 15,100 |
| Trace Gas Orbiter (ExoMars) | [trace-gas-orbiter.glb](models/deep-space/trace-gas-orbiter.glb) (1.1 MB) | [trace-gas-orbiter.web.glb](models/deep-space/trace-gas-orbiter.web.glb) (254 KB) | 22,200 |
| XMM-Newton | [xmm-newton.glb](models/deep-space/xmm-newton.glb) (912 KB) | [xmm-newton.web.glb](models/deep-space/xmm-newton.web.glb) (182 KB) | 11,900 |

The Chandrayaan-3 lander is shown landed, with its ramp down. BepiColombo is ESA's Mercury orbiter alone, as it flies since the mission's parts separated in 2026.

## General stand-ins

Generic spacecraft by Space Curiosity, for missions that have no public model. They are not any real spacecraft, so label them if you use them that way. Units are metres.

| Type | Standard file | Small web file | Triangles |
|---|---|---|---|
| Orbiter with two solar wings | [standin-orbiter.glb](models/deep-space/standin-orbiter.glb) (764 KB) | [standin-orbiter.web.glb](models/deep-space/standin-orbiter.web.glb) (136 KB) | 8,800 |
| Deep-space probe with a large dish | [standin-probe.glb](models/deep-space/standin-probe.glb) (770 KB) | [standin-probe.web.glb](models/deep-space/standin-probe.web.glb) (137 KB) | 8,900 |
| Spinning drum | [standin-drum.glb](models/deep-space/standin-drum.glb) (597 KB) | [standin-drum.web.glb](models/deep-space/standin-drum.web.glb) (89 KB) | 1,200 |
| Space telescope | [standin-telescope.glb](models/deep-space/standin-telescope.glb) (851 KB) | [standin-telescope.web.glb](models/deep-space/standin-telescope.web.glb) (160 KB) | 13,100 |
| CubeSat | [standin-cubesat.glb](models/deep-space/standin-cubesat.glb) (576 KB) | [standin-cubesat.web.glb](models/deep-space/standin-cubesat.web.glb) (83 KB) | 700 |
| Lander | [standin-lander.glb](models/deep-space/standin-lander.glb) (773 KB) | [standin-lander.web.glb](models/deep-space/standin-lander.web.glb) (138 KB) | 9,500 |

## Spacecraft icons

![All 43 spacecraft icons](previews/icons.png)

Each icon is an SVG on a 100 x 100 grid, in two styles:

- [icons/color](icons/color): blue with light lines, for dark backgrounds
- [icons/outline](icons/outline): lines only. Pasted into a page, they take the text colour.

[icons.json](icons/icons.json) lists every file and spacecraft name.

## Accuracy

These are for websites, teaching and art, not engineering. The models are simplified, and the icons are not to scale.

Not affiliated with or endorsed by NASA, CMSA or any other space agency or spacecraft maker. Spacecraft names belong to their owners.
