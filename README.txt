DAP FIRE — OFFLINE 3D (prototype)

FILE
- index.html : game source
- libs/three.min.js : required Three.js runtime (not bundled in this starter)

FIRST-TIME SETUP
1. Download the official Three.js build file named three.min.js from the Three.js release package.
2. Put it in this folder: libs/three.min.js
3. Open index.html using a local web server (recommended) or a browser that permits local scripts.
   Example with Python installed: open a terminal in this folder and run:
       python -m http.server 8000
   Then open http://localhost:8000
4. After setup, gameplay itself is offline. No account, matchmaking, or internet opponent is used.

CONTROLS
- Player 1: WASD / arrow keys, F to fire, G to place a temporary energy wall, Space to jump.
- Mobile: left joystick, ACTION, WALL, SKILL, JUMP.
- BY ONE local: Player 2 uses IJKL and Enter (keyboard required for the second player).
- Battle Royale: survive against local bots and stay inside the shrinking zone.
- Clash Squad: local team-vs-team rounds.

IMPORTANT
This is a playable prototype foundation, not a full commercial-scale Free Fire clone.
Character meshes and map props are procedural low-poly 3D assets; realistic licensed character
models, advanced motion-capture animation, polished weapon systems, matchmaking, and a true
two-touchscreen/two-controller local multiplayer setup are not included.
