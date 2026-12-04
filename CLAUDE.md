# slipstream

Hyperspace, warp, wormholes and a black hole for Resolume Arena/Avenue, as two FFGL
plugins from one core: a camera flying through space with its shutter open. C++/GLSL,
CMake MODULE → universal `.bundle` (macOS) + Windows `.dll`. MIT.

| | id | display name | bundle | type |
| --- | --- | --- | --- | --- |
| space, with stars in it | `SR01` | `SW Slipstream` | `Slipstream.bundle`, `com.stoatworks.ffgl.slipstream` | source |
| the clip as the view ahead | `SR02` | `SW Slip Over` | `Slipstream Over.bundle`, `com.stoatworks.ffgl.slipstream.over` | effect |

Read `AGENTS.md` before touching the streak's closed form (the star shaders), the journey
(`Flight.cpp`), the orbit table (`Geodesic.cpp`) or the black hole's rays (the scene
shader's second half).

## Commands (CMake)
- Configure: `cmake -B build -DCMAKE_BUILD_TYPE=Release`
- Fast dev build: add `-DCMAKE_OSX_ARCHITECTURES=arm64`
- Build: `cmake --build build -j8`
- Install to Resolume: `cmake --install build` (both bundles into Arena's Extra Effects)
- Render offline: `./build/sliptest --out /tmp/frame.png` (the source on its defaults, 3 s in)
- The Over: `./build/sliptest --over --out /tmp/over.png` (the night-city card as the clip),
  or `--clip clip.rgba` (raw RGBA at `--size`, top row first)
- List parameters: `./build/sliptest --list` (`--over` for the effect's)
- Set anything by name: `./build/sliptest --set "Look=Black Hole" --set "Hole Size=0.4"`
  (a standard control takes the host's 0..1; an option takes its element's name; anything
  that is neither is refused)
- Hold a moment of the journey: `--set Drive=Fader --set Journey=0.5` (0 normal space,
  0.5 in transit, 1 normal space again). A Fader jump lands in one frame: to see the frames
  on the way, ramp Journey with `--script`.
- Later settings: `./build/sliptest --at 90 "Jump=1"`; start mid-journey: `--phase 0.4`
- Film: `./build/sliptest --film 600 --size 1280x720 --script cues | ffmpeg -f rawvideo -pix_fmt rgba -s 1280x720 -r 60 -i - out.mp4`
- As Resolume draws: `--repeat N` (any mode) draws every frame N times at one SetTime
  (preview, output, thumbnails); the picture must not change.
- A clip through it: `ffmpeg -i in.mov -vf fps=60 -f rawvideo -pix_fmt rgba - | ./build/sliptest --over --pipe --size WxH | ffmpeg …`
- The summary line of `--out` gives J, the distance flown, the distance flown while the
  shutter was open (in D), the flash and the black hole's distance.

## Verify
- Everything: `tools/verify.sh` (shader hygiene, `glslc`, the submodule pin, a fresh
  universal build with no warnings, both bundles through lipo, plist, ad-hoc signature,
  `oxbow probe` and `selftest`; every GPU check at 1280x720 and 320x180; most of them again
  on Apple's software renderer (not `--settle`, `--diag` or `--alpha`: verify.sh's comment
  says why); `--offline`; `--pipe` for both; the Repeats section (8 renders drawn once and
  with `--repeat 3`, byte-identical); the negative controls; 23 mutants; the sweep; the kit's
  "Arena presets" step; the bench; about 18 minutes). In a sandboxed Claude session set
  `TMPDIR` to a writable scratch directory, or `glslc.sh` hangs on its heredoc. It loads
  both bundles in `oxbow` from `~/Projects/resolume/oxbow/build/oxbow` or `OXBOW=...`, and
  skips that step (saying so) when there is none: build oxbow out of tree (`cmake -S
  ~/Projects/resolume/oxbow -B <scratch>`) rather than in its shared checkout.
- **No GL** (`--offline` runs these and their negatives): `--journey` (each Drive's timings,
  J only forward, every whole-frame Transit Time and every Cruise Time the slider gives on a
  host's clock, the Fader's wrap), `--geodesic` (the orbit table against weak
  field, Bozza's strong-deflection limit and a quadrature of the first integral, and that it
  reaches every ray of the approach), `--planck` (the blackbody colours against Kang et al.'s
  Planckian locus), `--names`, `--cues`.
- **The streaks**: `--streak` (one star against a simulated open shutter, light per unit
  length and in all), `--energy` (a star's whole light at rest and at three speeds),
  `--copies` (past one pass of the field a shutter, against the simulated periodic field).
- **The Over**: `--identity` (at rest, every look, Stars 0, the default Cruise Speed: the
  clip back to the bit; a hair into a jump, the clip as sharp), `--smear` (a point of the
  clip under hyperspace's smear: the inward segment, evenly lit, A / k; cruising smears
  nothing).
- **The black hole**: `--shadow` (its size against Synge's closed form), `--einstein` (a dot
  behind it, the ring, against the harness's own RK4 ray), `--disc` (Doppler 0 symmetric,
  the approaching side brighter and bluer, the face-on profile against the harness's own
  rays and sqrt( 1 - 3/r )), `--ring` (the corona along the harness's own rays; the brightest
  ring on the shadow's edge), `--approach` (coming in from 100,000 GM/c², the Over is the
  clip wherever the bending is under a tenth of a pixel; GPU only), `--plunge` (the frame
  that crosses the white hole late is dark, not plain space).
- **The Wormhole**: `--chord` (streaks whose ends the whirlpool turns apart fade; the rest
  are whole).
- **The rest**: `--clock`, `--seam`, `--resize` (bit-identical on the GPU; on the software
  renderer it can miss by about 2e-6 when the machine is busy, old code too, and passes run
  alone).
- **Resolume's habits (v0.1.1)**: `--settle` (2: the clock's unit left to the vote, frames
  paced in real time; no frame of points or leap at the switch, then a sixtieth of a second's
  flight each), `--state` (20: a dirtied host state -- program, units 0-7, both framebuffers,
  VAO, array buffer, blend and its equation, scissor, alignments -- back unchanged from
  InitGL, four draws of each look and DeInitGL, both plugins; the picture against a clean
  context's, bound 0.5 levels: 0 on the GPU, under 0.03 on the software renderer, which is
  not bit-identical across contexts), `--alpha` (13: the source composited straight against
  its developed exposure, the Over at rest with a keyed clip, alpha 0 and 0.5 through the
  smear and the rubber band, an opaque clip exactly opaque), `--diag` (2: the first
  constructor quick with no log folder, InitGL making it through a `'` and a `"`; its own
  process, since the log opens once a process, and not in `--negative`).
- `Rig::Output()` is the picture as Resolume composites it: it premultiplies the source
  (Resolume reads a source as straight). `Rig::RawOutput()` is what the plugin wrote.
- The checks can fail: `./build/sliptest --negative` (21 wrong models), `tools/mutate.sh`
  (23 mutants).
- No dead controls: `python3 tools/sweep.py` (both plugins).
- Render cost: `./build/sliptest --bench`.
- `SLIPTEST_RENDERER=software` runs any of it on Apple's software renderer.
- `SLIPTEST_TRACE=1` with `--streak`, `--copies`, `--smear` or `--disc` prints the bins.

## Notes
- **Light is exposure until the composite.** Everything adds in exposure (half float);
  the composite develops it as film, 1 - exp( -E ) per channel. The clip comes in through
  the inverse (`kIntakeFragment`), so the Over at rest (Stars 0) is the clip to the bit. Fade
  the clip with `fadeLight()` (in light), never by scaling its exposure. Anything that moves
  the clip by even a hundredth of a pixel moves its hard edges by levels (a lit window is 60
  times its wall in exposure), so a check on the Over measures a mean or a sharpness where
  the geometry moves, never equality.
- **Distances are in field units; speeds and Clip Depth are in D = 4 of them.** Two bugs
  so far came from mixing them. `Flight.cpp` multiplies by `kDepth` at the one place it
  integrates; anything new that turns a D into a distance does the same.
- **The camera's distance never reaches the GPU whole:** `PhaseZ()` is it mod D (stars),
  `LongZ()` mod 256 units (tunnel and clouds, whose noise lattices wrap there).
- **J only moves forward** except under Drive Fader, where it follows Journey both ways but
  is circular: a jump back of more than half a trip has gone round (a looping ramp's wrap
  from 0.99 to 0 flies a hundredth forward, not the whole trip backwards). A jump abandoned
  halfway carries on through and out. Leaving either rest (J 0 or 0.5) steps J off it by at
  least an ulp, whatever is left of the frame.
- **The black hole's tables are built once** (`geodesic::Get()`, about a tenth of a second,
  on first use) and read by hand with `texelFetch` (`tableAt`), so their interpolation is
  float and not the filter unit's fixed point.
- **GLSL**: reserved words (`patch sample input output filter common active half layout
  flat packed`) and `noise1`–`noise4` must not be names; `verify.sh` greps. `smoothstep` is
  undefined with edge0 >= edge1: every fade down is `1 - smoothstep( low, high, x )`.
  `kSceneFragment` is two adjacent raw strings (MSVC's literal cap); `glslc.sh` joins them.
- All host parameters are 0..1 and mapped in `Controls.cpp`; options hold the element
  index; Jump acts on the rising edge.
- **Repeat draws:** Resolume draws every instant 2+ times at one SetTime. In
  `ProcessOpenGL`, a host step under `kRepeatSeconds` (0.0005) is a repeat for up to
  `kMaxRepeats` (8) in a row (`drawnHostTime`, `repeatRun`): the journey, camera, flash age
  and spin and disc clocks stay put and the last frame's dt (`frameDt`) is reused, so the
  shutter keeps its time. The controls are still read fresh, so a Jump pressed between two
  draws of one instant waits for the next frame. After 8 a stopped clock counts again, with
  dt 0: points, by design.
- **The frame the clock's unit settles on** steps by the wall clock's own step
  (`settledStep`), not 0 (a frozen frame of points) and not across the two clocks.
- **Resolume reads a SOURCE's output as straight alpha**, an effect's as premultiplied. The
  composite works premultiplied and the source divides by alpha last (`StraightAlpha` 1;
  the Over sends 0). The Over's clip texture carries TRANSPARENCY, 1 - a, not coverage, so
  an opaque clip's is exactly 0 after any filter or mip; the scene's alpha is
  `max( 1 - transparency, opaque )`. Beyond the frame, the wormhole's mouth and the black
  hole's shadow and disc are opaque.
- **`ScopedGLState` (`GLState.h`) wraps InitGL and ProcessOpenGL** and restores program,
  draw and read framebuffers, units 0-7 and the active one, VAO, array buffer, blend and
  its equations, viewport, clear colour, colour mask, pack/unpack alignment. The ffglex
  `Scoped*` helpers reset bindings to 0, not to the host's. `setAdditiveBlend` must set
  `GL_FUNC_ADD` itself (Hyperspace and Warp were 255 levels off under a host's
  `GL_FUNC_REVERSE_SUBTRACT`). DeInitGL only deletes.
- **Never call `diag::init` from the constructor**: InitGL calls it; the folder is made by
  mkdir(2) a component at a time, never a shell (an apostrophe broke `mkdir -p`; 4.8 ms
  -> 0.6 ms). Inside Resolume the constructor does touch the disk: `installBundled` writes
  the presets, and its logger (`presetLog`) calls `diag::init` itself.
- The first InitGL in a process takes about 71 ms, about 56 ms of it the lookup tables
  (once per process).
- Override `SetTextParameter` to return `FF_SUCCESS` for the About block, or no host can
  instantiate the plugin.
- `slipstream_core` is an OBJECT library: each plugin registers itself from a file-scope
  constructor nothing references.
- The macOS build must be universal. Check with `lipo`, never the build log.
- **Generated, do not edit:** `source/StoatworksAbout*.h` (stoatworks-backend
  `scripts/sync-about.py`, from the website's projects.json), `ATTRIBUTIONS.md` and the
  README's `attributions` block (`scripts/sync-attributions.py`), `.github/ISSUE_TEMPLATE/`
  (`scripts/sync-issue-templates.py`) and `.github/FUNDING.yml` (the fleet's, byte for byte).
  Edit their sources in the backend.
- Public: `github.com/stoatworks-labs/slipstream`, checkout `~/Projects/resolume/slipstream`
  (built in `~/dev/slipstream` and moved). Changes go through a worktree. Released v0.1.0
  (2026-10-25); v0.1.1 next (the Arena presets and the host fixes).

## Arena presets
- Twelve, all Arena-only (no Preset control). SW Slipstream
  (`presets/arena/Sources/SW Slipstream/`): Clean Lightspeed, Blue Tunnel, Rubber-Band
  Warp, Amber Whirlpool, Doppler-Off Black Hole, Blue-Hot Disc. SW Slip Over
  (`presets/arena/Video Effects/SW Slip Over/`): Clip to Lightspeed, Clip Rides Ahead, Clip
  Snap Warp, Clip Whirlpool, Lensed Clip, Clip Behind a Disc. One ledger, `SR01`
  (`arena_presets_embed(slipstream_core … SR01)`): the core is one OBJECT library, so both
  bundles carry all twelve and whichever loads first writes both folders.
- **`presets/arena.json` is hand-written.** Edit it, then
  `python3 ~/Projects/infrastructure/stoatworks-backend/resolume-presets/arena_presets.py build <worktree>`
  for `presets/arena/**.xml`, compiled in by `cmake/ArenaPresets.cmake`. Commit both: the
  build only embeds the XML. Choices are by option NAME, looked up in
  `presets/arena-schema.json`. A control a preset doesn't name goes to its default.
- `keep`: Drive, Engage, Journey, the four timings, Heading X and Y; the Over also Mix and
  Opacity (Arena's). Jump is an event, never stored. The About block is never carried.
- `presets/arena-schema.json` is `arena_presets.py harvest <worktree>` against a running
  Arena; redo it when a control changes. `check` and `shots` need Arena restarted on the
  new build (it reads the preset folder once, at startup).
- `source/ArenaPresets.{h,cpp}` and `cmake/ArenaPresets.cmake` are vendored by the kit's
  `sync.sh`; edit the master. The constructor calls `installBundled`, which writes only
  inside Arena/Avenue, once per process, and never deletes: keep preset names stable once
  shipped. `STOATWORKS_ARENA_PRESETS=off` stops it.
- In Arena 7.29 on macOS all twelve were listed, recalled exactly (`check`) and drawn as
  stills (`shots`), never watched moving. The stills are 10 s after each preset opened, on
  Loop: the Wormhole and Black Hole presets show the fading white-out there, by design (see
  AGENTS.md).

## Browser demo
- `demo/` is the page at https://slipstream-demo.stoatworks-labs.com (Cloudflare Worker
  `slipstream-demo`, a ROUTE on a proxied AAAA 100:: record -- the zone's custom domains
  are full; deleting the record takes the page dark with a green deploy). `deploy.yml`
  redeploys it on a push to main; by hand: `cf-run npx wrangler deploy`.
- `demo/shaders.js` is GENERATED: after changing `source/Shaders.cpp` run
  `python3 demo/tools/check_shaders.py --write`; verify.sh fails on drift, on a new piece
  the check does not list, and on a change to how pieces are joined.
- `demo/plugin.js`'s PORT block (Controls, Flight, Blackbody, Geodesic) and FRAME block
  (ProcessOpenGL's CPU half: it RETURNS each pass's uniforms) are held to the C++ by
  `demo/tools/crosscheck/crosscheck.sh` (verify.sh runs it; needs node, the submodule and
  a GL context, ~25 s): change the C++ and the port with it. A new uniform is a new
  `uf(...)` line in the FRAME block, or the check fails on the plugin's value.
- The check replays the plugin's own libm results into the port (`libm_record.c`,
  interposed with DYLD_INSERT_LIBRARIES) and builds the C++ `-ffp-contract=off`; without
  both, V8's Math and arm64's fused multiply-adds move the doubles' last bits. Its native
  build of the plugin class links `demo/tools/crosscheck/arena_presets_stub.cpp` in place
  of the installer.
- The FRAME block sends `StraightAlpha` 1 for the source, as the plugin does, and the
  crosscheck holds it to that; the page's GL half then sets it to 0, because the page's
  canvas is premultiplied. The repeat guard is ported; the clock's unit vote (and so the
  switch) is not.
- `demo/vendor/` is the shared kit: never edit it, re-vendor with
  `stoatworks-backend/resolume-demo/sync.sh` (slipstream is not on its list yet; from a
  worktree, use the STOATWORKS_ROOTS symlink trick).

## Not done yet
- **In Resolume on macOS, only driven through REST**: v0.1.1 loaded in Arena 7.29, all
  twelve presets listed and recalled exactly and drawn as stills on a contact sheet; nobody
  has watched a trip in Arena by eye. Also `oxbow`. On Windows v0.1.0 met the fleet's Arena
  gate (`plugin-bench`, win-lab, Mesa llvmpipe); v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded both plugins with every control as declared and listed and recalled all 12 presets exactly; the gate passed 15 checks and failed none (2 skipped). No GPU
  but this Mac's and llvmpipe has run it.
- No OpenFX port, no Preset control (the twelve presets are Arena-only), no beat sync.

## Diagnostics

`source/Diag.{h,cpp}`: log file only, no crash handler (this runs inside Resolume). The
folder is made (mkdir(2), no shell) by InitGL's `diag::init`, or inside Resolume by the
preset installer's first log line from the constructor.

    ~/Library/Logs/slipstream/slipstream.YYYY-MM-DD.log
    %LOCALAPPDATA%\slipstream\logs\slipstream.YYYY-MM-DD.log

`SLIPSTREAM_LOG_DIR` overrides the folder.
