# Lighting

- Add `HemisphereLight` for fill and `DirectionalLight` for sunlight.
- For reflections, add `Environment` with a child `Sky`. Change `intensity` for lighting and `backgroundIntensity` for the visible sky.
- For shadows, check root `RenderSettings.shadows`, light and mesh `castShadow`, and receiver `receiveShadow`.
- Inspect fields with `npx rtg components Environment Sky DirectionalLight RenderSettings`. [JSON example](https://github.com/prnthh/react-three-game/blob/main/docs/LIGHTING.md)
