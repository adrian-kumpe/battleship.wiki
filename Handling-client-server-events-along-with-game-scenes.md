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

```mermaid
---
title: Changing scenes along client/server events
---
sequenceDiagram
    participant c1 as player 1
    participant s as server
    participant c2 as player 2
    participant a as alexa (any)
    c1 ->> s: createRoom
    c2 ->> s: joinRoom
    c1 ->> s: gameReady
    c2 ->> s: gameReady
    par
        s ->> c1: gameStart
    and
        s ->> c2: gameStart
    end
    Note over a: roomId required
    loop player move
        alt player attacks
            c1 ->> s: attack
        else
            c2 ->> s: attack
        else
            activate a
            a ->> s: alexaAttack
            deactivate a
        end
        par
        s ->> c1: attack
        and
        s ->> c2: attack
        end
    end
    par
        s ->> c1: gameOver
    and
        s ->> c2: gameOver
    end
```