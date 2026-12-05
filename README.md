# wetplate

> **AI-assisted project.** This codebase was created with [Claude](https://claude.com/claude-code)
> (Anthropic), directed and reviewed by a human author. The plate is measured rather than
> asserted: an offline harness drives the real plugin code on a synthetic clock and reads each
> claim back out of the picture (the colour weights, the ghosts, the curve, the drainage, the
> take and a resize mid-exposure), with seven negative controls to prove each check can fail.
> In Resolume on macOS it's only been driven through Arena's REST API: v0.1.1 loads in Arena
> 7.29, and its six presets are listed, recalled exactly and drawn there as stills on a test
> picture, never watched moving. On macOS it's also loaded by
> [oxbow](https://github.com/stoatworks-labs/oxbow), which is a real FFGL host but isn't
> Resolume. On Windows v0.1.0 ran in Resolume Arena 7.27.1, on software rendering; v0.1.1 on
> Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 8 checks, and its one failure was controls that can't act on its single still picture. The numbers are under [Status](#status).

A collodion wet plate as an FFGL effect for [Resolume](https://resolume.com) Arena and
Avenue. It's blue-sensitive, seconds long and poured by hand, so your clip comes out looking
like a Victorian tintype, ghosts and all.

![Resolume's demo clip Trinity through the plate: a ring's orbit stacked into a spiral of ghosts on a warm grey tintype with a bare pour edge and a few comets](docs/hero.png)

<sub>One frame, rendered by `wttest --pipe`, the offline harness, rather than captured from
Resolume. It's Resolume's bundled demo clip on the default tintype, with half a second of
exposure.</sub>

[![Wetplate — a wet collodion plate, blue-blind and seconds long, for Resolume](docs/video-thumb.png)](https://www.youtube.com/watch?v=jLU2btmbRLM)

*[Watch it](https://www.youtube.com/watch?v=jLU2btmbRLM) (67 seconds): the clip against the
plate (orange skin dark, blue boots white), red text all but vanishing, Exposure stacking a
ring's orbit into ghosts, a take capping the lens and holding the developed plate, tintype,
ambrotype and negative, the pour's corner, drainage, bare edge and defects, Development and
Sensitivity, two buckets against sixteen, Tone, and Mix back to the clip. Rendered by the
plugin's own harness over Resolume's bundled demo clips rather than captured from Resolume.*

<!-- downloads:start -->

## Download

**[v0.1.1](https://github.com/stoatworks-labs/wetplate/releases/tag/v0.1.1)** — prebuilt for macOS and Windows. Pick your platform:

<details>
<summary><b>macOS</b> — Universal (Apple Silicon + Intel)</summary>

| Build | Download | Size |
| --- | --- | --- |
| Universal (Apple Silicon + Intel) · .dmg disk image | [`wetplate-0.1.1-macos-universal.dmg`](https://github.com/stoatworks-labs/wetplate/releases/download/v0.1.1/wetplate-0.1.1-macos-universal.dmg) | 268 KB |
| Universal (Apple Silicon + Intel) · .zip archive | [`wetplate-macos-universal.zip`](https://github.com/stoatworks-labs/wetplate/releases/latest/download/wetplate-macos-universal.zip) | 220 KB |

</details>

<details>
<summary><b>Windows</b> — x64</summary>

| Build | Download | Size |
| --- | --- | --- |
| x64 · .exe installer | [`wetplate-0.1.1-windows-x86_64-setup.exe`](https://github.com/stoatworks-labs/wetplate/releases/download/v0.1.1/wetplate-0.1.1-windows-x86_64-setup.exe) | 269 KB |
| x64 · .zip archive | [`wetplate-windows-x86_64.zip`](https://github.com/stoatworks-labs/wetplate/releases/latest/download/wetplate-windows-x86_64.zip) | 141 KB |

</details>

All builds, checksums and release notes: [github.com/stoatworks-labs/wetplate/releases](https://github.com/stoatworks-labs/wetplate/releases).

macOS builds are signed and notarised and open normally. The Windows builds are unsigned, so SmartScreen warns once.

<!-- downloads:end -->

## The one idea

A wet collodion plate (1850s–80s, and the tintype revival) is silver halide in collodion,
exposed while it's still wet. Two properties make the look, and both come from the plate
rather than a grade.

**It only sees ultraviolet and blue.** Its spectral sensitivity stops at around 500 nm. So
the plate's exposure isn't the clip's brightness. It's the clip's light, weighted by a curve
digitised from a published measurement of a collodion plate and integrated against a
spectrum built from each pixel's RGB. Red light barely registers, so reds and skin come out
dark, and a blue sky blows out to white.

**It's slow.** Exposures run for seconds. The plate integrates light for the whole exposure,
so anything that moved turns into a translucent ghost, denser the longer it stayed, and
anything that held still is sharp (which is why Victorian portrait studios kept head clamps).

And it was poured by hand, so the coating's thicker where it drained, bare where the pour
never reached, and marked where dust kept the silver bath off.

## What falls out

None of these is drawn on. Each is one stage of the plate doing what it does:

- **Reds go black, skies go white.** That's the spectral weighting on its own: in daylight,
  pure red exposes the plate to 7% of white, pure green to 2% and pure blue to 98%. A red
  neon is a dark shape; a cream skull is white.
- **Motion becomes a ghost**, with a density that's exactly the fraction of the exposure a
  thing spent in one place. A ring on an orbit stacks into a spiral. The window is a sliding
  box of `Exposure` seconds, held as a ring of `Buckets` bucket sums so the memory is a
  fixed number of frames at any exposure. The window's exact to within one bucket's width,
  and the harness measures that bound.
- **A take.** In `Take` mode the plate stays capped until the `Take` event, integrates for
  `Exposure` seconds, then holds the developed plate.
- **Pour marks.** The coating thickness follows thin-film drainage (√s along the path from
  the `Pour` corner to its opposite) and density scales with it, so the drain corner's
  heavier and the pour corner thin. `Bare Edge` is where the pour never reached, and
  `Defects` are dust specks and comets whose tails run down the drain.
- **The plate.** A tintype (silver over black japanned iron, warm), an ambrotype
  (silver over black glass, cooler) or a glass negative on a light box.

### The honest limit

The plate sees a spectrum built from three numbers per pixel, so the spectral weighting is
Smits' smooth reconstruction of an RGB rather than the scene's actual spectrum, and the
ultraviolet the plate also sees isn't there at all, because a clip's pixels say nothing about
it. The sensitivity curve is digitised from a published figure to about ±0.03, not taken from
a table. The lights are Planckian radiators at the CIE's colour temperatures rather than the
CIE daylight tables. The characteristic curve is a stated shape, with numbers chosen to sit
inside the published picture of a high-contrast, short-latitude material, not fitted to a
measured plate. Grain isn't modelled: collodion is extremely fine-grained, and at video
rasters it'd be smaller than a pixel. The bare edge and the comets are seeded shapes, not a
fluid simulation.

## Controls

| Group | |
| --- | --- |
| **Plate** | Plate (Tintype, Ambrotype, Negative), Light (Daylight, Tungsten, Flash), Development (γ 0.6–2.4), Sensitivity (±3 stops). |
| **Exposure** | Exposure (1/16–16 s), Mode (Continuous, Take), Take (event), Buckets (2–16). |
| **Coating** | Pour (Top Left, Top Right, Bottom Left, Bottom Right), Coating Var, Bare Edge, Defects. |
| **Output** | Tone (neutral to warm), Vignette, Mix. |

The defaults are a tintype in daylight at the plate's stated γ of 1.2, half a second of
exposure in eight buckets, poured from the top left with a modest drain, a little bare edge,
a few defects, and slightly warm. It's half a second rather than the seconds a real plate
took, because on Resolume's demo clips a full second turned every fast loop into streaks.
`Exposure` goes up to 16 s for a still subject.

## Presets in Resolume's preset menu

From v0.1.1, Resolume's own preset menu (the dropdown at the top of the effect's panel) has six
presets for SW Wetplate. Wetplate has no Preset control, so all six are Arena-only. Each sets
the Plate group, Exposure, the Coating group, Tone and Vignette:

- **Studio Tintype**: the defaults, named, so there's always a way back. A tintype in daylight,
  half a second of exposure, poured from the top left.
- **Ambrotype Glass**: the ambrotype plate with a longer exposure (a second), a little more
  development, poured from the top right with a gentler drain, a cooler silver and fewer
  defects.
- **Glass Negative**: the negative on its light box, with a lighter drain, a narrow bare edge
  and no vignette.
- **Long Exposure Ghosts**: the defaults with two seconds of exposure and half a stop more
  sensitivity, for longer trails.
- **Battered Plate**: tungsten light, heavy development (γ 1.58), poured from the bottom right
  with the coating variation at full, a wide bare edge, 38 defects, a warm silver and a heavy
  vignette.
- **Clean Fast Plate**: a flash exposure of a quarter of a second, with no coating variation,
  no bare edge, no defects and no vignette.

`presets/arena.json` has the exact names and values; the
[user guide](docs/USER-GUIDE.md) says what each control does.

There's nothing to install: the first time Arena or Avenue loads Wetplate, it writes them into
`Documents/Resolume Arena/Presets/Video Effects/SW Wetplate/` (Avenue's own folders in Avenue)
before Resolume reads that folder. Loaded anywhere but Resolume, it writes nothing. No preset
touches Mode (in Take mode the lens stays capped until Take is pressed, so a preset that
switched it could blank your plate), Buckets (a memory and quality trade-off, and changing it
empties the ring), Mix or Arena's Opacity. Take is a button Arena doesn't list, so no preset
can press it. Wetplate only replaces a preset it wrote and you haven't changed: edit one and
yours stays, delete one and it stays gone. Delete the `SW Wetplate` folder to get them all
back, or set `STOATWORKS_ARENA_PRESETS=off` to stop it writing anything.

## Status

**v0.1.1, and still early days.** v0.1.0 came out on 24 September 2026. v0.1.1 adds the
presets above, and:

- Preview, output and thumbnails show the same plate. Resolume draws each moment more than
  once, and every draw used to count as a new frame: each extra view shortened the exposure,
  and a Take press or a Mode or Buckets change fired again on every draw. Now a frame counts
  once, however many times Resolume draws it.
- Adding the effect no longer burns one frame into the plate. A moment after it started, when
  the plugin switched from the wall clock to Resolume's, one frame went in as a quarter of a
  second and stayed there for an exposure's length.
- Automating or dragging Exposure no longer shrinks the ghosts to a few frames. A bucket of the
  window now closes once it's a bucket's width old, not whenever Exposure re-grids the window,
  which on Resolume's clock was every change.
- Mix fades back to the clip including its transparency, so Mix 0 is exactly the clip. Mix 1 is
  still an opaque plate. Before, a transparent clip at Mix 0 came out opaque black.
- Adding the effect no longer runs a shell command (3.3 ms), and the log works when your home
  folder's name contains a quote. Inside Resolume the first instance also writes the presets
  above.
- It leaves Resolume's drawing state exactly as it found it after every frame and when it loads
  and unloads, and allocates no memory on a frame.

**macOS, v0.1.1 in Resolume Arena 7.29**: Resolume has only driven it through its REST API. It
loads, and every one of the six presets is listed under SW Wetplate and recalls exactly the
values `presets/arena.json` asks for, read back through the API. Each was drawn there as a
still on a test picture; none was watched moving, so the ghosts, the take and the fixes above
are proven by the harness, not in Resolume.

### Measured offline, on macOS

`tools/verify.sh` passes on this Mac (M4 Max, macOS 26.4) against a fresh universal Release
build, running every check at two rasters, 320×180 and 1280×720. From v0.1.1 that's fourteen
checks, run again on Apple's software renderer; the original eight run once more with every
frame drawn three times at one host time, as Arena draws; then the first constructor alone, and
the presets. Here's what it shows, in numbers:

| check | result |
| --- | --- |
| `--spectral` | under each of the three lights, pure red, green and blue expose the plate in the ratio of the computed weights to **3e-6** (tolerance from 2(n + 4) half-ULPs over n = 20 frames); white to 1 within 1e-7; in daylight red **0.074**, green **0.016**, blue **0.980** of white |
| `--ghost` | a 20 px square at 2 px/frame over a 30-frame window leaves a 78-column smear (w + v(n − 1)); every column reads (frames covered) / 30 within **2e-6**; the static square reads 1; black reads exactly 0 |
| `--bucket` | on every frame of a 31-frame run, the bucketed window is the exact 30-frame box mean within **0.1667** (the bound: 5 frames of one bucket's edge over 30), reaches exactly that bound, and equals the stated bucket rule to **2e-6**; the window's length is what the rule says on every frame |
| `--curve` | at three Developments (γ 0.6, 1.2, 2.4) every one of 41 steps is within **6e-7** of the stated curve (tolerance 1e-5); the floor reads fog and the ceiling fog + γL within the softplus residual; the mid-line secant sits in its derived band |
| `--drainage` | for all four pour corners, D/D₀ along the drain axis fits a + b√s with residual **2e-7** (tolerance 5e-5); a = 0.20000 (1 − 2V/3) and b = 1.20000 (V) to 1e-5 |
| `--take` | the plate reads exactly 0 before the take, changes on all 29 frames of the exposure, and from the frame Exposure seconds after the event is bit-identical for 41 frames |
| `--resize` | 30 frames of white, a resize to 1.5× and back, 30 of black: every pixel reads the exposure so far, 0.5, **exactly** (tolerance 4e-6) |
| `--negative` | six perturbed models — luma weights, one-frame integration, linear drainage, γ × 0.8, a resize that clears, a take that never ends — each **fails** its check |
| `--repeats` | from v0.1.1: the moving card with every frame drawn three times at one host time, against drawn once, 60 frames, in declared seconds and in Resolume's milliseconds through the unit vote: **0** of 180 draws beyond 4 ulp + 2⁻²⁴ of the instant drawn once, and the ring's seconds equal after every instant. v0.1.0: 179 of 180 out (worst 7.4/255), the seconds different after all 60 |
| `--handover` | from v0.1.1: on Resolume's clock (milliseconds from 1e5 s, the unit voted on frame 4), a square moving 2 px a frame for 15 frames: the ring holds **0.250000 s**, fifteen frames' worth, and every column reads (frames covered) / 15 within 8e-8, drawn once or three times. v0.1.0: 0.483 s (0.596 s drawn three times) |
| `--automate` | from v0.1.1: Exposure moved every frame at host time 1e5 s, by an LFO and by a drag from 0.5 s to 1 s: the window never falls below Exposure less a bucket and a frame (closest **+0.033 s**), and under the LFO the picture stays within the `--bucket` bound of the exact box mean (0.133 against 0.167). v0.1.0: 0.30 s short, and 0.80 off |
| `--alpha` | from v0.1.1: a keyed still: alpha **1** everywhere at Mix 1; at Mix 0 the output is the input, alpha and all, and at Mix 0.5 the premultiplied mix of the two, both **exactly**. v0.1.0: opaque at Mix 0 (worst 1.00) |
| `--alloc` | from v0.1.1: **0** heap allocations by the plugin over 30 steady frames, the GL driver's own not counted. v0.1.0: 30 |
| `--glstate` | from v0.1.1: after six draws, **0** items of the host's GL state left changed, from a default host and from a dirty one (textures on all sixteen units, a program, a vertex array, blend and scissor on), and the dirty host's picture is the default host's; InitGL and DeInitGL leave **0** on both hosts too. v0.1.0: 8 and 128 left changed; before InitGL was wrapped it left 2 on the dirty host (the vertex array and the array buffer) |
| `--repeat 3` | from v0.1.1: the original eight checks (`--spectral` to `--negative`) pass again at 320×180 with every frame drawn three times. On v0.1.0's code `--ghost` (a 0.75 s window for 0.5 s), `--bucket` and `--resize` failed |
| `--construct` | from v0.1.1: the first constructor takes **11–17 µs** (bound 1 ms) and makes no log folder; InitGL makes it, through a path with a quote in it. v0.1.0: 3,262 µs, and no log under a quoted path |
| Arena presets | from v0.1.1: the preset XML compiled in is what `presets/arena.json` says (the preset kit's `build . --check`) |
| mutation | one character of the shipped GLSL (`sqrt( s ) - 2.0 / 3.0` → `sqrt( s ) + 2.0 / 3.0` in the coating) was caught by `--drainage`, then reverted |
| `tools/sweep.py` | all **15** controls measurably change the picture (Take under Take mode) |
| shaders | all 6, as the plugin assembles them, compile through `glslc`; no GLSL 4.10 reserved word as an identifier |
| weights | `source/Spectral.h` recomputes from the script's tables byte for byte; Smits' complementary pairs sum to white within 0.072 |
| `--pipe` | 2.5 frames in, exactly 2 out; an unknown cue refused; a closed stdout and a failed render exit 1; an option cue steps, an event cue fires on its frame |
| the bundle | universal (`x86_64 arm64`), exports `plugMain`, ad-hoc signs; `oxbow` reports `SW Wetplate` / `WT01` / `effect` and renders 120 frames through `plugMain` |

Render cost at the defaults, best of three runs of 60 frames after a warm-up, `glFinish`
both sides, on a GPU shared with other work: **0.12 ms** at 720p, **0.29 ms** at 1080p and
**1.14 ms** at 4K, which is under a tenth of a 60 fps frame. The state held across frames at
the default eight buckets is (Buckets + 2) R32F frames: **35 MB** at 720p, **79 MB** at
1080p and **316 MB** at 4K, and that is all of it: the buffers have no depth attachment.
Sixteen buckets at 4K is 570 MB. These are macOS figures only.

### Not established

**In Resolume on macOS it's only been driven through Arena's REST API** (above): it loads,
and its presets list, recall and draw as stills. Everything in the table was compiled,
rendered and measured offline against the real plugin class in a headless CGL context, plus
an `oxbow` load, and every check also passes on Apple's software renderer
(`WTTEST_RENDERER=software`), which is what CI's macOS runner has. CI itself runs only the
original eight checks at 320×180; the v0.1.1 checks run in `tools/verify.sh`, not in CI.

**Windows, in Resolume Arena 7.27.1** (win-lab, Mesa llvmpipe, no GPU, 2026-09-24): the
v0.1.0 DLL loads from Extra Effects and registers as `SW Wetplate` / `WT01` / effect, all 21
host controls match the declaration, it renders, and Arena's log stays clean. That's 8 of the
fleet gate's 9 checks. Thirteen controls moved the picture. Exposure and Buckets read dead,
because the gate's carrier is a still, and a still integrates to the same plate at any window
(a Buckets change resets a ring that refills with the same still before the probe reads it).
Take is an event the gate can't press. The harness's `--ghost`, `--bucket` and `--take`
checks measure all three from the picture. Software rendering says nothing about a GPU or
about speed. v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 8 checks, and its one failure was controls that can't act on its single still picture.

What Resolume's clock does to the bucket grid over a long session hasn't been watched: the
harness runs the plugin at Resolume's order of host time (1e5 s, and in milliseconds through
the unit vote), but only for a few seconds of frames. Changing Buckets or Mode still empties
the ring. If Resolume draws thumbnails at a different size through the same instance, the
plate would be resampled on every draw; that hasn't been checked. The look has been seen on a
synthetic card and on Resolume's bundled demo clips through `wttest --pipe` (the project
video), but never on camera footage of people or places, which is where a blue-blind plate
would show most. There's no OpenFX port, and no Preset control: the six presets live only in
Resolume's own menu. There is a [user guide](https://stoatworks-labs.com/software/wetplate/guide/). The
browser demo below runs the plugin's shaders; its ring, window and take are a port that only
a reader checks, and its sum pass is the page's own.

## Browser demo

[wetplate-demo.stoatworks-labs.com](https://wetplate-demo.stoatworks-labs.com/) runs the
plugin's own shaders in WebGL2 on generated moving clips, with every control the plugin
declares (Take is a button under the picture; Buckets is a dropdown). The shader bodies are
copied unedited and `demo/tools/check_shaders.py` (run by `tools/verify.sh`) fails if a
character drifts. One of the six won't compile in a browser: the sum pass indexes its sixteen
bucket samplers with a loop variable, which GLSL ES 3.00 doesn't allow, so the page carries
it anyway, shows the compiler's refusal on screen, and sums the same buckets in the same
order with a one-bucket pass of its own, drawn additively. The CPU half (the clock, the ring
of bucket sums and its window, the take, the resample on a resize, the control laws in
`Controls.cpp`, the weights in `Spectral.h`) is a hand port to JavaScript, and nothing checks
a port except a person reading it. From v0.1.1 the port carries the repeat guard (a frame
whose clock hasn't moved adds nothing), Take, Mode and Buckets waiting for a frame that moves,
and the rule that closes a bucket once it's a bucket's width old; the page's Mix fades alpha,
because its shaders are the plugin's. Driven frame by frame on the same 31 frames of colour bars
at 960×540, the page and `wttest --pipe --fps 60` agree to within 1/255 on every pixel of
frame 30 (measured once, 2026-09-24, on v0.1.0, SwiftShader against Metal GL).
`demo/vendor/` is the
shared kit from `stoatworks-backend/resolume-demo`, and a push to main redeploys the Worker.

## Build

Needs CMake 3.15+, a C++17 compiler, and the FFGL SDK submodule.

```bash
git clone --recursive https://github.com/stoatworks-labs/wetplate
cd wetplate
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
cmake --install build     # into ~/Documents/Resolume Arena/Extra Effects
```

macOS builds are universal (Apple Silicon + Intel) by default; add
`-DCMAKE_OSX_ARCHITECTURES=arm64` for a faster dev build. Windows needs GLEW via vcpkg.

## Building and testing

The offline harness renders the real plugin class headless, on a synthetic 60 fps clock:

```bash
./build/wttest --out /tmp/frame.png --size 1920x1080   # the moving card
./build/wttest --list                                  # every control, kind and default
./build/wttest --spectral --ghost --bucket             # each claim, measured
./build/wttest --curve --drainage --take --resize
./build/wttest --negative                              # and the checks can fail
./build/wttest --repeats --handover --automate         # repeat draws, Resolume's clock, automation
./build/wttest --alpha --alloc --glstate               # Mix's alpha, no allocation, the host's GL state
./build/wttest --ghost --repeat 3                      # any check with every frame drawn 3 times
./build/wttest --construct                             # alone: the first constructor
./build/wttest --bench                                 # 720p, 1080p, 4K, and the state held
python3 tools/sweep.py                                 # no control is silently dead
python3 tools/spectral_weights.py --check              # the weights recompute
python3 demo/tools/check_shaders.py                    # the browser demo's shaders are the plugin's
tools/verify.sh                                        # all of it, on a fresh universal build
```

Every check takes `--size`; run it at 320×180 as well as the raster you care about.
Footage goes through the real shaders with `--pipe`, in the fleet's frame format:

```bash
ffmpeg -i in.mov -f rawvideo -pix_fmt rgba - \
  | ./build/wttest --pipe --size 1920x1080 --fps 30 --script cues.txt \
  | ffmpeg -f rawvideo -pix_fmt rgba -s 1920x1080 -i - out.mov
```

The presets in Resolume's menu are written by hand in `presets/arena.json`.
`arena_presets.py build .`, from the fleet's preset kit
(stoatworks-backend/resolume-presets), turns that into the XML under `presets/arena/`, which
is committed and compiled into the plugin, and `tools/verify.sh` checks it is current.

[`CLAUDE.md`](CLAUDE.md) has the full command reference, and [`AGENTS.md`](AGENTS.md) the
model and the traps.

<!-- attributions:start -->
This project is built on other people's work — see [ATTRIBUTIONS.md](ATTRIBUTIONS.md).
<!-- attributions:end -->

## Licence

MIT — see [LICENSE](LICENSE).
