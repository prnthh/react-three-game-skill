# Box3D physics

Use `react-three-game/physics` for prefab collision and capsule movement. Author `BoxCollider` and `MeshCollider` components independently of rendered geometry. `compilePrefabColliders` expands packed instances and applies their world transforms.

```ts
import { ColliderWorld, compilePrefabColliders } from 'react-three-game/physics';

// Build once from the level's prefab. Dispose the world when unloading it.
const world = new ColliderWorld(compilePrefabColliders(level), { radius: 0.35 });
try {
  const result = world.move([0, 1, 0], 1.8, [0, -2, 0], 1 / 60);
  // Read result.position, result.velocity and result.grounded.
} finally {
  world.dispose();
}
```

`move` takes the capsule's foot position, total height, velocity, and step duration. Keep the fixed-step loop and movement rules in the host.

For dynamic or kinematic bodies, use the `b3` bindings and pass the same native world to `CapsuleMover`. During Play, gather input before the physics step and copy completed body poses into Three.js objects afterward. Use document edits for authored transforms and settings.

The Village demo shows terrain meshes, dynamic props, and jointed ragdolls in one Box3D world. [Village demo](../../../docs/app/demo/village/page.tsx) · [Box3D runtime](../../../docs/app/demo/components/box3d/Box3DRuntime.tsx)
