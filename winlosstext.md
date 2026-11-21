From Copilot:

`winlosstext` stores the two dialogue pointers for the next trainer battle:

```asm
winlosstext TrainerBeatenText, TrainerLossText
loadtrainer ...
startbattle
```

The macro writes the pointers, and the battle engine selects the win or loss text after the battle. You can use `0` for the loss pointer when you don’t want custom loss dialogue; many trainers do, e.g. `CeladonCafe.asm`.

For a **normal overworld trainer battle**, include `winlosstext` before `startbattle` so the result dialogue is set for that battle. It’s not part of the trainer’s data itself. It’s **not needed for wild Pokémon battles**, which don’t use trainer win/loss dialogue. So, it’s not mandatory for every battle—but it’s the expected setup for trainer battles that show the usual post-battle text.

In Lyra's battle in Elm's Lab example, it’s set before the trainer is loaded and the battle begins in `ElmsLab.asm`. The macro is defined in `events.asm`, and the battle engine reads those pointers in `core.asm`.