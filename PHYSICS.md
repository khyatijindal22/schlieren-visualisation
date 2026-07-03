# The physics inside Schlieren Bench

This is a longer walk through what the simulation actually computes, written for anyone who wants to connect the sliders on screen to the equations underneath.

## 1. The flow solver

The fluid is modelled with the incompressible Navier-Stokes equations:

```
∂u/∂t + (u·∇)u = −∇p + ν∇²u + f
∇·u = 0
```

where `u` is velocity, `p` is pressure, `ν` is viscosity and `f` collects external forces. The solver follows Jos Stam's "stable fluids" scheme, which splits each timestep into independent stages and is unconditionally stable, so the flow never blows up or stutters no matter how hard you throw the cursor around.

### Advection

Instead of pushing quantities forward (which is unstable), semi-Lagrangian advection asks each grid cell: "where was the fluid that is arriving here right now?" It traces backwards along the velocity field by one timestep and samples there:

```
q_new(x) = q_old(x − u(x)·Δt)
```

The sample lands between grid points, so it is bilinearly interpolated. That interpolation is also where the scheme's one weakness comes from: it acts like a small artificial viscosity and slowly smears out fine detail.

### Vorticity confinement

To fight that smearing, the solver measures the curl of the velocity field,

```
ω = ∇ × u
```

finds where the swirls are, and feeds a small force back in that points along the gradient of `|ω|`, sharpening eddies that advection would otherwise dissolve. The **Turbulence** slider is the strength of this force. At 0 the flow is glassy and laminar-looking; at high values small eddies persist and multiply.

### Pressure projection

After advection and forces, the velocity field generally violates `∇·u = 0`. The projection stage fixes that. By the Helmholtz decomposition, any field can be split into a divergence-free part plus the gradient of a scalar. Solving the Poisson equation

```
∇²p = ∇·u
```

and subtracting `∇p` from `u` removes exactly the compressive part. The Poisson solve uses 20 Jacobi iterations per frame on the velocity grid, which is where the "flow goes around things" behaviour comes from: pressure builds up ahead of an obstacle and pushes the flow sideways.

### Dissipation

Two exponential decay terms stand in for physical losses. The **Damping** slider decays velocity (a proxy for viscosity plus wall losses), and **Trace fade** decays the density field (a proxy for thermal diffusion of the visualised quantity). The three test-medium presets are just curated triples of damping, fade and turbulence.

## 2. The cursor as a bluff body

The cursor is not a force injector. Each frame, every velocity cell inside the probe's shape is overwritten with the probe's own velocity:

```
u(x) = u_body        for all x inside the shape
```

This is a moving solid-body (no-slip, in the normal direction) boundary condition. It is enforced twice per step, once before the divergence computation and once after the pressure gradient subtraction, so the projection sees the body and the corrected field respects it.

The consequences fall out for free:

- A **stationary** probe in a freestream forces `u = 0` inside itself. The projection responds with a pressure high at the nose and routes the flow around the flanks, and a recirculating wake forms behind.
- A **moving** probe drags fluid with it, since cells inside are set to the body velocity and the projection propagates that motion into the neighbourhood.

The probe's velocity is estimated from cursor motion, exponentially smoothed so that jittery input never produces glitchy impulses, and decayed towards zero when the cursor holds still.

### Probe shapes

Each shape is a signed-distance function (SDF): a formula that returns negative inside the body, positive outside, and zero on the surface. The boundary blend uses a `smoothstep` over a narrow band of the SDF, which keeps edges crisp and antialiased at any size.

| Shape | SDF idea | What to look for |
|---|---|---|
| Cylinder | `length(d) − R` | Widest wake, earliest separation |
| Aerofoil | 3:1 ellipse along the flow | Streaklines hug the surface and rejoin cleanly |
| Wedge | Intersection of three half-planes, apex upstream | Flow splits along the flanks |
| Flat plate | Thin box normal to the flow | Maximum blockage, large recirculation zone |

Comparing the cylinder and the aerofoil at the same size is a compact demonstration of why streamlining reduces drag: the aerofoil's wake is dramatically narrower, and wake width is a good visual proxy for pressure drag.

## 3. The schlieren display

A real schlieren system images refractive-index gradients. Light passing through a region where the index varies is bent slightly; a knife edge placed at the focal point blocks rays deflected to one side and passes rays deflected to the other. The result is the signature look: gradients in one direction bright, the opposite direction dark, uniform regions mid-grey.

In a gas, refractive index tracks density (the Gladstone-Dale relation), so schlieren effectively images `∇ρ`.

The shader reproduces this chain:

1. Compute the density gradient with central differences on the dye field:
   `g = (ρ_R − ρ_L, ρ_T − ρ_B)`
2. Resolve it along the knife edge at angle `θ`:
   `s = g · (cos θ, sin θ)`
   The sign of `s` decides which side of each gradient reads bright. Rotating **Knife-edge angle** rotates that lighting, exactly as rotating the physical knife edge would.
3. Soft-limit the gradient magnitude with `m / (1 + m)` so strong gradients saturate gracefully instead of clipping.
4. Map the shaded magnitude through the selected filter ramp. The grey theme is the classical instrument; the coloured themes correspond to colour-filter schlieren, where a graded filter replaces the knife edge.

**Knife-edge gain** multiplies the gradient before all of this, which is the direct analogue of instrument sensitivity: how far the knife edge cuts into the undeflected beam.

A final touch of per-pixel dither (about 1% amplitude) breaks up banding in the dark background, which matters because schlieren imagery lives almost entirely in the low end of the tonal range.

## 4. Grid resolutions

Velocity is solved on a coarse grid (about 200 cells on the short axis) because pressure projection is the expensive part and momentum varies smoothly. Density is carried on a much finer grid (about 1024 cells) because that is the field you actually see, and the schlieren pass differentiates it, which amplifies any blockiness. Advecting a fine scalar field through a coarse velocity field is a standard trick and is why the traces stay silky.
