From Copilot:

`loadwildmon` queues a fixed wild Pokémon encounter for the following `startbattle`.

It supports two argument forms:

```asm
loadwildmon SPECIES, LEVEL
loadwildmon SPECIES, FORM, LEVEL
```

Examples:

```asm
loadwildmon SUDOWOODO, 20
loadwildmon GYARADOS, GYARADOS_RED_FORM, 35
```

- **Species**: Pokémon constant such as `SUDOWOODO`, `MEWTWO`, or `GYARADOS`.
- **Form**: Optional form constant such as `ALOLAN_FORM`, `GALARIAN_FORM`, `HISUIAN_FORM`, or a species-specific form such as `GYARADOS_RED_FORM`.
- **Level**: Numeric level or a level expression.

The macro is defined in `macros/scripts/events.asm`. If no form is supplied, it uses `PLAIN_FORM`. It encodes the command and species/form/level into the scripted battle data.

At runtime, `engine/overworld/scripting.asm` reads those values into:

- `wTempWildMonSpecies`
- `wWildMonForm`
- `wCurPartyLevel`

It must be followed by `startbattle`:

```asm
loadwildmon SUDOWOODO, 20
startbattle
```

You can also set `VAR_BATTLETYPE` beforehand for special behavior, such as a trap encounter or guaranteed capture attempt.