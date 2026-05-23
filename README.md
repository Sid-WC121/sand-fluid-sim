# Sand & Fluid Simulation

Welcome to a fun little project: a real-time particle simulation of sand, water, and walls! It runs entirely on the CPU inside a single file, letting you play with physics right in your browser.

![Sand pouring and piling](images/sand.png)

## Materials

**Sand** - Falls under gravity, slides diagonally when blocked, piles into natural cones, and sinks through water because it is denser. Each grain has a warm golden base color with dark specks and bright highlight flecks for a rough, granular texture.

**Water** - A velocity-driven fluid that carries momentum, spreads horizontally under pressure, and fills containers. Depth-aware rendering shifts color from bright cyan at the surface to dark navy at depth, with shimmer sparkles on the surface.

**Wall** - Immovable stone barriers that neither sand nor water can pass through. Cool gray base with dark crack lines and lighter patches simulating rough stone.

## Images

| Sand piling | Water flowing through dam | Sand sinking through water |
|---|---|---|
| ![Sand pouring](images/sand.png) | ![Water flow](images/water-flow.png) | ![Sand in water](images/sand-water.png) |

## Architecture

The simulation is built around six flat TypedArray buffers allocated once at startup and reused every frame - zero per-frame allocation, which eliminates Garbage Collection pauses entirely.

### Data Flow

```mermaid
flowchart TD
    subgraph Buffers["Memory Buffers (allocated once)"]
        direction LR
        G["grid<br/>Uint8Array<br/>Cell type per particle"]
        VX["velocityX<br/>Float32Array<br/>Horizontal momentum"]
        VY["velocityY<br/>Float32Array<br/>Vertical momentum"]
        C["color<br/>Uint32Array<br/>Packed RGBA per cell"]
        D["depth<br/>Uint16Array<br/>Water depth for shading"]
        M["moved<br/>Uint8Array<br/>Double-process guard"]
    end

    subgraph Pipeline["Frame Pipeline"]
        direction TB
        I["① Input"] --> S["② Simulate"] --> R["③ Depth + Render"] --> P["④ Display"]
    end

    subgraph Sand["Sand Physics"]
        direction TB
        S1["Fall straight down"] --> S2["Fall diagonally"] --> S3["Stay put"]
        S4["Swap with water<br/>(density separation)"]
    end

    subgraph Water["Water Physics"]
        direction TB
        W1["Gravity → velocity"] --> W2["Move to velocity target"] --> W3["Diagonal fallback"] --> W4["Horizontal spread"]
        W5["Velocity damped 10%/frame<br/>Clamped to max speed 4"]
    end

    I -.-> G
    S -.-> G
    S -.-> VX
    S -.-> VY
    S -.-> M
    R -.-> D
    R -.-> C
    P -.-> C
    S -.-> Sand
    S -.-> Water
```

### Memory Buffers

| Buffer | Type | Purpose |
|--------|------|---------|
| `grid` | Uint8Array | Cell type for each particle: Empty, Sand, Water, or Wall |
| `velocityX` | Float32Array | Horizontal velocity field - water momentum |
| `velocityY` | Float32Array | Vertical velocity field - gravity accumulation |
| `color` | Uint32Array | Packed RGBA color per cell, single 32-bit integer write |
| `depth` | Uint16Array | Water depth count for shading computation |
| `moved` | Uint8Array | Per-frame flag preventing double-processing after swap |

### Frame Pipeline

**① Input** - Mouse and touch events map screen coordinates to grid coordinates. A circular brush writes the selected material type and initial color to the grid buffer. Right-click or eraser mode clears cells.

**② Simulate** - The grid is scanned bottom-to-top (matching gravity direction) with a randomized horizontal sweep each frame to prevent directional bias. Sand runs a cellular automaton: try falling straight down, then diagonally, then stay. Sand-to-water swaps create density separation. Water runs a velocity-driven simulation: gravity accumulates into vertical velocity, the cell moves toward its velocity target, and on collision it falls back to diagonal-down or horizontal pressure spread. The moved flag prevents swapped cells from being processed again in the same frame.

**③ Depth + Render** - A bottom-up sweep counts consecutive water cells below each water cell to compute the depth field. Each cell writes its packed RGBA value directly into a Uint32Array view over the ImageData pixel buffer. Water cells get depth-dependent color interpolation plus random shimmer. Sand and wall cells use their pre-baked color. Empty cells get the background color. One 32-bit write per cell.

**④ Display** - A single `putImageData` call transfers the pixel buffer to the canvas. The canvas renders at simulation resolution and is CSS-scaled to fill the viewport with `image-rendering: pixelated` for zero-cost nearest-neighbor upscaling. No intermediate draw calls.

### Material Physics

**Sand - Cellular Automaton**: Priority cascade of fall down → fall diagonally → stay. Sand-water swaps create density separation. Color baked at creation with random variation, dark grain specks, and bright highlights.

**Water - Velocity Field Fluid**: Gravity (0.15/frame) accumulates into vertical velocity. Cell moves toward velocity target position. On blockage: diagonal-down in momentum direction → horizontal spread → opposite spread. Velocity damped 10%/frame, clamped to 4 cells/frame maximum to prevent tunneling. Depth shading computed per frame.

**Wall - Static Barrier**: Never updated during simulation. Purely impassable obstacles. Color baked at creation with crack and patch texture.

## Controls

| Input | Action |
|-------|--------|
| Left click / drag | Paint selected material |
| Right click / drag | Erase |
| Scroll wheel | Brush size |
| `1` | Sand |
| `2` | Water |
| `3` | Wall |
| `4` | Eraser |
| `Space` | Pause / resume |
| `C` | Clear all |
| `+` / `-` | Brush size |

The top-right info box shows grid resolution, FPS, brush radius, selected material, and pause state.

## Performance

On a 1920×1080 display at pixel scale 3, the grid is approximately 640×360 = 230,400 cells. The render loop writes one 32-bit integer per cell into a pre-allocated buffer with a single `putImageData` transfer. The simulation loop processes only active cells. All buffers are pre-allocated - the JavaScript Garbage Collector never runs during gameplay. Typical performance is 60 FPS with thousands of active particles.

