# Project checkpoint

Written 2026-12-05 (user's time zone UTC+07:00) so another Claude account or session can continue without repeating work.

## 0. Continuation rules (read first)
- Read this whole file before doing any further work.
- Do not assume a previously approved task has been completed.
- Do not repeat completed tests unnecessarily.
- Do not modify the original imported source files without explicit permission.
- Do not modify `main`.
- The render test was to wait until this checkpoint was created and verified. After that it is the next action (section 12), started on the user's instruction.

## 1. Project identity and objective
- Project: `cartoon-3d-animation` ("2D Characters in 3D World Animation Project").
- Objective: use GitHub plus Claude to create and edit project files and animation scripts, install dependencies where supported, commit and push, and render "2D characters in a 3D world" animation videos (MP4).
- User's import requirement: bring in the original repository without redesigning or rewriting anything.

## 2. Original source
- URL: https://github.com/mromidev/claude-animated-shorts (public, branch `main`)
- Commit: `e3b817b6afc6cd413466d43f11ba31209e034bbf` ("Add 20 reference contact sheets (1,200 frames)")
- Git tree: `5b575f6c2dd9d40316f733d4078fb29f56a55125`
- It is a Claude skill plus source templates for 55-70 s vertical animated shorts (three.js inside Remotion). Documented pipeline: `README.md` and `SKILL.md`.

## 3. Import process and verification (done; do not repeat)
- Shallow clone of the source; no submodules or Git LFS pointers; a pattern scan for secrets flagged nothing.
- New branch from `main`; files extracted with `git archive HEAD | tar -x`; `.git` and history not copied.
- 98 files: 97 added, 1 replaced (`README.md`; the original two-line one remains on `main`).
- Verified: tree of the import commit equals the source tree above; `diff -r` of a fresh clone of the pushed branch against the source showed no differences.
- The source has no hidden files other than `.git`.
- 38 reference frames, not 40: `short15_0180.jpg` and `short17_0180.jpg` are absent in the source too.
- This checkpoint is added on top, so the branch tip is no longer tree-identical to the source. The import commit `5d11014` still is.

## 4. GitHub state
Repository: `jurnalgov-netizen/cartoon-3d-animation` (private, default branch `main`)

| Branch | Commit | Notes |
|---|---|---|
| `main` | `2343534eae95fbf61e65112c5364b97391901f06` | "Initial commit"; only `README.md`; unchanged |
| `import/claude-animated-shorts` | import commit `5d1101493b55475a354c566b67041b430947f02f`, then the checkpoint commit | Working branch |
| `test-access` | `cd1c39bf40c8806b00e5bfbae0786295c0b6d51c` | Push test, file `PUSH_ACCESS_TEST.txt`; keep until the user says otherwise |

- No pull requests were opened by Claude and nothing was merged.
- Access: GitHub reported admin/push permission; a real push succeeded. A new session may first attach the repo read-only and need push access requested.
- Known false alarm: a stop hook reported "unpushed commit(s) and no remote branch" after successful pushes. The likely cause is a clone that tracks only `main`. Check with `git ls-remote --heads origin` before acting.

## 5. Directory structure at the import commit
```
LICENSE
README.md
SKILL.md
references/
  STYLE_BIBLE.md
  frames/    38 jpg  (short01..short20, _0060 / _0180)
  reports/   CONTEXT.md characters.md depth.md grade.md lighting.md motion.md outlines.md textures.md
  sheets/    20 jpg  (short01_sheet..short20_sheet)
templates/
  SCRIPT_example.md
  sandbox_index_example.tsx
  audio/     cues.md dsp.py instruments.py mix.py music.py sfx.py sfx_gen.py timeline.py
  bridge/    Bridge.tsx build.ts cardshade.ts cast.ts grade.ts ink.ts lensblur.ts lights.ts paint.ts shade.ts story.ts toon.ts world.ts
  scripts/   bridge-stills.mjs bridge_merge.py bridge_shots.py sbs_sheet.py short_qa.py
```

## 6. Environment (observed 2026-12-05; re-check quickly in a new session)
| Item | Value |
|---|---|
| OS | Ubuntu 24.04.5 LTS, cloud container |
| Hardware | 2 CPU cores, 7.8 GiB RAM, no NVIDIA GPU detected |
| Node.js / npm | v22.23.5 / 10.9.9 |
| Python | 3.13.18; numpy 2.5.3, scipy 1.18.1, pillow 13.0.0.post1 |
| Playwright | 1.63.0 (global npm and Python) |
| Chromium | 158.0.8127.88; `/opt/pw-browsers/chromium` (not on PATH) |
| Headless shell | `/opt/pw-browsers/chromium_headless_shell-1243/chrome-headless-shell-linux64/chrome-headless-shell` |
| WebGL2 | Works, software rendering (ANGLE, Mesa llvmpipe); clear/readPixels test passed |
| FFmpeg / ffprobe | 6.1.1-3ubuntu5; libx264 and AAC; 1 s 1080x1920 30 fps encode test passed |
| Blender, text-to-speech | Blender not found; no TTS engine found in the checks made |

## 7. Network and npm registry
- First tests: registry unreachable (`ENOTFOUND registry.npmjs.org`).
- The user then enabled the setting "Use the internet while making files". Re-test succeeded in the same chat:
  - `npm ping`: PONG
  - `npm view three version`: 0.187.0
  - `npm view remotion version`: 4.0.548
  - `npm view @remotion/three version`: 4.0.548
- Package download/installation itself is still untested.
- A new account or session needs the same setting enabled.

## 8. Original repository execution test: PARTIALLY RUNNABLE
Run on commit `5d11014` in a throwaway copy. No video was generated.

| Test | Result |
|---|---|
| Syntax, 11 Python files | Passed |
| Syntax, 15 TS/TSX/MJS files (`transpileModule`, not a type check) | Passed |
| `music.render(music.build())` called directly | Worked: 67.5 s, 48 kHz, stereo, 24-bit WAV |
| `sfx.render(-20.0)` called directly (stand-in voice level) | Worked: same format |
| `python3 scripts/bridge_shots.py bridge/story.ts` (from `templates/`, after `mkdir -p out/bridge`) | Worked: 15 shots |
| `scripts/sbs_sheet.py` | Worked |
| `audio/mix.py` | Failed: FileNotFoundError, `templates/voice/words.json` |
| `scripts/bridge-stills.mjs` | Failed: ERR_MODULE_NOT_FOUND, `@remotion/bundler` |
| `scripts/bridge_merge.py` | Failed: FileNotFoundError, placeholder path `your Remotion project/src/videos/bridge` |
| `scripts/short_qa.py` | Not run (no video) |
| Video render | Not attempted |

Test outputs were in temporary folders and are not preserved.

## 9. Missing files, dependencies, assets, configuration
- No `package.json`, lockfile, `tsconfig.json`, `src/index.ts` or `src/Root.tsx`; no dependency versions specified in what was inspected.
- Packages the code imports: `remotion`, `@remotion/three`, `@remotion/bundler`, `@remotion/renderer`, `three`, `react`, `@react-three/fiber`, `@react-three/postprocessing`, `postprocessing`. A project also needs `@remotion/cli` (for `npx remotion`), `react-dom`, `typescript` and type packages.
- Kenney CC0 `.glb` models are absent. Expected at `public/bridge/kenney/<name>.glb`: tree_oak, tree_default, tree_detailed, tree_fat, tree_cone, tree-high-round, tree, plant_bushLarge, plant_bushDetailed, plant_bush, hedge, flower_redA, flower_yellowA, flower_purpleA, grass_large, grass, lily_large, lantern, cart, stall-red, stall-green, stall-bench, banner-red, banner-green, windmill, canoe. The loader catches load errors, so the code appears to skip missing models (not yet verified by rendering).
- No `voice/voice.wav` or `voice/words.json`.
- `bridge-stills.mjs` hardcodes `C:/Program Files/Google/Chrome/Application/chrome.exe`.
- `templates/sandbox_index_example.tsx` imports `../../videos/bridge_world/Bridge`.
- Composition used by the code: `BridgeShort`, component in `templates/bridge/Bridge.tsx`, `BRIDGE_FRAMES` = `TOTAL` (2025 frames, from `templates/bridge/story.ts`; `audio/timeline.py` mirrors it), 30 fps, 1080x1920.

## 10. Licensing and restrictions
- Source code and docs: MIT, (c) 2026 Mr omi. Keep `LICENSE` with copies.
- Remotion has its own license (https://www.remotion.dev/license); some organisations need a paid one.
- `README.md`: reference frames are included for style study only.
- `SKILL.md`: the reference videos are private study material, never to be uploaded, published or sent; never copy their scripts, characters or shots; never name the channel. The imported reference images are now in this private GitHub repo: keep it private, or ask the user about removing them.
- Image provenance has not been independently checked.
- `SKILL.md` also lists the source author's own working rules (for example English only, no captions, 1440x2560 final). These are not this user's instructions unless the user adopts them.

## 11. User's decisions and constraints
- Do not redesign, rewrite, optimize, refactor or add features to the imported project.
- Preserve source code, docs, configs, scripts and assets exactly.
- Do not modify `main`; do not merge into it.
- Do not upgrade or arbitrarily replace dependency versions.
- If configuration changes are needed just to run a test, explain first and wait for approval.
- Do not claim success from dependency installation alone.
- Do not delete the `test-access` branch or its file without instruction.
- If an operation such as push or import fails, stop and report the exact error; no silent substitutes.
- Work in steps: report, then wait for the next instruction. Commit/push only when asked.

## 12. Current progress and next action
Done: access check, push test, environment checks, npm access re-test, import and verification, execution test, this checkpoint.

State:
- No dependencies installed in the repository (none installed for this project anywhere).
- No Remotion project created, in the repository or outside it.
- The temporary render test is **approved by the user but NOT executed**.

**Next action:** run the approved temporary render test (section 13) when the user gives the instruction.

## 13. Approved temporary render test
Work entirely in a new temporary folder outside the repository. Commit nothing from it.

1. Copy `templates/bridge/` unchanged to `<tmp>/src/videos/bridge/`.
2. Add, in the temporary folder only: `package.json`, `tsconfig.json`, `src/index.ts`, `src/Root.tsx` (register `BridgeShort`: `BRIDGE_FRAMES`, 30 fps, 1080x1920).
3. Install Remotion packages pinned at `4.0.548`, plus compatible versions of `three`, React, `@react-three/fiber`, `@react-three/postprocessing` and `postprocessing`. Compatibility is not yet verified; record the exact versions installed.
4. Point Remotion at the installed Chromium (for example `--browser-executable`, with a suitable `--gl` option). Do not edit `bridge-stills.mjs`; use the Remotion CLI.
5. Render a few still frames, then a short silent clip.
6. Check the video with `ffprobe` and look at the stills.

Restrictions:
- No changes to imported source files, `main`, or any branch.
- If the original code fails and would need editing, stop, report the exact error and ask.
- No upgrading or swapping versions silently.
- Report honestly: the result will lack the Kenney props and voice, so it will not match the original short. Software rendering may be slow; speed is unmeasured.
- Classify what actually works and whether a playable video was produced.
