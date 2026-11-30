From Copilot:

`coord_event` is an assembler macro for a map tile trigger—not a script command or a function that takes runtime arguments. Its parameters, in order, are:

```asm
coord_event x, y, scene_id, script_label
```

For example, in `ElmsLab.asm`:

```asm
coord_event 4, 6, SCENE_ELMSLAB_CANT_LEAVE, LabTryToLeaveScript
```

- **`x`, `y`** — the tile coordinates on the map.
- **`scene_id`** — the scene in which this trigger is active. Usually use a scene constant declared by the map’s `scene_script` entries. You can use `SCENE_ALWAYS` (`-1`) to make it active in every scene.
- **`script_label`** — the label of the script to run when the player steps onto that tile.

The macro writes those values into the map’s event data as a scene byte, Y byte, X byte, and script pointer; see `the macro definition`. At runtime, the game checks the player’s current tile and scene, then runs the matching script (`coordinate check`, `script call`).

The script does **not** receive extra parameters from `coord_event`; put any needed logic inside the script itself.