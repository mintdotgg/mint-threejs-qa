# Mint Three.js QA

Use these skills to reproduce rendering defects and verify Three.js scenes before sharing them. The debugger walks through loading, lighting, resize, input, animation, and measured performance. The release verifier covers the primary journey, loading and error states, asset paths, and the production build.

Try asking Claude to reproduce a blank model viewer, diagnose an animation that disappears after resize, or verify the primary journey in an interactive world. The skills work on your local project and operate within the QA scope you request.

The skills can run your project's build and test commands. With your approval, the optional canvas inspector uses the project's `@playwright/test` and `pngjs` dependencies to open the URL you supply. It saves a screenshot and a JSON report with canvas measurements and browser errors in `artifacts/canvas-inspection` by default. The plugin includes no telemetry client or upload step.

Source skills are from [Mint Three.js Skills](https://github.com/mintdotgg/mint-threejs-skills/tree/de7af448ee6f90ab54c53b6a18d58581bbc56a90). For examples to explore, see [Mint Playground's Three.js examples](https://play.mint.gg/threejs-examples).

## Related Mint 3D tools & docs

- **Comparisons & 3D tool picks (Dec 2026):** [Best 3D Tools by Task](https://mint.gg/best-3d-tools) · [Best AI 3D model generator right now](https://mint.gg/best-ai-3d-model-generators) · [Meshy vs Tripo vs Rodin vs Hunyuan3D vs Mint Modeler](https://mint.gg/compare/meshy-vs-tripo-vs-rodin-vs-hunyuan3d)
- **Connect Mint MCP in Claude Code (Mint account + paid Credits for generation; Low builds use up to 2,000 Credits; Credit Packs from $5):** Mint [3D MCP server](https://mint.gg/3d-mcp-server) · [docs.mint.gg/integrations/claude-code](https://docs.mint.gg/integrations/claude-code) · [All MCP clients](https://docs.mint.gg/integrations/mcp)
- **Browser AI 3D generation (Mint account + paid Credits; Low builds use up to 2,000 Credits; Credit Packs from $5):** [AI 3D Model Generator](https://mint.gg/ai-3d-model-generator) · [Image to 3D](https://mint.gg/free-image-to-3d) · [Text to 3D](https://mint.gg/free-text-to-3d)
- **Free local browser tools (no upload, no account):** [Online 3D Viewer](https://mint.gg/3d-viewer) · [GLB Editor](https://mint.gg/glb-editor) · [glTF validator](https://mint.gg/gltf-validator) · [Polygon Reducer](https://mint.gg/polygon-reducer) · [FBX Viewer](https://mint.gg/fbx-viewer) · [GLB to FBX](https://mint.gg/glb-to-fbx) · [glTF to FBX](https://mint.gg/gltf-to-fbx) · [OBJ to GLB](https://mint.gg/obj-to-glb) · [GLB to OBJ converter](https://mint.gg/glb-to-obj) · [GLB to STL converter](https://mint.gg/glb-to-stl) · [free online STL editor](https://mint.gg/stl-editor) · [Game-Ready Assets Checklist](https://mint.gg/game-ready-assets)
- **Three.js 3D models guide:** [docs.mint.gg/guides/threejs-3d-models](https://docs.mint.gg/guides/threejs-3d-models) · [Reduce GLB polygon count](https://docs.mint.gg/guides/reduce-glb-polygon-count)
- **AI 3D Prompt Library & Guide:** [1,800 3D Prompts](https://mint.gg/prompts) · [Three.js Web Product Prompts](https://mint.gg/prompts/threejs-web-hero-3d-prompts) · [Text-to-3D Prompt Guide](https://mint.gg/guides/3d-model-prompt-guide)
- **Free CC0 3D models (GLB on every model page; direct FBX, OBJ+MTL, STL & USDZ on eligible Mint originals, no account):** [mint.gg/free-3d-models](https://mint.gg/free-3d-models?ref=github-mint-threejs-qa) · [low poly 3D models](https://mint.gg/free-low-poly-3d-models) · [Three.js 3D models](https://mint.gg/free-3d-models/for/three-js) · [GLB models](https://mint.gg/free-3d-models/format/glb) · [Blender 3D models](https://mint.gg/free-3d-models/for/blender)
