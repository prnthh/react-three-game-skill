# Runtime hooks

Import from `react-three-game/viewer`. Use these inside a prefab.

| Task | API |
| --- | --- |
| Read the current node or another local node | `useGameObject()` or `useGameObject(id)`. Read `.transform` when mounted. |
| Run behavior in Play | `useComponentActive(enabled)` and R3F `useFrame` |
| Send or receive a notification | `useGameEvents().emit(name, payload)`, `useGameEvent(name, handler)` |
| Expose a callable handle | `createNodeComponentType`, `useRegisterNodeComponent`, `useSceneComponents` |
| Read animation controls | `useGameObject(id).getComponent(SKINNED_MESH_COMPONENT)` |

Edit prefab data for changes that should persist. Use live objects for per-frame motion.
