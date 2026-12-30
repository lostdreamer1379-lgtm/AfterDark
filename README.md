# AFTERDARK

AFTERDARK is a private, dark, cinematic web experience for writing thoughts and converting them into animated particles. It is implemented as a dependency-light, self-contained single-page application in one HTML file.

The app first shows the entered words on the screen. It then converts those words into particles and applies one of ten 2D physical effects or seven Three.js 3D effects. Optional synthesized sound accompanies the selected effect.

All text processing happens locally in the browser. AFTERDARK does not use a server, database, account system, analytics service, or text-storage API. Entered text exists only in the page's current JavaScript state and is cleared after release.

---

## Table of Contents

- [Highlights](#highlights)
- [System Overview](#system-overview)
- [Architecture](#architecture)
- [Runtime Architecture](#runtime-architecture)
- [User Experience Flow](#user-experience-flow)
- [Text-to-Particle Pipeline](#text-to-particle-pipeline)
- [Canvas Rendering](#canvas-rendering)
- [2D Release Effects](#2d-release-effects)
- [3D Release Effects](#3d-release-effects)
- [Audio System](#audio-system)
- [Settings](#settings)
- [Privacy and Data Handling](#privacy-and-data-handling)
- [Responsive and Accessibility Behavior](#responsive-and-accessibility-behavior)
- [Browser Requirements](#browser-requirements)
- [Project Structure](#project-structure)
- [Running the Project](#running-the-project)
- [Deployment](#deployment)
- [Configuration Reference](#configuration-reference)
- [Animation and State Lifecycle](#animation-and-state-lifecycle)
- [Edge Conditions](#edge-conditions)
- [Testing](#testing)
- [Known Limitations](#known-limits)
- [Implementation Notes](#implementation-notes)
- [Troubleshooting](#troubleshooting)
- [License](#license)

---

## Highlights

- Single-file HTML/CSS/JavaScript implementation
- Animated cinematic landing experience
- Text rasterization into particle sources
- Ten distinct 2D Canvas particle models
- Seven real Three.js 3D effects
- Text remains visible while the release begins
- Random 2D or 3D effect selection
- Independent 2D and 3D particle batches
- Optional Web Audio sound synthesis
- Adjustable animation speed
- Ambient-only viewing mode
- Reduced-motion support
- Fullscreen support
- Mobile viewport and safe-area support
- No server or persistent text storage
- PWA-style data manifest and icon metadata

---

## System Overview

AFTERDARK is a presentation and rendering application rather than a conventional web application with a backend.

```mermaid
flowchart LR
    U[User] --> UI[HTML UI]
    UI --> E[Textarea]
    E -->|Submit text| RP[Release Pipeline]
    RP --> T[Text Rasterizer]
    T -->|Canvas pixels| P2D[2D Particle Sampler]
    T -->|Mapped 3D positions| P3D[3D Particle Builder]
    P2D --> C2D[fxcanvas 2D Engine]
    P3D --> C3D[threeCanvas Three.js Engine]
    C2D --> SCREEN[Browser Screen]
    C3D --> SCREEN
    RP --> BG[Ambient bgcanvas]
    RP --> AUDIO[Web Audio Synthesizer]
    BG --> SCREEN
    AUDIO --> SPEAKER[Optional Browser Audio]

    SETTINGS[Settings Panel] --> STATE[Shared Runtime State]
    STATE --> C2D
    STATE --> C3D
    STATE --> AUDIO
    STATE --> BG
```

The application uses three primary canvases:

| Canvas | Purpose |
|---|---|
| `bgcanvas` | Continually drifting ambient particles and dark gradient |
| `threeCanvas` | Three.js 3D release scenes |
| `fxcanvas` | 2D release effects and text previews |

A release overlay is also used to briefly darken and vignette the viewport during the effect.

---

## Architecture

The repository consists of a single source file:

```text
D:\AfterDark
|-- AFTERDARK.html
`-- README.md
```

`AFTERDARK.html` contains:

- Document metadata
- PWA manifest data
- Google Font links
- Inline CSS
- HTML structure
- Inline JavaScript
- Ambient 2D canvas engine
- 2D release engine
- Three.js 3D engine
- Web Audio synthesizer
- Settings UI logic
- Landing and ambient-mode flow

Three.js is loaded at runtime from jsDelivr. Google Fonts are loaded from Google Fonts. The application itself requires no build system or package installation.

---

## Runtime Architecture

```mermaid
flowchart TD
    A[Page Load] --> B[Read reduced-motion preference]
    B --> C[Initialize shared state]
    C --> D[Resize canvases]
    D --> E[Initialize ambient particles]
    E --> F[Start ambient animation loop]
    F --> G[Render landing sequence]

    G --> H{First visit or reduced motion?}
    H -->|Yes| I[Use shortened landing]
    H -->|No| J[Use full cinematic landing]

    I --> K[Enter application]
    J --> K

    K --> L[User enters text]
    L --> M{Text trimmed length > 0?}
    M -->|No| N[Release button disabled]
    M -->|Yes| O[Release button enabled]
    O --> P{Selected engine?}

    P -->|2D| Q[Rasterize text]
    P -->|3D| R[Rasterize text and map points]

    Q --> S[Create 2D particle batch]
    R --> T[Create Three.js object group]
    S --> U[Preview text]
    T --> U
    U --> V[Morph text into particles]
    V --> W[Apply effect forces and lifetimes]
    W --> X[Remove completed objects]
```

### Shared Runtime State

The runtime state is held in the following structure:

```javascript
const state = {
  style: "random",
  engine: "2d",
  speed: 1,
  ambient: false,
  reducedMotion: prefersReduced,
  sound: false,
  vol: 0.5
};
```

| Property | Meaning |
|---|---|
| `style` | Selected 2D or 3D effect key, or random mode |
| `engine` | Active rendering engine: `2d` or `3d` |
| `speed` | Animation speed multiplier |
| `ambient` | Whether the writer interface is hidden |
| `reducedMotion` | Whether reduced animation behavior is enabled |
| `sound` | Whether effect audio is enabled |
| `vol` | Master effect volume |

---

## User Experience Flow

### 1. Landing

The app opens with a black cinematic screen. A central vertical threshold widens and reveals:

- The AFTERDARK wordmark
- "You don't have to be okay here."
- "Be whatever you are."
- An `ENTER` button

The landing has a timed introductory sequence. A `skip` control is available to shorten it.

The browser stores only `ad_seen` in local storage to determine whether the shortened landing has already been seen. This value is not used to store or transmit the user's written text.

If the operating system requests reduced motion, the landing is shortened and animations are disabled or reduced.

### 2. Writing

The main view contains:

- A compact AFTERDARK wordmark
- A settings button
- A central textarea
- A `LET IT GO` button
- A keyboard hint

The release button is disabled while the textarea contains only whitespace or is empty.

Users can release text with:

- The `LET IT GO` button
- `Ctrl + Enter`
- `Cmd + Enter` on macOS

### 3. Releasing

When a release starts:

1. The text is trimmed.
2. The selected engine prepares the text as an offscreen raster.
3. The text remains visible during a short hold.
4. 2D mode draws the raster and morphs it toward particles.
5. 3D mode maps text pixels into Three.js world positions and creates scene objects.
6. The selected physical model applies movement, gravity, turbulence, scaling, and lifetime behavior.
7. The textarea clears only after the morph sequence.

Edits made during an active release are protected: the app does not clear newer text that differs from the released text.

### 4. Ambient Mode

Ambient mode removes the writer from view, keeping the ambient particle field and a low-opacity settings/topbar state visible.

The `return to writing` control exits ambient mode and restores the interface.

The `#ambient` URL hash can also activate the landing and then enable ambient mode automatically after loading.

---

## Text-to-Particle Pipeline

### Rasterization

The `rasterizeText(text)` function creates an offscreen canvas and draws the user's text onto it.

Its steps are:

1. Calculate a font size based on text length.
2. Set the Cormorant Garamond font.
3. Split text into words.
4. Wrap lines to a maximum viewport-based width.
5. Limit output to 14 lines.
6. Draw text into an offscreen canvas.
7. Read pixel alpha values.
8. Sample opaque pixels into particle source positions.
9. Offset all source positions to the center of the viewport.

This makes the original text the source pattern for the particle system.

### Sampling Density

To keep rendering responsive:

- Desktop 2D effects cap particles at approximately 2400.
- Mobile 2D effects cap particles at approximately 1200.
- Desktop 3D effects cap particles at approximately 500 to 900, depending on style.
- Mobile 3D effects cap particles at approximately 160 to 500, depending on style.
- Mercury is intentionally more limited because it uses instanced meshes.

If there are more source points than the selected cap, the code selects every Nth point.

---

## Canvas Rendering

### Ambient Canvas

`bgcanvas` continuously draws:

- A radial black-to-dark-surface gradient
- 40 ambient particles on small screens
- 90 ambient particles on larger screens

Particles have:

- Position
- Radius
- Velocity
- Opacity
- Violet or silver color family

Unless reduced motion is enabled, particles:

- Drift slowly
- Respond to the mouse within a small radius
- Wrap around screen boundaries
- Add a low-frequency sine-wave drift

The loop pauses rendering while `document.hidden` is true, preserving resources in background tabs.

### 2D Release Canvas

`fxcanvas` owns the 2D particle batches.

The app supports overlapping releases. Each batch contains:

- Particle positions
- Velocities
- Radius
- Rotation
- Lifetime
- Seed
- Style configuration
- Wind direction
- Text preview
- Morph state

The 2D loop clears the canvas once per frame and redraws all active batches.

### 3D Release Canvas

`threeCanvas` is owned by a Three.js WebGL renderer.

The scene includes:

- A perspective camera
- A hemisphere light
- A directional light
- Point-sprite particle groups
- Instanced Mercury-style meshes

The 3D camera slowly drifts around the scene:

```javascript
camera.position.x = Math.sin(time) * 18;
camera.position.y = Math.cos(time * 0.8) * 10;
```

---

## 2D Release Effects

The 2D engine uses different shape types, forces, drag, life ranges, colors, and optional visual behavior.

| Effect | Shape | Visual behavior | Audio character |
|---|---|---|---|
| Inferno | Spark | Upward buoyancy and turbulent heat motion | Warm bandpass noise with clicks |
| Smoke | Blob | Slow rise with broad softened turbulence | Low-pass noise |
| Shatter | Shard | High-speed downward break with rotation | Short high-pass clicks |
| Asunder | Shard | Rotating fragments with directional wind | Bandpass noise with clicks |
| Undertow | Blob | Slow blue downward/current motion | Deep low-pass noise |
| Gale | Shard | Strong wind, turbulence, and rapid travel | Broad bandpass noise |
| Frost | Shard | Crystalline fragments with slow gravity | High-pass ice-like noise |
| Cosmos | Spark | Slow drift, violet colors, and twinkle | Gentle low-pass noise |
| Volt | Spark | Fast flickering electrical motion | Bright bandpass noise and clicks |
| Dust | Spark | Slow, low-energy settling | Soft low-pass noise |

### Inferno

- `spark` shape
- Negative gravity to rise
- Buoyancy increase after 45% of lifetime
- Turbulent sine offset
- Orange-to-dark ember color interpolation

### Smoke

- `blob` shape
- Slight upward acceleration
- Low speed
- Rounded blur-like radial gradient
- Violet-gray-to-dark fade

### Shatter

- `shard` shape
- High initial speed
- Strong downward gravity
- Rotation
- Cool white-to-blue shards

### Asunder

- `shard` shape
- Rotational fragments
- Directional wind
- Medium gravity
- Ochre, gray, and dark brown color path

### Undertow

- `blob` shape
- Slow current-like motion
- Downward gravity
- Minimal turbulence
- Deep blue radial blobs

### Gale

- `shard` shape
- Strong spread and horizontal wind
- Zero base gravity
- High turbulence
- Silver-gray shards

### Frost

- `shard` shape
- Downward gravity
- Low turbulence
- Rotating shard rectangles
- White-to-cyan icy colors

### Cosmos

- `spark` shape
- Slight upward gravity
- Slow twinkling
- Light, violet, and dark purple colors

### Volt

- `spark` shape
- Fast movement
- High turbulence
- Random flicker
- Cyan-white electrical sparks

### Dust

- `spark` shape
- Low speed
- Gentle gravity
- Low turbulence
- Gray, subdued particle life

### 2D Morph Process

For normal motion, a newly created 2D batch:

1. Keeps the text raster visible.
2. Fades the raster opacity toward the particle stage.
3. Waits approximately 34 animation frames.
4. Starts particle physics.
5. Draws particles using their style-specific shape.
6. Removes the batch after every particle expires.

The text preview is cleared from the browser textarea after the release hold, while the offscreen preview remains only briefly as part of the visual effect.

---

## 3D Release Effects

The 3D engine uses the following styles:

| Effect | Mode | Geometry / behavior |
|---|---|---|
| Mercury | `metal` | Reflective instanced spheres with PBR lighting |
| Ember | `glow` | Rising additive point sprites |
| Veil | `fog` | Soft normal-blend point sprites |
| Hourglass | `fall` | Falling particles with a lower floor |
| Bleed | `ink` | Slow heavy point droplets |
| Nova | `explode` | Radial explosive expansion |
| Eclipse | `implode` | Inward gravitational collapse |

### Mercury

- Uses `THREE.InstancedMesh`
- Uses `SphereGeometry`
- Uses `MeshStandardMaterial`
- Metalness is `1`
- Roughness is `0.18`
- Droplets receive scene lighting
- They fall and bounce against the bottom boundary
- Instance matrices are updated during animation

### Ember

- Uses additive point sprites
- Slow negative gravity
- Heat-like upward movement
- Orange and dark red color transition

### Veil

- Uses normal blending
- Soft translucent point texture
- Slow upward motion
- Large point size
- Gray and violet color transition

### Hourglass

- Uses additive point sprites
- Particles fall toward a lower floor
- Floor settling behavior changes velocity
- Sand-like warm color progression

### Bleed

- Uses additive point sprites
- Dark red to near-black color progression
- Slow heavy movement
- Gravity and drag simulation

### Nova

- Uses explosive radial motion
- Bright starting color
- Fast short life
- Violet and dark-purple fade

### Eclipse

- Uses an inward force toward the origin
- Violet-to-dark palette
- Compression and implosion behavior
- Medium lifetime

### 3D Mapping

Text pixels are mapped to Three.js world coordinates based on:

- Camera field of view
- Camera position
- View aspect ratio
- Viewport center
- Random depth between -30 and +30

This converts a flat text raster into a 3D surface-shaped point field.

---

## Audio System

Audio is synthesized through the Web Audio API. No audio files or remote media are required.

### Noise Source

On first use, the app creates:

- An `AudioContext`
- A two-second mono noise buffer
- Randomized noise samples

The source is reused for sound effects.

### Effect Processing

Each release style defines:

- Filter type
- Filter frequency
- Filter quality
- Duration
- Gain
- Optional click count
- Optional click filter frequency

The effect uses:

```text
NoiseBuffer -> BiquadFilter -> Gain -> Destination
```

### Clicks

Some styles add short, randomized click-like bursts.

Each click:

- Uses the same noise buffer
- Uses a bandpass filter
- Starts at a random time within the effect
- Ends after approximately 50 milliseconds

Audio starts only after the user enables sound. Browser audio policies require a user gesture, which is why enabling the switch calls `ensureAudio()`.

---

## Settings

The settings panel contains:

### Release Style

- Random
- All ten 2D styles

### Three.js Effects

- Random 3D
- Mercury
- Ember
- Veil
- Hourglass
- Bleed
- Nova
- Eclipse

Selecting a style automatically selects its engine:

- 2D selection sets `state.engine = "2d"`
- 3D selection sets `state.engine = "3d"`

### Speed

- Slow: `0.6`
- Normal: `1`
- Fast: `1.6`

Speed alters:

- Position movement
- Gravity application
- Rotation
- Particle velocity
- Turbulence update

### Sound

- Sound effects switch
- Volume range from `0` to `1`
- Volume step `0.05`

### Environment

- Ambient mode
- Reduced motion
- Fullscreen

The settings panel closes when a click is made outside its content and outside the settings button.

---

## Privacy and Data Handling

AFTERDARK's privacy model is:

- The text is handled only in the browser.
- The text is not sent to an application API.
- No database is used.
- No text is written to local storage.
- No text is written to a cookie.
- No text is included in a URL.
- No analytics package is included.
- Refreshing or closing the page removes the textarea value.
- The only written local-storage value used by the app is `ad_seen`.

The app does load external resources:

- Three.js from jsDelivr
- Google Fonts

Those providers receive normal network metadata such as IP address and browser request information. The user's entered text is not included in those requests.

---

## Responsive and Accessibility Behavior

### Responsive Layout

- `innerWidth` controls particle density.
- Viewport widths below 700 pixels use lower 2D and 3D particle caps.
- Text raster width is limited to `86vw` or 960 pixels.
- Font size is constrained based on text length.
- Settings panel width is limited to 88vw.
- Safe-area insets are used for top, bottom, and fullscreen padding.

### Reduced Motion

The app detects:

```javascript
matchMedia("(prefers-reduced-motion: reduce)")
```

When enabled:

- Landing animations are disabled or shortened.
- Landing is shown in its final state.
- Ambient particle movement stops.
- 2D release particles are immediately retired instead of moving.
- 3D groups are marked for immediate removal.
- Morph frames are not needed.
- The text is released immediately.

Users can also enable reduced motion from the settings panel.

### Keyboard

- `Ctrl + Enter` or `Cmd + Enter` submits text.
- Native textarea editing and caret behavior remain available.
- Settings controls are buttons and switches.
- A focus-visible style is provided for the enter and settings controls.
- The textarea has an accessible label.

### Scrolling and Overflow

- The document uses `overflow: hidden`.
- The textarea handles its own vertical scrolling.
- The settings panel can scroll vertically.

---

## Browser Requirements

AFTERDARK requires a modern browser with support for:

- HTML5 Canvas 2D
- JavaScript modules are not required
- ES6 JavaScript features
- `requestAnimationFrame`
- CSS custom properties
- Web Audio API
- Optional WebGL and Three.js
- Optional Fullscreen API
- Optional local storage

Canvas 2D and most UI functionality can work even if Three.js or WebGL is unavailable. 3D mode falls back to a 2D random release effect.

---

## Project Structure

The complete app is contained in `AFTERDARK.html`.

### Major HTML Regions

| Region | Purpose |
|---|---|
| `landing` | Introductory cinematic screen |
| `main` | Writer interface |
| `topbar` | Wordmark and settings control |
| `editor-shell` | Styled textarea container |
| `releaseBtn` | Release submission control |
| `settings` | Effect, sound, and environment settings |
| `ambientExit` | Button to return from ambient mode |

### Major JavaScript Regions

| Region | Responsibility |
|---|---|
| Canvas setup | Resize and context management |
| Ambient engine | Background particle rendering |
| `STYLES` | 2D effect definitions |
| `STYLES3D` | 3D effect definitions |
| Text rasterizer | Convert text into source pixels |
| 2D burst engine | 2D text preview and particles |
| Three.js engine | 3D scenes and objects |
| Web Audio engine | Synthesized sounds |
| UI wiring | Settings, landing, release, fullscreen |

---

## Running the Project

No installation or build step is required.

### Option 1: Open Directly

Open `AFTERDARK.html` in a modern browser.

Direct file mode may restrict:

- Fullscreen behavior
- Font loading
- External script loading
- Browser security behavior

### Option 2: Local HTTP Server

From the project directory:

```powershell
cd D:\AfterDark
python -m http.server 4173
```

Open:

```text
http://127.0.0.1:4173/AFTERDARK.html
```

Stopping the server:

```powershell
Ctrl+C
```

### Alternative Servers

Python 3:

```powershell
python -m http.server 8080
```

Node:

```powershell
npx serve .
```

### Node HTTP smoke test

```powershell
curl http://127.0.0.1:4173/AFTERDARK.html
```

Expected status:

```text
200 OK
```

---

## Deployment

AFTERDARK can be deployed to any static host.

Suitable hosts include:

- GitHub Pages
- Cloudflare Pages
- Netlify
- Vercel static deployment
- Azure Static Web Apps
- IIS or another standard static web server

Deploy `AFTERDARK.html` as the root or as a named HTML page.

For the `#ambient` route behavior, no server-side routing is required.

### Deployment Checklist

1. Upload `AFTERDARK.html`.
2. Confirm HTTPS is enabled.
3. Confirm Three.js can load from jsDelivr.
4. Confirm Google Fonts can load.
5. Test with JavaScript enabled.
6. Test on desktop and mobile.
7. Test WebGL-enabled and WebGL-disabled browser profiles.
8. Test fullscreen in the target browser.
9. Test keyboard submission.
10. Test sound after enabling the settings switch.

---

## Configuration Reference

### 2D Style Configuration

A 2D style is defined with properties such as:

| Property | Purpose |
|---|---|
| `label` | UI name |
| `shape` | `spark`, `blob`, or `shard` |
| `colors` | Start, middle, and end colors |
| `speed` | Base movement speed |
| `spread` | Initial velocity spread |
| `grav` | Base gravity |
| `drag` | Velocity damping |
| `turb` | Turbulence strength |
| `turbF` | Turbulence frequency |
| `life` | Minimum and maximum particle life |
| `rot` | Enables rotation |
| `wind` | Enables directional wind |
| `twinkle` | Enables twinkling |
| `flicker` | Enables random flicker |
| `buoyant` | Enables upward motion |
| `audio` | Sound configuration |

### 3D Style Configuration

A 3D style is defined with properties such as:

| Property | Purpose |
|---|---|
| `label` | UI name |
| `mode` | Point or mesh behavior |
| `color` | Mercury base color |
| `colors` | Three.js color interpolation values |
| `size` | Point sprite size |
| `grav` | Gravity or inward/outward force |
| `drag` | Velocity damping |
| `spread` | Initial radial spread |
| `floor` | Optional lower boundary |
| `life` | Object lifetime range |
| `bounce` | Bounce factor |
| `audio` | Sound configuration |

---

## Animation and State Lifecycle

### Landing Lifecycle

```text
Page load
  -> Check reduced-motion preference
  -> Check ad_seen
  -> Start or shorten landing animation
  -> Enter main interface
```

### 2D Release Lifecycle

```text
Receive text
  -> Trim whitespace
  -> Reject empty text
  -> Rasterize text
  -> Create preview canvas and particles
  -> Hold/fade text
  -> Add overlapping batch
  -> Run 2D frame loop
  -> Apply forces
  -> Remove expired particles
  -> Stop 2D loop when no batches remain
```

### 3D Release Lifecycle

```text
Receive text
  -> Verify Three.js availability
  -> Initialize renderer, scene, camera, and lights
  -> Rasterize text
  -> Map pixels to world coordinates
  -> Build points or instanced mesh
  -> Run 3D frame loop
  -> Update matrices and positions
  -> Remove expired groups
  -> Dispose geometry and materials
  -> Stop loop when no groups remain
```

### Repeated Releases

Releases can overlap:

- 2D batches are stored in `fxBatches`.
- 3D groups are stored in `activeGroups3D`.
- A 2D loop starts once and renders all batches.
- A 3D loop starts once and updates all groups.

---

## Edge Conditions

The implementation accounts for the following conditions:

| Condition | Behavior |
|---|---|
| Empty textarea | Release button remains disabled |
| Whitespace-only textarea | Text is rejected after trimming |
| Long text | Font size decreases and lines are capped to 14 |
| More text pixels than device cap | Every Nth sampled point is used |
| Mobile viewport | Lower particle caps are used |
| Repeated release | Existing effects continue while a new release starts |
| Text edited during release | The original release continues, but newer text is not cleared |
| Reduced motion | Text transitions immediately and motion is minimized |
| Missing Three.js | Selected 3D effect falls back to a 2D random effect |
| WebGL initialization failure | Three.js is disabled and the 2D fallback is used |
| Blocked local storage | Landing and app still work |
| Background tab | Ambient drawing pauses |
| Missing sound support | User interaction still controls the UI |
| Fullscreen API unavailable | No forced fullscreen behavior |
| Fullscreen exit | Exit uses the browser API when available |
| Overlapping 3D batches | Groups are removed independently |

---

## Testing

### Automated Static Checks

The following checks have been used for this repository:

```powershell
node -e "const h=require('fs').readFileSync('D:/AfterDark/AFTERDARK.html','utf8'); const ms=[...h.matchAll(/<script(?:[^>]*)>([\s\S]*?)<\/script>/g)].filter(m=>m[1].trim()); new Function(ms[ms.length-1][1]); console.log('JavaScript syntax OK')"
```

An HTTP smoke test can be run with:

```powershell
python -m http.server 4173 --directory D:\AfterDark
```

Then:

```powershell
curl.exe -I http://127.0.0.1:4173/AFTERDARK.html
```

Expected status: `200`.

### Manual UI Test Matrix

| Test | Steps | Expected result |
|---|---|---|
| First landing | Load the app without `ad_seen` | Full landing sequence appears |
| Return landing | Reload after entering once | Shorter landing appears |
| Skip landing | Click `skip` | Main writer opens |
| Empty release | Leave textarea empty | Release button remains disabled |
| Whitespace release | Enter only spaces | Release button remains disabled |
| 2D release | Select a 2D style and submit text | Text remains visible, then morphs into particles |
| 3D release | Select a 3D style and submit text | Text remains visible, then 3D particles appear |
| Random 2D | Select random in 2D section | A random 2D style is used |
| Random 3D | Select random 3D | A random 3D style is used |
| Short text | Enter one word | Particle source remains readable and animates |
| Long text | Enter 1000+ characters | Text wraps, samples, and stays responsive |
| Typing during release | Edit text after starting release | New text remains and is not cleared |
| Repeated release | Submit multiple effects quickly | Multiple effects can overlap |
| Ambient mode | Enable ambient mode | Writer hides and ambient view remains |
| Return from ambient | Click `return to writing` | Writer and controls restore |
| Reduced motion | Enable OS or settings reduced motion | Motion is minimized |
| Sound disabled | Release text with sound off | No audio starts |
| Sound enabled | Enable sound and release text | Synthesized style-specific audio plays |
| Volume | Change range to 0 and 1 | Audio gain changes |
| Fullscreen | Enable fullscreen | Browser enters fullscreen |
| Fullscreen exit | Toggle off or press browser escape | Browser exits fullscreen |
| Mobile layout | Resize to 375px width | Settings, text, and controls remain usable |
| Background tab | Switch tabs while app runs | Ambient loop pauses |
| Reload | Enter text and reload | Text is not restored |
| `#ambient` | Open `AFTERDARK.html#ambient` | App enters writer and ambient mode |

### Browser Test Matrix

Recommended minimum coverage:

| Browser | Areas |
|---|---|
| Chrome / Edge | Canvas 2D, Three.js, Web Audio, fullscreen |
| Firefox | Canvas 2D, Three.js, Web Audio |
| Safari | 2D fallback, Web Audio, fullscreen, safe-area behavior |
| Mobile Chrome | Touch, reduced layout, lower particle caps |
| Mobile Safari | Touch, safe areas, WebGL, fullscreen limitations |

### Performance Testing

Check:

- Long-text release does not freeze the UI.
- Mobile 3D mercury remains stable.
- Rapid repeated releases do not leave 2D loops active forever.
- Switching tabs stops unnecessary drawing.
- Disposed 3D groups no longer remain in `activeGroups3D`.
- 2D batches are removed after all particles expire.

---

## Known Limits

- There is no build pipeline or formal automated browser suite.
- Browser support for direct `file://` loading can vary.
- Three.js is loaded from a CDN and requires network access for 3D mode.
- Google Fonts are loaded externally and may fall back to system fonts.
- 3D Mercury uses limited instanced geometry for performance.
- Large text may cause expensive offscreen canvas sampling.
- Safari and embedded browser engines may restrict Web Audio or WebGL behavior.
- Browser privacy modes can block local storage or fullscreen.
- The app does not provide text history or undo.
- Text is intentionally not preserved after release or reload.

---

## Implementation Notes

### Why the App Uses Three Canvases

The three canvases separate responsibilities:

- Ambient particles should remain independent of releases.
- 2D release particles use one dedicated 2D context.
- 3D scenes need a separate WebGL renderer.

This prevents 2D release rendering from clearing or replacing the ambient background.

### 2D Morph Implementation

The 2D engine draws the offscreen text raster during the early morph phase. Its particles initially have their source positions and gradually begin their configured force model.

Reduced-motion mode retires particle life immediately instead of applying forces.

### 3D Mercury Implementation

Mercury uses instanced spheres instead of separate mesh objects. This is a compromise between visual quality and performance.

### Error Handling

External resource and browser API failures are handled conservatively:

- local storage operations are inside `try/catch`
- fullscreen operations are checked before use
- Three.js availability is checked
- WebGL initialization is wrapped in `try/catch`
- missing WebGL falls back to the 2D engine

### State and Memory

Expired 2D batches and 3D groups are removed from their active arrays. 3D geometry and materials are disposed when groups expire.

---

## Troubleshooting

### 3D Mode Does Not Appear

Check:

1. Internet access is available.
2. jsDelivr can be reached.
3. WebGL is enabled.
4. Hardware acceleration is enabled.
5. Browser privacy extensions are not blocking scripts.

If Three.js or WebGL fails, 3D mode should fall back to 2D random particles.

### Audio Does Not Play

Check:

1. Sound effects are enabled.
2. Volume is above zero.
3. The browser tab is allowed to play audio.
4. No system or browser mute is active.
5. The effect is released after a user gesture.

### Text Does Not Clear

If text was edited during the release, the app intentionally preserves the newer text. Otherwise, wait until the release hold completes.

### Landing Is Skipping

The app stores `ad_seen` in local storage after entering the main app. Clear site data or remove `ad_seen` to restore the first-visit landing.

### Landing Is Slow

Use the `skip` control or enable reduced motion.

### App Looks Blank

Confirm:

1. JavaScript is enabled.
2. `AFTERDARK.html` is loaded.
3. External scripts and fonts are not blocked.
4. The browser supports CSS and Canvas.

---

## License

No license file is currently included in the repository. Distribution or reuse should therefore be limited unless the project owner explicitly adds an applicable license.
