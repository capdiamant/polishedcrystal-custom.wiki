Reference file: MrPokemonsHouse.asm

There is a line in that script as following:

`object_event  4,  4, SPRITE_BOOK_PAPER_POKEDEX, SPRITEMOVEDATA_STANDING_LEFT, 0, 0, -1, PAL_NPC_RED, OBJECTTYPE_SCRIPT, 0, ObjectEvent, EVENT_GOT_POKEDEX_FROM_OAK`

This displays the Pokedex sprite on overworld. But if you look at the sprite `book_paper_pokedex.png`, there's actually 3 images there (book, paper and pokedex). The the question is, how does the game determine which one of the 3 to display?

Copilot explanation:

The line doesn’t choose the artwork by name. `SPRITEMOVEDATA_STANDING_LEFT` sets the object’s facing to left, and the sprite renderer uses that facing to pick tiles from the shared sheet.

For this event, left-facing uses tile offsets `$08`–`$0b`, which are the third 16×16 image in the sheet. Right-facing reuses that same image flipped horizontally. So here it displays the third variant, the Pokédex. The other variants are used for the other facings.

You can see the facing set in `map_objects.asm`, the tile offsets in `facings.asm`, and the shared sprite registration in `sprites.asm`. `EVENT_GOT_POKEDEX_FROM_OAK` controls whether this object is present, not which variant it displays.