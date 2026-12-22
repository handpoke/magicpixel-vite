# @magicpixelart/vite

Vite plugin that auto-syncs your [MagicPixel](https://magicpixel.art) pixel-art
assets into your project — **no second terminal required**.

Edit a sprite in MagicPixel, hit save, and within ~2 seconds the new PNG is on
disk and your browser hot-reloads.

MagicPixel is a pixel art studio for game developers: generate new pixel art,
reskin and remix the assets you already have, animate sprites, add particle effects, and
finish everything in a full browser editor, in the browser or from
Claude/ChatGPT/Grok Build over [MCP](https://magicpixel.art/guides/connect). This plugin wraps
[`@magicpixelart/cli`](https://www.npmjs.com/package/@magicpixelart/cli) so the
finished art lands in your Vite project automatically.

## Install

```bash
npm i -D @magicpixelart/vite
```

`@magicpixelart/cli` ships as a dependency, so a single install gets you both.

## Configure

```ts
// vite.config.ts
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import { magicpixel } from '@magicpixelart/vite';

export default defineConfig({
  plugins: [react(), magicpixel()],
});
```

## One-time setup

Run this once in your project root to authenticate and pick a MagicPixel project:

```bash
npx @magicpixelart/cli start
```

This creates `magicpixel.json` (committed) and `.magicpixel/credentials`
(gitignored, 0600 perms). The plugin is a no-op until both exist — it just
prints a friendly hint and gets out of the way.

## How it works

- **Dev (`vite dev`)**: spawns `magicpixel sync --watch` as a child of your
  Vite process. The watcher polls the MagicPixel manifest every ~2s, downloads
  any changes, and writes them to `src/assets/magicpixel/` (or wherever
  `magicpixel.json` points). Vite's own file watcher picks up the changes and
  triggers HMR. Sync is two-way: a PNG you change in that folder is uploaded
  back to MagicPixel (set `"push": false` in `magicpixel.json` for pull-only).
- **Build (`vite build`)**: runs a single blocking sync before the build starts
  so production output always includes the latest assets.
- **Cleanup**: child process is killed on dev-server close, build end, or
  process exit. No orphaned watchers.
- **CLI updates**: on dev-server start the plugin checks npm once a day and
  installs a newer compatible `@magicpixelart/cli` with your package manager
  (never in CI, never across a major version).

Each sprite syncs as one flattened PNG. An animated sprite syncs as the frame
it is showing in the editor; for the whole animation, use Export in the editor
(sprite sheet, GIF, APNG, WebP or a zip of frames).

## What triggers a reload?

Editing a sprite re-writes its PNG on disk. Vite's file watcher hot-swaps the
import — **your React state, camera, and game loop keep running**. Renaming or
adding sprites changes the generated `index.ts` barrel; that triggers a normal
HMR module update, still no full page reload. You'll only see a hard reload if
you change the barrel's *shape* in a way Vite can't accept (rare).

If the watcher has been idle for a few minutes it relaxes the poll from 2s to
5–10s. The first change after you come back snaps it instantly back to 2s.

## Options

```ts
magicpixel({
  intervalSec: 2,      // poll interval, seconds (min 2)
  skipOnBuild: false,  // skip the one-shot sync during `vite build`
  verbose: false,      // print every CLI tick (debug only — noisy)
  autoUpdate: 'minor', // 'minor' | 'patch' | false: auto-install newer CLI versions
});
```

## Troubleshooting

| Symptom                                                | Fix                                                    |
| ------------------------------------------------------ | ------------------------------------------------------ |
| `no magicpixel.json found in project root`             | `npx @magicpixelart/cli start`                                 |
| `@magicpixelart/cli is not installed in this project`  | `npm i -D @magicpixelart/cli` (or reinstall plugin)    |
| `Your key looks invalid or rotated` / `sync stopped`   | `npx @magicpixelart/cli login` with a fresh key from Settings → API Keys |
| Anything else                                          | `npx @magicpixelart/cli doctor` prints a one-screen diagnosis |
| Assets aren't updating despite "Pulled N changes" logs | Check that imports resolve through the typed barrel    |

For CI / build-only flows where you don't want a watcher (e.g. `vite build` on
your build server), the plugin already detects build mode and runs a single
sync without spawning a watcher. Use `skipOnBuild: true` to skip even that.

## More about MagicPixel

- [AI pixel art generator](https://magicpixel.art) — generate new pixel art, and reskin or remix the assets you already have.
- [Sprite generator](https://magicpixel.art/sprite-generator) — game-ready sprites, then animate them: idle, walk, attack, or a move you describe.
- [Pixel art editor](https://magicpixel.art/pixel-art-editor) — palette remapping, components, pixel-accurate cleanup, and animation frames.
- [Pixel art particle effects](https://magicpixel.art/particles) — 200 ready-made effects, free with an account.
- [Editing AI pixel art](https://magicpixel.art/guides/editing-ai-art) — cleaning up and iterating on generated sprites.
- [Sync with your game](https://magicpixel.art/guides/sync) — the CLI this plugin runs, for Vite, Unity, Godot and GameMaker.
- [Connect an AI agent over MCP](https://magicpixel.art/guides/connect) — Claude, ChatGPT, and Grok Build.

## License

MIT
