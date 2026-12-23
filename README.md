# Wavebreaker — Cinematic Surf

An endless big-wave surfing game for hardware-accelerated WebGL 2 browsers. The Ocean Light update replaces the original ocean with rounded wave backs, continuously curling sheets, irregular plunging lips, crossing secondary swells, textured foam, spray, photographic skies and environment reflections. A skinned 23,428-triangle human rig replaces the old segmented character.

The Forward Flow update adds advancing swells, progressive pitching and closeout, textured whitewater, lip collision, direct trim control, and automatic aerial chase framing from first person. The barrel remains rideable until the lip or collapsing sheet reaches your line.

The Cinematic Surf release unifies linear-light HDR rendering, photograph-based environment lighting, rough dielectric reflections, GGX material lighting, normal/roughness texture detail, contact shadows, atmospheric depth, velocity reprojection, temporal AA, quarter-resolution bloom, depth-aware motion blur and filmic tone mapping. It also adds air roll tricks, six grabs, landing grades, adaptive steering, a ride challenge sequence and a redesigned HUD.

## Play

Open `index.html` directly in Chrome or another WebGL 2 browser. The sky panoramas, foam material and compressed surfer mesh are embedded in the HTML; no CDN, installation or external asset requests are needed. For GitHub Pages, set the publishing source to the main branch, root folder.

## Controls
| Key | Action |
|---|---|
| W / S | Climb / drop; release to hold your chosen trim |
| A / D | Brake / accelerate |
| Shift | Pump for speed |
| Ctrl | Tuck low while riding |
| Space | Ollie / aerial launch |
| Q / E | Banked up/down carves on water; spins in the air |
| Z / X | Frontflip / backflip |
| F / G | Frontside / backside barrel roll |
| 1–6 | Indy / Melon / Tail / Nose / Method / Stalefish grabs |
| B | Hold the barrel line on the front face |
| C | Cycle chase, first-person, wide and surf film cameras |
| R | Recover / reset your riding line |
| P / Escape | Pause |

Build speed with D + Shift and climb using W. Launch from an unbroken shoulder before the lip pitches; a breaking or closing lip can hit the board or rider and cause a wipeout. Automatic crest launches preserve airborne rotation, grabs and wave transfers. Release spins near 180-degree increments and flips/rolls near 360-degree increments. The air panel shows live angle alignment; imperfect touchdowns can cost speed or cause a wipeout. Landing assist and automatic crest launches can be disabled. For a barrel, hold B on the front face. First-person mode automatically switches to chase during takeoff and aerial tricks, holds for the landing, then returns to first person. Steering sensitivity and the automatic aerial camera are adjustable in settings. Analog gamepad input is supported. Choose Cinematic for the finest geometry and higher render resolution. High uses HDR with balanced mesh detail, Auto adapts to slower devices, and Performance keeps photographic skies, filmic tone mapping and simplified material/geometry and edge AA without the temporal, motion-blur and bloom passes. Individual effects can be toggled. Devices without renderable half-float targets use an 8-bit compatibility path. The settings panel shows the active render path and FPS.

## Embedded art credits

All of the following source assets have been adapted and encoded into the standalone HTML under CC0 1.0 Universal:

- [Kloofendal 48d Partly Cloudy (Pure Sky)](https://polyhaven.com/a/kloofendal_48d_partly_cloudy_puresky), Greg Zaal and Jarod Guest, Poly Haven.
- [Qwantani Sunset (Pure Sky)](https://polyhaven.com/a/qwantani_sunset_puresky), Greg Zaal and Jarod Guest, Poly Haven.
- [Overcast Soil (Pure Sky)](https://polyhaven.com/a/overcast_soil_puresky), Sergej Majboroda and Jarod Guest, Poly Haven.
- [Kloppenheim 07 (Pure Sky)](https://polyhaven.com/a/kloppenheim_07_puresky), Poly Haven.
- [Foam 001](https://ambientcg.com/view?id=Foam001), ambientCG.
- [MakeHuman anatomical base mesh and default skin weights](https://github.com/makehumancommunity/makehuman) (base.obj and default_weights.mhw). Copyright (C) 2020 Data Collection AB, Joel Palmius and Jonas Hauquier. The model was cropped into a wetsuit-clad surfer and the original weights consolidated into a 14-bone surf rig. [Asset license](https://github.com/makehumancommunity/makehuman/blob/master/LICENSE.md).

Water geometry, continuous swell motion, lighting, particle systems, surfboard, rig animation and gameplay are implemented in the game itself. The ocean is a real-time approximation, not a full computational fluid simulation. Environment lighting uses mip-filtered HDR imagery and approximate diffuse integration; local rider reflections use an analytic silhouette approximation, not ray tracing. Normal and roughness detail uses a generated tile and the original foam mask.

## Validation

JavaScript logic and assets validated, all nine GLSL programs compiled and linked in OpenGL ES 3, and multiple scenes rendered with Mesa software GL. Successful open-shoulder takeoff, grab and spin landing, automatic camera return, prolonged barrel riding, neutral trim, advancing swells, pitching-lip wipeout and closeout collision simulations were checked. Additional tests checked barrel-roll and Method-grab landing, invalid touchdown rejection, manual crest launching, goal progression, and high and performance rendering with no OpenGL errors. Actual browser FPS on individual Chromebooks is not yet benchmarked.
