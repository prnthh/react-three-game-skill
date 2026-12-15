# Measure a scene change

Keep the camera, viewport, scene and renderer settings fixed. Compare load to first rendered content, edit to visible update, and steady frame times separately. In this repository use `/?debug` or `/demo/parkour?debug`.

For repeated compatible meshes, set `instanced: true` on each participating `Geometry` or rigid `Model`. Sharing a material alone does not request instancing. Check draw calls and interaction after the change.

For incremental loading and removal, see `NodeMountBudget` and `ScheduledGroup` in the [prefab guide](https://github.com/prnthh/react-three-game/blob/main/docs/PREFABS.md).
