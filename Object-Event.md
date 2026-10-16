Using CopycatsHouse2F.asm as example.


Explaining `object_event` by Copilot:

This line uses the map macro `object_event`, which defines one visible, interactable object. Its arguments are:

```z80-asm
object_event  6, 4, SPRITE_MON_ICON, SPRITEMOVEDATA_POKEMON, 0, DODRIO, -1, PAL_MON_BROWN, OBJECTTYPE_SCRIPT, NO_FORM, CopycatsDodrioScript, -1
```

1. `6` — X coordinate on the map, in tiles.
2. `4` — Y coordinate on the map, in tiles. The macro adds an internal offset when storing the coordinates.
3. `SPRITE_MON_ICON` — Display this object using Pokémon icon graphics.
4. `SPRITEMOVEDATA_POKEMON` — Use the movement behavior intended for Pokémon objects.
5. `0` — Part of the packed Pokémon species value for this icon, not a movement radius here.
6. `DODRIO` — The Pokémon species to display. In this special case, arguments 5 and 6 are packed together by the macro.
7. `-1` — No time-of-day restriction; the object can appear at any time.
8. `PAL_MON_BROWN` — Use the brown Pokémon palette.
9. `OBJECTTYPE_SCRIPT` — Interacting with the object runs a script.
10. `NO_FORM` — Use Dodrio’s default form.
11. `CopycatsDodrioScript` — The script to run when interacted with. In this map, it displays Dodrio’s text and plays its cry.
12. `-1` — No event flag is associated with this object, so an event flag won’t hide or show it.

The argument order and Pokémon-specific packing are defined in `maps.asm:102-130`. `DODRIO` is species constant 55, and `NO_FORM` is 0, as shown in `pokemon_constants.asm:345`.

So, in plain language: **place a Dodrio icon at map tile `(6, 4)`; use Pokémon movement and a brown palette; when the player interacts with it, run `CopycatsDodrioScript`.**

.


***

For Clefairy object,

```z80-asm
object_event  6,  1, SPRITE_MON_ICON, SPRITEMOVEDATA_STILL, 0, CLEFAIRY, -1, PAL_MON_PINK, OBJECTTYPE_SCRIPT, NO_FORM, CopycatsHouse2FDollScript, EVENT_COPYCATS_HOUSE_2F_DOLL
```

The last parameter there, `EVENT_COPYCATS_HOUSE_2F_DOLL` — Controls whether the object is visible. This flag starts set, which hides the doll; when the lost item is returned, the script clears it, making the doll appear again.

.


***

### Bare minimum requirement for placing an object

To show Dodrio without running a script when the player interacts with it, use `OBJECTTYPE_DONOTHING` and replace the script pointer with `0`. To keep it stationary, change its movement to `SPRITEMOVEDATA_STILL`:

```z80-asm
object_event  6,  4, SPRITE_MON_ICON, SPRITEMOVEDATA_STILL, 0, DODRIO, -1, PAL_MON_BROWN, OBJECTTYPE_DONOTHING, NO_FORM, 0, -1
```

The object remains visible, but interacting with it does nothing. `OBJECTTYPE_DONOTHING` dispatches to the no-op handler, so the pointer isn’t used; the macro still needs that argument slot. If you want to keep Dodrio’s current movement behavior, leave `SPRITEMOVEDATA_POKEMON` instead of changing it to `SPRITEMOVEDATA_STILL`. These behaviors are defined in `events.asm:586` and `maps.asm:102`.

***


## Non-Pokemon Objects

Reference: MrPokemonsHouse.asm

The `object_event` macro’s argument order is defined in `maps.asm:102`. For this line:

```asm
object_event 4, 4, SPRITE_BOOK_PAPER_POKEDEX, SPRITEMOVEDATA_STANDING_LEFT, 0, 0, -1, PAL_NPC_RED, OBJECTTYPE_SCRIPT, 0, ObjectEvent, EVENT_GOT_POKEDEX_FROM_OAK
```

1. `4` — X coordinate (column).
2. `4` — Y coordinate (row). The macro stores both coordinates with an internal `+4` offset.
3. `SPRITE_BOOK_PAPER_POKEDEX` — which sprite graphic to use.
4. `SPRITEMOVEDATA_STANDING_LEFT` — movement/facing: stationary, facing left. In this case, facing left is Pokedex sprite
5. `0` — Y radius. (movement radius)
6. `0` — X radius. (movement radius)
7. `-1` — time-of-day mask; `-1` means available at all times.
8. `PAL_NPC_RED` — use the red NPC palette.
9. `OBJECTTYPE_SCRIPT` — this object uses a script interaction type.
10. `0` — sight range field; set to zero here.
11. `ObjectEvent` — script pointer. `ObjectEvent` is a no-op script, so examining the object runs no custom behavior.
12. `EVENT_GOT_POKEDEX_FROM_OAK` — event flag controlling visibility. Once this flag is set, the object is hidden.

The specific values and flag are in `MrPokemonsHouse.asm:25`; `ObjectEvent` is defined as an empty script in `header.asm:103`.