# melonJS TypeScript Boilerplate
![melonJS Logo](https://github.com/melonjs/melonJS/raw/master/media/Banner/Banner%20-%20Billboard%20-%20Original%20Logo%20-%20horizontal.png)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> **This repository is archived.** Its template now ships with [`create-melonjs`](https://github.com/melonjs/melonJS/tree/master/packages/create-melonjs), in the melonJS repository, where it is tested against every change to melonJS.

## A new game

```bash
npm create melonjs@latest my-game
```

or `pnpm create melonjs my-game`, `yarn create melonjs my-game`, `bun create melonjs my-game`.

The command asks for the game's name, 2D or 3D, whether to install the dependencies and whether to create a git repository. A new game gets:

- the latest melonJS, set up with `new Application()` and `await app.init()`
- a 2D starter, or a 3D one with a `Camera3d`, lights and a glTF model
- the melonJS [inspector](https://github.com/melonjs/melonJS/tree/master/packages/inspector-plugin) in development, in place of the debug panel: press **I** to look inside the running game
- plugins added with one command, such as `npm create melonjs@latest add spine`
- the same Vite setup, Electron build and folders as this boilerplate

See the [create-melonjs README](https://github.com/melonjs/melonJS/tree/master/packages/create-melonjs#readme) for the rest, including an MCP server for a coding assistant.

## A game made from this boilerplate

It keeps working. Three fixes made in the new template are worth carrying over:

- **The build only worked at the root of a site.** `src/manifest.ts` gave the assets absolute paths (`/data/img/...`), which break once the game is served from a folder (itch.io, GitHub Pages) or from Electron's files. Make them relative: `data/img/...`.
- **The desktop build stopped at launch.** `src/electron/main.ts` is built as an ES module, where `__dirname` does not exist. Use `import.meta.dirname` in its place, build the main process and the preload script with `vite-plugin-electron/simple` (as in the new template's [`vite.electron.config.ts`](https://github.com/melonjs/melonJS/blob/master/packages/create-melonjs/template/vite.electron.config.ts)), and load `preload.mjs`.
- **`pool.register()` is deprecated**, and printed a warning in every game. The boilerplate's `pool.register("mainPlayer", PlayerEntity)` can simply go: no map names that class. A class that a Tiled map does name is registered with `registerObjectClass("mainPlayer", PlayerEntity)`.

Comparing your game with a new one made by `npm create melonjs` shows the rest.

## Need Help?

- [Discord](https://discord.gg/aur7JMk): chat with the community
- [API Docs](https://melonjs.github.io/melonJS/): full API reference
- [Examples](https://melonjs.github.io/melonJS/examples/)
- [Wiki](https://github.com/melonjs/melonJS/wiki): tutorials and guides

## Credits

- Thank you [@edmundg](https://github.com/edmundg) for the original TypeScript x Vite boilerplate
