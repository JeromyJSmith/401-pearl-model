# 401 Pearl: 3D model web page

- `index.html`: viewer (Google model-viewer, loaded from unpkg).
- `401-pearl.glb`: visible geometry from the live Blender file, Draco-compressed. Exported 2026-12-06.

Local preview: `python3 -m http.server 8000` in this folder, then open http://localhost:8000.

GitHub Pages: push this folder to a repo, then Settings > Pages > Deploy from branch (main, root).


## Model source (2026-12-06)

`401-pearl-pascal.glb` is the GLB exported by the Pascal editor itself (project pearl401-wraparound-preview, Draco-compressed with gltf-transform). The page loads this file. `401-pearl.glb` is the earlier Blender-derived approximation and is no longer shown.
