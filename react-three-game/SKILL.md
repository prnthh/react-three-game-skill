---
name: react-three-game
description: Create React Three Game prefabs, edit a running PrefabEditor, or register React Three Fiber component views.
---

# React Three Game

## Choose the entry point

- **New app** — use the [starter cube](https://github.com/prnthh/react-three-game#render-a-cube). Import `GameCanvas` and `PrefabRoot` from `react-three-game/viewer`. Give the canvas parent a height. Use a WebGPU browser.
- **Existing app** — find the mounted `PrefabRoot`, `PrefabInstance` or `PrefabEditor` and follow its data source. Check the installed exports and schemas before adding fields.
- **Saved JSON** — run `npx rtg components Geometry Material` and `npx rtg schema`. Validate command files with `npx rtg validate level.json commands.json` before `npx rtg apply level.json commands.json edited.json`. For app-defined types use the running editor's registry.

## Edit a running scene

Run JavaScript in the editor frame.

```js
const scene = window.scene;
scene.info();
scene.help();
scene.search({ query: 'wall', limit: 20 });
```

Inspect the chosen node with `scene.get({ id, resolved: true })`. Get fields from `scene.components({ names: ['Transform'] })` and command syntax from `scene.commands()`. Use the node's actual component keys.

In Edit mode, group related changes into one undo step. Substitute the chosen ID and desired local position.

```js
const batch = {
  expectedRevision: scene.info().revision,
  commands: [{ op: 'transform', id, position: [0, 1, 0] }]
};
scene.validate(batch);
scene.batch(batch);
scene.look({ id });
await scene.capture({ helpers: false });
```

On a revision conflict, inspect the changed document and rebuild the batch. When asked to save, check `scene.info().saveMethod`. Use `await scene.save()` for host persistence or write `scene.exportJSON()` to the intended file. [Scene API and WebMCP](https://prnth.com/react-three-game/editor-scene-for-agents.md)

## Compose a prefab

- Use one `root`, unique node IDs, keyed `{ type, properties }` components and optional `children`. Preserve IDs and keys during property edits.
- Pair `Geometry` with `Material`. Give the first declaration a `name` and settings. Other nodes can reference that name alone. A `Model` uses its embedded materials.
- Place a copy with `PrefabRef.properties.prefabId` pointing to a packed node, or `properties.url` pointing to another file. Set the placement's own `Transform`.
- Register a custom `Component` with `registerComponent` before mounting the viewer and editor. Return `children` from wrapper views. [Working example](https://github.com/prnthh/react-three-game/blob/main/docs/COMPONENTS.md)

## Task references

[Runtime hooks](rules/RUNTIME_INTEGRATIONS.md) · [Lighting](rules/LIGHTING.md) · [Performance](rules/PERFORMANCE.md) · [Physics](rules/ADVANCED_PHYSICS.md)
