# Welcome to the Bussiness Dialog System wiki!
## Bussiness Dialog System - Readme - 2024

## Create C++ Project
![image](https://github.com/vimhe/BusinessDialogueSystem/assets/118166128/cec414ee-1320-47a8-bf4c-d4d506299cfb)

## Install the Plugin
Open Unreal Editor. Click Edit -> Plugins to open the plugin window. Search for Table Dialog System and put a check mark at it.

## Test Example Map
Open Unreal Editor. Open folder (In Unreal Editor folder tab): All\Engine\Plugins\TableDialogSystem\Maps\NewMap Open Launcher Level

## Create New Dialog
### Open Asset BP_DialogConfig. 
![image](https://github.com/vimhe/BusinessDialogueSystem/assets/118166128/e967957e-88a1-460b-9ca3-672fa75d2c31)


### AutoPlayTime ：
Variable AutoPlayTime <= 0 requires clicking to enter the next paragraph,  AutoPlayTime > 0 means the dialogue automatically plays. 
### EventTrigger ：
The variable EventTrigger is true and needs to be triggered by an event to enter the next section.
![image](https://github.com/vimhe/BusinessDialogueSystem/assets/118166128/be25b81a-ec27-4ec7-866d-2d5ce77ca198)

### DialogContentArray
* ChatID: unique id
* ChatName: speaker name
* ChatText:speaker content
* ChatSound: play ChatText sound
* OptionMap: Key is opetion content, Value is ChatID

## Open BP_GameConfig
![image](https://github.com/vimhe/BusinessDialogueSystem/assets/118166128/cc8a991c-3dda-4bbf-9643-3c53628770e5)
Type Writer: typewriter effect

## Open BP_RoleChatConfig
![image](https://github.com/vimhe/BusinessDialogueSystem/assets/118166128/4e2d773b-fd33-4d73-9790-c8a43327a1ba)

* ChatIcon : Speaker image
* ChatSoundEffect: If chatsound is not configured in BP_DialogConfig, you can configure the dialogue sound effect here
* ChatMontage: Speaking Anim
* LeftPos : Speaker image show position

Example of can be found @ Youtube: https://youtu.be/GPz5icxTedU
