**This Wiki has two guides:**
 1. **[How to "pimp" your Mac keyboard](setting-karabinder) with [Karabiner](https://pqrs.org/osx/karabiner/) to be like Windows keyboard**
 2. **[How to install VSBindingsOnMac Add-In](setting-addin) in Xamarin Studio so you can have same keybindings in Xamarin Studio(on Mac) as in Visual Studio.**(report issues in this repository if you find any)

So few months ago I switched to Mac for my daily work and instantly knew I have to find solution for my keyboard/bindings and here are reasons why:
* I almost broke my fingers trying to use Cmd+C and Cmd+V(I should probably learn to use thumb :))
* I didn't want to confuse my muscle memory when switching between Mac and Windows.
* I didn't want to learn all XCode-like keybindings(or whatever is XS default on Mac)... I'm way to addicted to F5.
* I want my most bottom-left key to be Ctrl and not Fn(I use Fn just to adjust sound volume/screen brightness)
* And more minor problems

**First I would like to point out that this is hacky thing that we are doing here(disabling default Mac operating system F1-F12 functionalities). So this keybindings will probably never be merged into Xamarin Studio and this is probably why there is no [Visual Studio keybindings even when user are demanding on UserVoice](https://xamarin.uservoice.com/forums/144858-xamarin-product-suggestions/suggestions/2708557-visual-studio-key-bindings-for-xamarin-studio)** 

So first I tried with Mac built-in Modifiers mapping Cmd with Control and vice versa but that didn't work well:
* Tab switching between applications(Alt+Tab on Windows) was on Ctrl
* I also want copy and paste key modifier to be with most left-down key(Fn on MacBook)
* Inside application tab(Chrome)/file(VS/XS) switching didn't work(Ctrl+Tab on Windows)
* and few other smaller problems that I can't remember now

So I searched for better solution and found [Karabiner](https://pqrs.org/osx/karabiner/). First what I did is map all modifiers keys to be like Windows.
![image](https://cloud.githubusercontent.com/assets/774791/4858616/987b6de8-60e0-11e4-8f15-8b126d79a1d8.png)

This might look like very simplistic mapping but when you setup everything you will see that this actually very good port of keyboard. For example:
* WindowsKey+D displays desktop
* Pressing WindowsKey alone displays LaunchPad(this is like Windows8 StartMenu, where you can mouse click on applications or type "Term"+Enter key to start Terminal or type "Kara"+Enter key to start Karabinder...)
* Alt(ex-Cmd(key next to space))+Tab/Alt+Shift+Tab works as expected to switch between applications
* Control(ex-Fn) works across all programs so you can press Control+T in GoogleChrome for new tab(or any other shortcut) without any additional work
* Control(ex-Fn)+Tab/Control+Shift+Tab you can switch between files in XS or tabs in Chrome[(please vote here for MRU order)](https://code.google.com/p/chromium/issues/detail?id=161960)
* I even setup F3 and Shift+F3 for navigating next/previous find results and F5 to refresh in Chrome
* In Xamarin Studio F5(Start debugging), F6(Build all), F12(Go to definition), Control(ex-Fn)+E+D to format document...

Today I'm very happy with results. I never think about keyboard when switching between Mac and Windows.

There are two problems that I'm aware inside Xamarin Studio which I might solve if there will be enough interest into this solution/AddIn:
* Alt(ex-Cmd) for text block select doesn't work(when you want to select column(s) of text over multiple lines).
* Alt(ex-CmD) + hover over type doesn't display Namespace and Assembly of hovered type.

For both of this problems workaround is simple... Use WindowsKey(ex-Alt).