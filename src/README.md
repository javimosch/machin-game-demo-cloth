# machin-game-demo-cloth

A **3D verlet "cloth" banner** written in [machin](https://github.com/javimosch/machin) (MFL) and rendered with raylib. A 14×14 particle grid with **structural + shear + bend** distance constraints; the two top corners are pinned like a banner; **arrow keys drive a global wind force** that the solver composes into the integrator every substep; **Shift** is a stronger gust. Constraints are colored by tension (stretched → red, compressed → green, relaxed → grey) so you can watch the cloth rippling and the shear/bend springs do their work.

Part of [**awesome-machin**](https://github.com/javimosch/awesome-machin). Pure composition on top of [`machin-game-demo-physics`](https://github.com/javimosch/machin-game-demo-physics) — same `math3d` module, same raylib FFI block, same Verlet particles, same distance-constraint solver, same FlyCam.

```
    ┌o─────────────────o┐            machin — cloth + wind
    │ .·´¯`·. │ .·´¯`·. │            Structural + shear + bend
    │ / ● ● ● \│/ ● ● ● \            Wind-controlled 14×14 grid
    |/  ● ● ● ●●● ● ● ● \|           Velocity heat-map on particles
    │ \ ● ● ● /│\ ● ● ● /            Constraints colored by tension
    │  `·.__.·' │ `·.__.·'           Pure MFL over raylib C FFI
    └────────────────────┘           196 particles · ~700 constraints
```

## Why it exists

Where [`machin-game-demo-physics`](https://github.com/javimosch/machin-game-demo-physics) shipped a single Verlet particle sandbox with **structural** constraints, this demo proves the **cloth recipe**: structural + shear (cross-diagonal at (+1,+1) and (+1,-1)) + bend (skip-2 axial). The shear layer resists in-plane shear; the bend layer resists out-of-plane folding. Together, with the same relaxation solver the base ships (now driven with 5 iterations for stability), a 14×14 grid drapes like cloth rather than folding flat like a fishing net.

The companion wind — a global `Vec3` lerped toward the user's arrow-key input each frame and composed as an additional `* dt²` acceleration inside `phys_integrate` — is the cheapest "external force" you can add to Verlet. Shift makes gusts large enough to visibly ripple the banner.

It's one of four sibling demos expanding on the base: **cloth** (this repo) · [ropes](https://github.com/javimosch/machin-game-demo-ropes) · [sand](https://github.com/javimosch/machin-game-demo-sand) · [soft body](https://github.com/javimosch/machin-game-demo-softbody).

## Build

```bash
./build.sh                          # → ./machin-game-demo-cloth
./machin-game-demo-cloth
```

Needs the `machin` compiler (**v0.48.0+**), a C compiler, **raylib**, and a display. `build.sh` vendors `raylib-5.0_linux_amd64` (prebuilt static release) into `vendor/` if no system raylib is installed.

## Controls

| key | action |
|---|---|
| **Arrow keys** | wind direction (left/right = X, up/down = Z) |
| **Left Shift + arrows** | strong gust (×~3) |
| WASD / mouse | fly camera |
| Q / E | fly down / up |
| R | reset camera |
| Esc | quit |

## How it works

### The deltas vs. the base

| delta | where | what |
|---|---|---|
| `var wind Vec3` | package global | the external acceleration field |
| lerp toward arrow input | main loop | exponential ramp so gusts feel physical |
| extra `v3_scale(wind, dt * dt)` | `phys_integrate` | wind applied as an acceleration, same shape as gravity |
| shear + bend constraint pass | `build_grid` | the cloth stiffening (no folding, no shear collapse) |
| `phys_new(0, -9.8, 0, 0.985, 6, 5)` | main | lighter damping + more constraint iterations than the base's `(0, -15, 0, 0.995, 6, 3)` |
| `IsKeyDown(263/262/265/264)` | main | dedicated wind binding (avoids the WASD/FlyCam conflict) |
| ground + sphere-sphere | unchanged from base | cloth + falling balls interact via the collisions the base already ships |

### Why wind as an acceleration (and not as a velocity kick)

Velocity-kicks accumulate in `p.old` and bleed through Verlet's implicit velocity store in ways that get noisy at small `dt`. An `acceleration * dt²` once per substep composes cleanly with gravity: `new_pos = pos + vel*damping + (g + wind)*dt²`. Same one-liner, no bookkeeping.

### Why shear + bend

Pure 4-neighbor structural constraints let the grid fold flat (a "net") because folding doesn't strain any single 4-neighbor edge. Diagonal shear constraints connect `(x, z) → (x+1, z+1)` and `(x, z) → (x+1, z-1)`; those fail the moment the grid folds. Skip-2 bends (`(x, z) → (x+2, z)`, `(x, z) → (x, z+2)`) are twice the rest length of structural, but a fold changes their length — they snap back. With 5 relaxation iterations and a damping of 0.985 the grid settles into a stable-looking cloth in ~2 seconds.

### Constraints visualization

Each constraint is drawn with `DrawLine3D` between its two particle positions. The color is

| tension | color |
|---|---|
| `d > 1.5*rest` | red (over-stretched — about to break in a real cloth) |
| `d < 0.2` | green (compressed — fold coming) |
| otherwise | grey-blue (relaxed) |

This is a great visual debugging tool: the wind is the perturbation, the relaxation is the system, and the color map is the per-edge response. Watch a gust roll across and you see red propagate downstream from where the wind hit.

## License

MIT
