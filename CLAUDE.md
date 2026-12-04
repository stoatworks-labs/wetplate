# wetplate

A collodion wet plate — blue-sensitive and seconds long — as an FFGL **effect** for
Resolume Arena/Avenue. C++/GLSL, CMake MODULE → universal `.bundle` (macOS) + Windows
`.dll`. MIT.

Read `AGENTS.md` before changing the spectral weights, the bucket ring, the curve or
the coating.

## Commands (CMake)
- Configure: `cmake -B build -DCMAKE_BUILD_TYPE=Release`
- Fast dev build: add `-DCMAKE_OSX_ARCHITECTURES=arm64`
- Universal (what ships): `cmake -B build-universal -DCMAKE_BUILD_TYPE=Release`
- Build: `cmake --build build --parallel`
- Install into Arena: `cmake --install build` — **not run from a session**, it writes
  into `~/Documents/Resolume Arena/Extra Effects`
- Render a frame offline: `./build/wttest --out /tmp/f.png --size 1920x1080`
  (90 frames of the moving card at a synthetic 60 fps, then the last one)
- Set anything by name: `--set "Plate=2" --set "Exposure=0.375" --set "Buckets=12"`
  (0..1 for sliders, the real integer for Buckets, the element index for options;
  `--set "Take=1"` is one press before the first frame)
- List parameters, kinds, defaults and ranges: `./build/wttest --list`
- Other sources: `--source flat --level 0.5`, `--source white`, `--source black`
- The exact GLSL the plugin compiles: `./build/wttest --dump-shaders DIR`
- Recompute the spectral weights: `python3 tools/spectral_weights.py` (`--print` to see
  them, `--check` to compare with the committed `source/Spectral.h`)
- Footage through the real shaders — **`--pipe`**, raw RGBA frames in, raw RGBA frames
  out, with `--size WxH`, `--fps N` (frame n is clocked at n / fps) and an optional
  `--script` of `frame Parameter Name value` cues. A slider ramps linearly between
  cues; an option, a boolean and an integer STEP (they hold the last cue at or before
  the frame); an event fires on its cue frame only. A cue naming no parameter is refused
  with exit 2, a partial frame at the end of stdin ends the stream cleanly, a failed
  render or a closed stdout exits 1:
  `ffmpeg … -f rawvideo -pix_fmt rgba - | ./build/wttest --pipe --size 1920x1080 --fps 30 [--script cues.txt] | ffmpeg …`
- Trace the clock and the ring per frame: `WETPLATE_TRACE=1 ./build/wttest …`
  (one line per draw on stderr: now, dt, cell, current slot, and `repeat` on a repeat
  draw; read once at InitGL)
- Draw as Resolume does, with any mode: `--repeat N` draws every frame N times at one
  host time (preview, output, thumbnails); `--host-clock ms` sends SetTime in
  milliseconds from 1e5 s and leaves the unit to the vote, against a synthetic wall
  clock (`s`, declared seconds, is the default). verify.sh runs the physics list at
  `--repeat 3`, not under `--host-clock ms`

## Verify
- Everything: `tools/verify.sh` (fresh universal build + the weights recompute + glslc
  + the reserved-word grep + the demo's shaders + the 14 checks at 320x180 AND
  1280x720 AND on the software renderer + the original 8 at `--repeat 3` +
  `--construct` alone + --pipe + the sweep + the bundle and oxbow + the Arena presets;
  ends "all checks passed")
- Pure R, G, B expose in the ratio of the computed weights, each light: `./build/wttest --spectral`
- A moving square's smear is (frames covered) / n: `./build/wttest --ghost`
- The bucketed window is the box mean within one bucket's edge: `./build/wttest --bucket`
- A grey wedge maps through the stated curve: `./build/wttest --curve`
- Density along the drain axis is a + b √s: `./build/wttest --drainage`
- The plate stops changing exactly Exposure after the Take: `./build/wttest --take`
- A resize mid-exposure carries the exposure across: `./build/wttest --resize`
- The checks can fail: `./build/wttest --negative` (7); one perturbation verbosely:
  `./build/wttest --perturb BITS --ghost` (bits in `Model.h`). The v0.1.1 checks have
  no Perturb bit: each failed on v0.1.0's code (AGENTS.md, *Added for v0.1.1*)
- Resolume's habits (v0.1.1), GL:
  - `--repeats`: every frame drawn 3 times at one host time = drawn once, in declared
    seconds and Resolume's ms through the vote (4 ulp + 2^-24 a value, because the
    software renderer is not bit-repeatable; the ring's seconds equal)
  - `--handover`: on Resolume's clock the frame the unit is voted on weighs one frame
    and the exposure so far stays in the window
  - `--automate`: Exposure moved every frame (an LFO, a drag) at host time 1e5 s keeps
    its window
  - `--alpha`: alpha 1 at Mix 1; Mix 0 is the input exactly, alpha and all
  - `--alloc`: no `operator new` in a steady frame (allocations with Apple's GL or Metal
    on the stack not counted)
  - `--glstate`: the host's GL state survives InitGL, every draw and DeInitGL, default
    and dirty hosts
- `--construct` (alone, first in its process; any other check on the line is ignored):
  the first constructor under 1 ms, no log folder until InitGL, through a path with a
  quote in it
- Every check takes `--size WxH`. CI runs only the original eight (`--spectral` to
  `--negative`) at 320x180, plus `--names`, the weights check and the sweep; the v0.1.1
  checks, `--repeat 3` and `--construct` run in verify.sh only
- CI's renderer, on this Mac: `WTTEST_RENDERER=software ./build/wttest --resize --size 320x180`
  (Apple's software renderer, not repeatable at the last bit; verify.sh runs all 14 on it)
- The Arena presets are current: verify.sh's "Arena presets" step runs the kit's
  `arena_presets.py build . --check` (kit path overridable with `ARENA_PRESETS_KIT`;
  skipped loudly without the backend checkout)
- No name over 16 characters, none duplicated: `./build/wttest --names`
- No dead controls: `python3 tools/sweep.py` (`--size WxH`, `--jobs N`)
- Render cost and the state held: `./build/wttest --bench` (best of three; the GPU here is shared)
- What a host sees: `~/Projects/resolume/oxbow/build/oxbow probe build-universal/Wetplate.bundle`
- The browser demo's shaders are the plugin's, character for character: `python3 demo/tools/check_shaders.py`
  (in verify.sh). The demo's CPU half (`demo/plugin.js`: the clock, the ring, the window, the take,
  the laws) is a hand port; only a reader checks it. Its sum pass is the page's own, because the
  plugin's will not compile in GLSL ES 3.00 — see AGENTS.md, *The browser demo*.
- Deploy the demo: `cf-run npx wrangler deploy` from the repo root (a push to main also deploys it);
  verify by content: `curl -s 'https://wetplate-demo.stoatworks-labs.com/?cb=1' | grep -o '<title>[^<]*'`

## Arena presets
- SW Wetplate (`presets/arena/Video Effects/SW Wetplate/`) has six, all Arena-only
  (there is no Preset control): Studio Tintype, Ambrotype Glass, Glass Negative, Long
  Exposure Ghosts, Battered Plate, Clean Fast Plate. Ledger `WT01`
  (`arena_presets_embed(wetplate_core … WT01)`).
- **`presets/arena.json` is hand-written.** Edit it, then
  `python3 ~/Projects/infrastructure/stoatworks-backend/resolume-presets/arena_presets.py build <worktree>`
  for `presets/arena/**.xml`, compiled in by `cmake/ArenaPresets.cmake`. Commit both:
  the build only embeds the XML. Choices are by option NAME, looked up in
  `presets/arena-schema.json`.
- `keep`: Mode (Take mode caps the lens until Take is pressed), Buckets (memory/quality,
  and a change resets the ring), Mix, Opacity. Take is an event Arena doesn't list, so
  no preset can press it. The About block is never carried.
- `presets/arena-schema.json` is `arena_presets.py harvest <worktree>` against a
  running Arena; redo it when a control changes. `check` and `shots` need Arena
  restarted on the new build.
- `source/ArenaPresets.{h,cpp}` and `cmake/ArenaPresets.cmake` are vendored by the
  kit's `sync.sh`; edit the master. The constructor calls `installBundled`, which
  writes only inside Arena/Avenue, once per process, and never deletes: keep preset
  names stable once shipped.

## Notes
- **The plate is a process, not a grade.** Exposure through Smits' spectral rule with
  the plate's weights → a ring of bucket sums → the window's mean H → the
  characteristic curve on a coating of thickness h → silver over black (or a negative
  on light). `Model.h` and `Spectral.h` hold the numbers; the `kModel` GLSL library in
  `Shaders.cpp` holds the arithmetic. A wrong curve is a GLSL fix.
- **The weights are generated.** `source/Spectral.h` is written by
  `tools/spectral_weights.py` from a digitised sensitivity curve and Smits' table; edit
  the script, never the header. `verify.sh` refuses a header that does not recompute.
- **Time is reduced in double on the CPU.** Which bucket a frame goes in, what a frame
  is worth, whether a take is over: all decided here. Nothing absolute crosses into
  GLSL; the shaders see a per-frame `Dt` and per-bucket weights.
- **The buckets survive a resize by being resampled, not reallocated.** A reallocated
  `PassBuffer` is a cleared one. `--resize` checks it.
- **Exposure at a multiple of 1/8 is a power of two of seconds**, exactly. A window of
  0.50000002 s put the bucket grid a frame late by the sixth bucket; the harness found
  it and the law was changed to land exactly.
- **Take is edge-triggered** on the value crossing 0.5, so a host restating 1.0 does
  not fire it again.
- **Alpha 1 at Mix 1 only.** A plate is opaque, and Resolume's demo clips carry alpha.
  From v0.1.1 Mix fades colour and alpha, premultiplied (alpha = mix(src.a, 1, Mix)),
  so Mix 0 is the input exactly.
- **Repeat draws:** Resolume draws every instant 2+ times at one SetTime. In
  `nowSeconds`, a step under `kRepeatSeconds` (0.0005 s; raw units until the unit is
  known) is a repeat for up to `kMaxRepeats` (8) in a row: it returns the last time
  and adds nothing (no dt, no bucket, no take, no Mode or Buckets change). More than 8
  in a row is a stopped clock: every call counts again, at 1/240 s.
- **The wall-to-host hand-over shifts `lastNow`, `takeStart` and every bucket start**
  by the difference of the two origins (`handoverShift`), on the frame the unit is
  voted. Miss one and a frame is burned in as 0.25 s, or the window or a take jumps.
- **A bucket closes once it is a bucket's width old** (or the clock runs back), never
  on a change of cell index: at Resolume's ~1e5 s a cell index re-grids by thousands
  on any Exposure change.
- **`HostGLState` (`GLState.h`) wraps ProcessOpenGL, InitGL and DeInitGL**: the host's
  viewport, clear colour, blend/depth/cull/scissor, blend function, program, VAO,
  array and unpack buffers, framebuffers, unpack alignment, active unit and units 0-15
  restored on every return; blend, depth, cull and scissor off and no unpack buffer for
  the passes. Interleaved `Scoped*` binding helpers left unit 1 bound to the coating
  before it, and InitGL's quad left a dirty host's VAO and array buffer at 0
  (`--glstate`: 2 items before InitGL was wrapped, 0 after).
- **Never call `diag::init` from the constructor**: InitGL calls it (mkdir(2) per path
  component, never a shell), and reads `WETPLATE_TRACE` once. The constructor is
  microseconds but does touch the disk inside Resolume: `installBundled` writes the
  presets on the first instance, and its logger (`presetLog`) calls `diag::init` itself.
- **No allocation per frame**: the coating cache key is a struct (`CoatingKey`), not a
  string; `--alloc` holds it at 0.
- **`Perturb` bits and `Probe` are test hooks**, always 0 in the plugin; they exist so
  `--negative` can prove the checks fail and so the checks can read H raw.
- **Parameter names must be unique** — `--set` and the sweep find them by name.
- `SetParamInfo` clamps a STANDARD default into 0..1 before `SetParamRange` can widen
  it, so every slider is 0..1 and `Controls.cpp` holds the units, with inverses.
  `FF_TYPE_INTEGER` is exempt: Buckets holds its real value. Options are mapped by
  index in `Controls.cpp`.
- Override `SetTextParameter` to return FF_SUCCESS for the About block, or no host can
  instantiate the plugin at all.
- `wetplate_core` is an OBJECT library, not STATIC — the plugin registers itself from a
  file-scope constructor nothing references by name.
- `FFGLScopedFBOBinding.h` is not in the umbrella header; include `<ffglex/FFGLScopedFBOBinding.h>`.
- macOS build must be universal. Verify with `lipo`, never the build log.
- GLSL 4.10 reserved words are not identifiers: `patch sample input output filter
  common active half layout flat packed` and the rest of s3.6; `verify.sh` greps the
  dumped shaders for them. MSVC has no `M_PI` and `far`/`near` are macros there.
- FFGL id is `WT01`, display name `SW Wetplate`.
- Released v0.1.0 (2026-09-24); v0.1.1 next (the Arena presets and the host fixes).

## Not done yet
- **In Resolume on macOS, only driven through REST**: v0.1.1 loaded in Arena 7.29, all
  six presets listed and recalled exactly (`arena_presets.py check`) and drawn as stills
  (`shots`), never checked moving. Everything numeric is measured offline on macOS
  against the real plugin class in a headless CGL context, plus an `oxbow` load.
- On Windows the v0.1.0 DLL ran in Arena 7.27.1 on win-lab (software rendering) through
  the fleet gate: 8 of 9, Exposure and Buckets dead on the still carrier; the verdict is
  in AGENTS.md and the README. v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 8 checks, and its one failure was controls that can't act on its single still picture.
- Seen on the synthetic card and on Resolume's bundled demo clips through `--pipe` (the
  project video); never on camera footage of people or places.
- Changing Buckets or Mode resets the ring. A thumbnail drawn at another size through
  the same instance would run the resize resample on every draw (unchecked).
- No OpenFX port, no Preset control (the six presets are Arena-only), no seed control.
  The browser demo's CPU half is a port nothing checks but a reader (`demo/`), now with
  v0.1.1's repeat guard, event gating and bucket rule; its sum pass is the page's own.
- `StoatworksAbout.h` and `ATTRIBUTIONS.md` are GENERATED by the backend's sync scripts;
  do not hand-edit them. The user guide is `docs/USER-GUIDE.md`, rendered to the site and
  `docs/USER-GUIDE.pdf` by the website's `build_guides.py`.

## Diagnostics

`source/Diag.{h,cpp}` — log file only, no crash handler (this runs inside Resolume).
The folder and file are made at InitGL (or by the preset installer's first line inside
Resolume), never by a shell; `WETPLATE_LOG_DIR` overrides the folder.

    ~/Library/Logs/wetplate/wetplate.YYYY-MM-DD.log        (macOS)
    %LOCALAPPDATA%\wetplate\logs\wetplate.YYYY-MM-DD.log   (Windows)
