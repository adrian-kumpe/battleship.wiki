```mermaid
---
title: Simplified Class Diagram for Game Scene
---
classDiagram
direction RL
class KeyboardInput
class VoiceInput
namespace Game{
    class Game_Game["Game"]
    class Game_InputLogic["InputLogic"]
    class Game_KeyboardInputLogic["KeyboardInputLogic"]
    class Game_VoiceInputLogic["VoiceInputLogic"]
}
<<Abstract>> KeyboardInput
<<Abstract>> VoiceInput
Game_KeyboardInputLogic --|> KeyboardInput
Game_VoiceInputLogic --|> VoiceInput
Game_Game --> "1" Game_InputLogic : has
Game_KeyboardInputLogic "1" <-- Game_InputLogic : registers & calls extensions
Game_KeyboardInputLogic --> Game_InputLogic : calls
Game_VoiceInputLogic "1" <-- Game_InputLogic : registers & calls extensions
Game_VoiceInputLogic --> Game_InputLogic : calls
note for KeyboardInput "basic implementation of keyboard input modality"
note for VoiceInput "basic implementation of voice input modality"
note for Game_Game "Phaser scene 'Game'"
note for Game_InputLogic "implements logic for 'Game' scene"
note for Game_KeyboardInputLogic "maps keyboard input to InputLogic methods\n& extends those methods"
note for Game_VoiceInputLogic "maps voice input to InputLogic methods\n& extends those methods"

```



```mermaid
---
title: Animal example
---
classDiagram
direction RL
class InputLogicBase~IInputLogicExtension~{
    <<Abstract>>
    +registerExtension()
}
class KeyboardInput{
    <<Abstract>>
    #arrowKeyAction()
}
class Scene
namespace GameSetup{
    class GameSetup_InputLogic["InputLogic"]{
        +selectedCoord
        +selectCoord()
    }
    class GameSetup_IInputLogicExtension["IInputLogicExtension"]{
        <<Interface>>
        +selectCoordExt()
    }
    class GameSetup_KeyboardInputLogic["KeyboardInputLogic"]{
        +selectCoordExt()
        -arrowKeyAction()
    }
    class GameSetup_GameSetup["GameSetup"]
}
InputLogicBase~GameSetup_IInputLogicExtension~ <|-- GameSetup_InputLogic
KeyboardInput <|-- GameSetup_KeyboardInputLogic
GameSetup_IInputLogicExtension <|-- GameSetup_KeyboardInputLogic : implements
GameSetup_InputLogic .. GameSetup_IInputLogicExtension : completes methods
GameSetup_GameSetup --> "1" GameSetup_InputLogic
GameSetup_GameSetup --> "1" GameSetup_KeyboardInputLogic
GameSetup_InputLogic --> "1" GameSetup_KeyboardInputLogic : registerExtension()\n calls ext methods
GameSetup_InputLogic <.. GameSetup_KeyboardInputLogic : calls methods
GameSetup_GameSetup --|> Scene
```