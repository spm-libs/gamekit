# gamekit

Game building blocks for [Slim](https://github.com/cdmtn/slim-lang), for any engine that runs Slim scripts: state that survives a hot-reload, save files, a command table, inventory and crafting, timed effects, timers and frame-by-frame scenario tests.

[Documentation](docs/index.md) ⋅ [Getting started](docs/01-start.md) ⋅ [Modules](docs/04-modules/index.md)

## Setup

In a Slim project, with the standard library it uses, the compiler and esbuild:

```bash
spm i gamekit
spm i std
npm i -D @slim-lang/core esbuild
```

The modules are then imported as `@gamekit/<module>`. Working on a clone or linking one into several games: see [Installation](docs/02-installation.md). A game describes its engine in a host file and builds with Slim's esbuild plugin: see [Getting started](docs/01-start.md).

## Quick example

```js
use { host } from "./host"
use { createRandom } from "@std/random"
use { clamp } from "@std/math"
use { createEffectClock } from "@gamekit/effects"

const random = createRandom()
const clock = createEffectClock()
let poison = 0

host.onFrame((dt) => {
    if (poison == 0 && random.chance(dt / 60)) poison = random.float(3, 8)
    poison = clamp(poison - dt, 0, 8)
    const active = poison > 0 ? [{ key: "poison", mode: "left", secs: poison }] : []
    if (clock.tick(dt, active) && active.length) engine.log(`poison: ${clock.seconds(active[0])} s left`)
})
```

About once a minute the player is poisoned for 3 to 8 seconds. The clock reports only when the whole seconds shown change, so the log gets one line a second, not one a frame.

## Tests

The tests need std in `.packages/std`, the packages folder named in the kit's `slimconfig.json`:

```bash
spm i std
```

Then:

```bash
slmc test
```

The tests (`tests/gamekit.test.slim`) run in Node, without an engine.
