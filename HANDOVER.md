# ironblood.play: handover

Last updated 2026-12-08 (Iron RTS v0.40 web build).

## What this repository is
Public GitHub Pages site with **built web files only** (no source). Source lives in the private
repositories `hhs-comits/RTS-Ironblood` (IRONBLOOD 1) and `hhs-comits/Iron-RTS` (Iron RTS).
- `/` (root): IRONBLOOD 1 browser build (`index.*`, `ironblood-data.pck`, launcher `.bat`, `serve.ps1`).
  Windows zips of IRONBLOOD 1 are this repository's GitHub Releases.
- `/iron-rts/`: Iron RTS, threads build (needs the service-worker shim for COOP/COEP on Pages);
  `/iron-rts/nothreads/`: the no-threads build. `iron-rts/README.md` lists what is new per version.

## Rules
- Changes only through a pull request; never commit zips; never put source or secrets here.
- Iron RTS builds go only into `/iron-rts/`, never over IRONBLOOD 1's files.
- Optional `turn.json` (beside a web build) configures TURN servers for strict networks; none yet.

## How an Iron RTS version is published
1. In Iron-RTS: `tools/build_rust.sh release web`, then `tools/export_web.sh` (makes `build/web/threads`
   and `build/web/nothreads`).
2. Here: branch from `origin/main`, replace the files in `iron-rts/` with `build/web/threads/` and
   `iron-rts/nothreads/` with `build/web/nothreads/` (keep `iron-rts/README.md`, update its header and
   "New in" section), open a PR, merge it.
3. Wait until the live `iron-rts/index.pck` has the new size, then in Iron-RTS run
   `BASE_URL=https://hhs-comits.github.io/ironblood.play/iron-rts VARIANTS=.,nothreads node tests/web/web_test.js`.

## State
- Iron RTS: v0.40 (balance, risk and return, bolder Hard computer, sandbox tuning), from Iron-RTS PR 43. `iron-rts/media/` holds the README's Play button and a 10 s siege clip (Godot --write-movie of `--match --siege-demo 900`, ffmpeg to GIF and MP4).
- IRONBLOOD 1: see `HANDOVER.md` in `hhs-comits/RTS-Ironblood`.
