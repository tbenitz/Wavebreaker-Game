# Wavebreaker
An endless WebGL 2 big-wave surfing game. Built from the original Breakwater HTML with no external libraries or asset downloads.

## Play
Open `index.html` in a hardware-accelerated browser. For GitHub Pages, set the source to the main branch and root folder.

## Controls
| Key | Action |
|---|---|
| W / S | Climb / drop; ride through successive swells |
| A / D | Brake / accelerate |
| Shift | Pump for speed |
| Space | Ollie / aerial launch (automatic boost near crest at speed) |
| Q / E | Spin or ground snap / carve |
| Z / X | Frontflip / backflip |
| 1 / 2 / 3 / 4 | Indy / Melon / Tail / Nose grabs |
| B | Hold the barrel line on the front face |
| C | Cycle chase, first-person, wide and surf film cameras |
| R | Recover / reset your riding line |
| P / Escape | Pause |

Build speed with D + Shift, climb the face with W and continue across the crest for a big launch. Release spins near multiples of 180 degrees and flips near multiples of 360 degrees. Hold a grab during the aerial; successfully land for its bonus. Odd half turns change the riding stance. Keep climbing across the trough for another swell.

## Graphics
Procedural sculpted surfer and board, continuous swell field, smooth water normals, specular reflections, sea foam, crest spray, cloud lighting and distant ocean. Daylight, golden hour, storm and moonrise conditions; relaxed, big and monster waves. Choose Performance graphics on lower-power devices.

## Validation
JavaScript syntax checked; physics simulated across continuous waves, aerial landing, grab and barrel assist; all GLSL programs compiled and linked with OpenGL ES 3; test scenes rendered successfully through Mesa software GL. Live browser performance on individual Chromebooks has not been benchmarked.
