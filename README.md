# ThreejsFPS

A first-person shooter (FPS) game built with Three.js, featuring pointer lock controls, raycasting-based shooting, and a 3D environment populated with OBJ/MTL models.

Developed by **Sergio Manrique**.

## Features

- **First-person camera controls** using the Pointer Lock API for immersive mouse-look
- **WASD movement** with physics-based velocity and deceleration
- **Jumping** with simulated gravity (spacebar)
- **Shooting mechanic** with raycasting for hit detection and a gun recoil animation
- **3D model loading** supporting OBJ/MTL (with textures), OBJ (without textures), and JSON formats
- **Textured crate object** with diffuse, bump, and normal maps
- **Dynamic lighting** with ambient light, point light (with shadow casting), and hemisphere light options
- **Fog effect** for atmospheric depth
- **Performance monitoring** via stats.js

## Controls

| Key / Input | Action         |
|-------------|----------------|
| W / Up      | Move forward   |
| S / Down    | Move backward  |
| A / Left    | Strafe left    |
| D / Right   | Strafe right   |
| Space       | Jump           |
| Mouse       | Look around    |
| Click       | Shoot          |

## Tech Stack

- **Three.js** -- 3D rendering engine (included locally as `three.js`)
- **OBJLoader / MTLLoader / DDSLoader** -- Three.js loaders for OBJ models, materials, and DDS textures
- **PointerLockControls** -- First-person mouse-look controls via the Pointer Lock API
- **stats.js** -- Real-time performance monitor (FPS, MS, MB)
- **Vanilla JavaScript** -- No build tools or frameworks; runs directly in the browser

## Getting Started

### Prerequisites

- A modern web browser with WebGL support (Chrome, Firefox, Edge, etc.)
- A local HTTP server (required because the project loads model and texture files at runtime)

### Running the Project

1. **Clone the repository:**
   ```bash
   git clone https://github.com/<your-username>/ThreejsFPS.git
   cd ThreejsFPS
   ```

2. **Start a local server.** Any of the following will work:

   ```bash
   # Python 3
   python3 -m http.server 8080

   # Python 2
   python -m SimpleHTTPServer 8080

   # Node.js (with http-server installed globally)
   npx http-server -p 8080
   ```

3. **Open in your browser:**
   ```
   http://localhost:8080
   ```

4. Click the screen to activate pointer lock and start playing.

## Project Structure

```
ThreejsFPS/
├── index.html                 # Main entry point (scene setup, game loop, controls)
├── three.js                   # Three.js library (local copy)
├── PointerLockControls.js     # First-person pointer lock camera controls
├── DDSLoader.js               # Three.js DDS texture loader
├── MTLLoader.js               # Three.js MTL material loader
├── OBJLoader.js               # Three.js OBJ model loader
├── stats.min.js               # Performance monitoring widget
├── Model.js                   # Model loading helper (OBJ, OBJ+MTL, JSON)
├── floorObject.js             # Floor/ground plane creation
├── crateObject.js             # Textured crate with bump/normal maps
├── light.js                   # Lighting helpers (ambient, point, hemisphere)
├── crosshair.png              # Crosshair overlay image
├── P99_MW3.png                # Gun (Walther P99) HUD image
├── cesarImage1.png            # Additional texture asset
├── crate0/                    # Crate texture files
│   ├── crate0_diffuse.jpg     #   Diffuse map
│   ├── crate0_bump.jpg        #   Bump map
│   └── crate0_normal.jpg      #   Normal map
└── models/                    # 3D models and textures
    ├── Tent_Poles_01.*         #   Tent model (OBJ + MTL)
    ├── Campfire_01.*           #   Campfire model (OBJ + MTL)
    ├── Pirateship.*            #   Pirate ship model (OBJ + MTL)
    ├── Tree_low.*              #   Low-poly tree (OBJ + MTL)
    ├── DeadTree.*              #   Dead tree model (OBJ + MTL)
    ├── M4A1.*                  #   M4A1 rifle model (multiple formats)
    ├── medieval-house-2.*      #   Medieval house (OBJ + MTL)
    ├── mini-house.*            #   Mini house (OBJ + MTL)
    ├── space-shuttle-orbiter.* #   Space shuttle (OBJ + MTL)
    ├── cesar.*                 #   Character model (OBJ + MTL)
    ├── gunbot-with-walk-animation.* # Animated gunbot (OBJ + MTL)
    ├── monkey.json             #   Monkey head (JSON, for JSONLoader)
    ├── monkey.blend            #   Monkey head (Blender source)
    ├── monkey_animated.*       #   Animated monkey (Blender + JSON)
    └── universeImage.jpg       #   Skybox background texture
```

## Architecture

The application is structured around a set of plain JavaScript "classes" (constructor functions) that encapsulate different responsibilities:

- **`index.html`** -- Contains the main game logic: scene initialization, the render/animation loop, keyboard/mouse event handling, pointer lock setup, and raycaster-based shooting.
- **`Model.js`** -- Provides `showModelWithTexture()`, `showModelWithoutTexture()`, and `modelLoadWithJSON()` methods for loading 3D assets into the scene.
- **`crateObject.js`** -- Creates a textured `BoxGeometry` mesh with Phong material, bump mapping, and normal mapping.
- **`floorObject.js`** -- Creates a large `PlaneGeometry` ground surface.
- **`light.js`** -- Wraps Three.js light creation (ambient, point with shadows, hemisphere).
- **`PointerLockControls.js`** -- Implements first-person camera rotation via the Pointer Lock API.

## License

No license file is included in this repository. Contact the author for usage terms.
