Changing Phaser Scenes is done in conjunction with events sent between client and server:

```mermaid
---
title: Changing scenes along w/ client/server events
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

Sending events between client and server follows the following pattern:

```mermaid
---
title: Handling client/server events
---
sequenceDiagram
    participant s as server
    participant c1 as player 1
    participant c2 as player 2
    participant a as alexa (any)
    c1 ->> s: createRoom
    c2 ->> s: joinRoom
    c1 -) s: gameReady
    c2 -) s: gameReady
    activate s
    par
        s ->> c1: gameStart
    and
        s ->> c2: gameStart
        deactivate s
    end
    Note over a: roomId required
    loop player move
        alt
            c1 ->> s: attack
            activate s
        else
            c2 ->> s: attack
        else voice input
            activate a
            a ->> s: alexaAttack
            deactivate a
        else gesture recognition
            c1 ->> s: lock
            activate s
            a -x s: alexaAttack
            c1 ->> s: attack
            deactivate s
        end
        par
        s ->> c1: attack
        and
        s ->> c2: attack
        deactivate s
        end
    end
    par
        s ->> c1: gameOver
    and
        s ->> c2: gameOver
    end
```