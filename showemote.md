From Copilot:

`showemote` takes **three parameters**: the emote, the person to show it over, and how long to display it. That’s the order in the `macro definition`.

For the blank line in `NewStarterRoom.asm`, for example:

```asm
showemote EMOTE_SHOCK, PLAYER, 15
```

Available emotes include `EMOTE_SHOCK`, `EMOTE_QUESTION`, `EMOTE_HAPPY`, `EMOTE_SAD`, `EMOTE_HEART`, `EMOTE_BOLT`, `EMOTE_SLEEP`, and `EMOTE_FISH` (`constants`). For the person, use `PLAYER` or an object constant such as `ELMSLAB_ELM`.