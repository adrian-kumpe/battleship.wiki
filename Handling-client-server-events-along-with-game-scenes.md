todo

```mermaid
---
title: Changing scenes along client/server events
---
stateDiagram-v2
    direction LR

    [*] --> MainMenu
    MainMenu --> GameSetup: createRoom
    MainMenu --> GameSetup: joinRoom
    state join <<join>>
    GameSetup --> join: gameReady\n(player 1)
    GameSetup --> join: gameReady\n(player 2)
    join --> Game: gameStart
    Game--> GameOver: gameOver
    GameOver--> MainMenu
```

todo