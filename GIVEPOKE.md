`givepoke` assembles a script command that creates a new Pokémon. The macro’s argument layout is in `events.asm` (macros/scripts/events.asm), and the command is parsed by `Script_givepoke` (engine/overworld/scripting.asm).

The usual form is:

```asm
givepoke EEVEE, 20
```

That gives a level-20 Eevee in its plain form, with no held item, a standard Poké Ball, and no extra move. The full form is:

```asm
givepoke SPECIES, FORM, LEVEL, ITEM, BALL, SPECIAL_MOVE
```

You can also supply nickname, OT name, and OT ID for a custom-trainer Pokémon. Those fields customize its identity—not its stats.

**Moves:** The game fills moves from the Pokémon’s level-up moveset, then `givepoke` can add **one** extra “special move.” It puts that move in an empty slot if possible; if all four slots are full, it replaces the first move. See (engine/pokemon/move_mon.asm). The macro does **not** let you specify all four moves directly.