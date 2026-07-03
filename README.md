# Schlieren Bench

An interactive, cursor-driven schlieren flow visualisation that runs entirely in the browser. A real-time GPU fluid solver simulates the flow, and a schlieren-style display pass renders the density gradients the way an optical bench would: resolved along a rotatable knife edge and mapped through a colour filter of your choice.

**Live demo:** enable GitHub Pages on this repository and it will serve `index.html` directly. No build step, no dependencies.

## What it does

Your cursor is not a paintbrush here. It is a solid probe inside the flow. The solver enforces a no-slip solid-body boundary at the cursor every frame, so the surrounding fluid is forced to route around it, exactly as it would around a model in a wind tunnel test section. Park the probe in the freestream and watch the streaklines split, curl and rejoin behind it. Drag it through still air and it sheds a wake.

## Features

- **Real fluid dynamics.** Stable-fluids solver on the GPU: semi-Lagrangian advection, 20-iteration Jacobi pressure projection, vorticity confinement. Half-float textures throughout for smooth, band-free fields.
- **True schlieren rendering.** The display pass takes the spatial gradient of the density field and resolves it along a knife edge whose angle you control, so one side of every gradient reads bright and the other dark, just like the real instrument.
- **Four filter glasses.** Blue (sky blues with white cores and tiny purple flecks on the dark side of the knife edge), Pink (strict pink monochrome), Red (thermal ramp from deep red through orange to yellow), Grey (classical black-and-white schlieren).
- **Four probe shapes.** Cylinder, streamlined aerofoil, wedge with its apex into the flow, and a flat plate normal to the freestream. Each is a signed-distance field, so the boundary stays crisp at any size.
- **Four scenarios.** Wind tunnel (default), still chamber, candle plumes, convection cell.
- **Three test media.** Air at sea level, dense gas, rarefied gas. Each preset retunes damping, trace fade and turbulence, and every value stays individually adjustable afterwards.

## Controls

| Input | Action |
|---|---|
| Move cursor | Position the probe; the flow deflects around it |
| Hold cursor still | The probe becomes a static obstacle in the flow |
| Click | Radial pressure burst |
| `Space` | Pause / resume |
| `C` | Clear the field |
| Touch | Same as cursor on mobile |

## Parameters

| Slider | What it controls |
|---|---|
| Cursor force | How strongly the probe couples to the fluid when it moves |
| Disturbance size | Physical size of the probe |
| Turbulence | Vorticity confinement strength; higher values feed small eddies |
| Damping | Velocity dissipation of the medium |
| Trace fade | How quickly density traces decay |
| Knife-edge gain | Schlieren sensitivity (contrast of the gradients) |
| Knife-edge angle | Orientation of the knife edge, 0° to 180° |

## How the physics works

The simulation solves the incompressible Navier-Stokes equations on a coarse velocity grid (about 200 cells on the short axis) with a high-resolution density (dye) field advected on top:

1. **Vorticity confinement** measures the curl of the velocity field and feeds a small restoring force back in, which preserves the fine swirls that numerical diffusion would otherwise smear away.
2. **Pressure projection** solves a Poisson equation with 20 Jacobi iterations and subtracts the pressure gradient, keeping the field divergence-free (incompressible).
3. **Semi-Lagrangian advection** traces each cell backwards along the velocity field, which is unconditionally stable and gives the flow its smooth, non-glitchy character.
4. **The solid-body boundary** overwrites the velocity inside the probe's signed-distance field with the probe's own velocity, both before and after projection. The projection step then does the physically honest thing and routes the flow around the body.

The schlieren pass is a faithful analogue of the optical technique. Real schlieren imaging visualises refractive-index gradients, which in a gas are proportional to density gradients. Here the shader computes the gradient of the dye field with central differences, takes its component along the knife-edge direction for signed light/dark shading, and maps the magnitude through the selected colour ramp. A touch of film-grain dither kills banding in the darks.

## Running locally

It is a single self-contained HTML file. Either open `index.html` directly in a browser, or serve it:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Browser support

Any browser with WebGL. WebGL2 is used when available; the app falls back to WebGL1 with half-float extensions, and to manual bilinear filtering where linear filtering of float textures is unsupported. Respects `prefers-reduced-motion` by starting paused.

## Project structure

```
index.html    the entire application: markup, styles, shaders, solver, UI
PHYSICS.md    a longer walk through the solver and the schlieren mapping
LICENSE       MIT
```

## Credits

Built by Khyati. The solver architecture follows the classic GPU stable-fluids approach introduced by Jos Stam and popularised in WebGL by Pavel Dobryakov's fluid simulation work; the schlieren display pass, probe-shape boundary handling and scenario system are original to this project.

## License

MIT. See [LICENSE](LICENSE).
