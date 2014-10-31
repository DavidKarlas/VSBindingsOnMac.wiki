First

To do this I installed Karabiner and set following configuration:
![image](https://cloud.githubusercontent.com/assets/774791/4858671/6a966512-60e1-11e4-8829-33568d0cc579.png)

| Karabinder setting     | What it does   |
| ---------------------- |:--------------:|
| Command_L to Control_L | self explained |
| Command_R to Option_R  | self explained, I enable this so I can use Command_R(right of space) as AltGr for Slovenian keyboard special chars |
| Control_L to Fn        | self explained |
| Fn to Command_L        | self explained |
| Both Fn F1-F12         | Under this two option you have to check all settings so it works as expected with new Fn(ex-Ctrl) |
| David Internal         | See section below |

## David Internal

This Karabinder command is defined inside my [private.xml](https://pqrs.org/osx/karabiner/xml.html.en) which has commands which are not part of Karabinder(hence name private.xml) this has following functionalities:
* Alt(ex-Cmd)+Tab and Alt(ex-Cmd)+Shift+Tab is used to selecting running applications(same as Windows Alt+Tab).
* Pressing only WindowsKey(ex-Alt) invokes F18 key which I use to bind "Show Launchpad". This is same like Windows 8 Start screen, where I can start application by clicking icons or just type "Term" for Terminal or any other application.


```xml
<?xml version="1.0"?>
<root>
    <item>
        <name>David Internal</name>
        <identifier>private.command_david_internal</identifier>
        
        <autogen>
            __KeyToKey__
            KeyCode::TAB, MODIFIERFLAG_EITHER_LEFT_OR_RIGHT_COMMAND,
            KeyCode::TAB, MODIFIERFLAG_EITHER_LEFT_OR_RIGHT_CONTROL,
        </autogen>
        <autogen>
            __KeyToKey__
            KeyCode::TAB, MODIFIERFLAG_EITHER_LEFT_OR_RIGHT_CONTROL,
            KeyCode::TAB, MODIFIERFLAG_EITHER_LEFT_OR_RIGHT_COMMAND,
        </autogen>
        <autogen>__KeyToKey__ KeyCode::SHIFT_L, KeyCode::VK_LAZY_SHIFT_L</autogen>
        <autogen>__KeyToKey__ KeyCode::SHIFT_R, KeyCode::VK_LAZY_SHIFT_R</autogen>
        <autogen>
            __KeyOverlaidModifier__
            <!-- from -->
            KeyCode::OPTION_L,
            <!-- to -->
            KeyCode::OPTION_L,
            <!-- alone -->
            KeyCode::F18,
        </autogen>
    </item>
</root>
```