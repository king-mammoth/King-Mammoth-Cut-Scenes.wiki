## King Mammoth Cut Scenes Mod Configuration
The King Mammoth Cut Scenes mod configuration file is located in `config/KingMammothCutScenes/kingmammothcutscenes.cfg`. It is a config file which contains multiple options that you can use to configure the settings for the video player. When newly generated, it should look like this:
```
# Configuration file

internal {
    I:playedvideo=-1
}

settings {
    B:exitOnClose=false
    B:focusOnScreen=true
    B:followMinecraftScreenDrag=true
    B:followMinecraftScreenSize=true
    B:play-once-only=true
    B:showSkipButton=true
    D:transperency=1
}
```
You will notice that there are two sections. `internal` and `settings`. You may touch any settings in the `settings` section, but please do not edit settings in the `internal` section, because it may cause the mod to crash or error if the value isn't properly asigned. Currently, the values that are in `settings` are:

**`B:exitOnClose=false`** : (True/False) Determines whether the window of the video player should close if the user presses the close button on the window. 

**`B:focusOnScreen=true`** : (True/False) Determines whether the window of the video player should *always* be focused even if the main Minecraft window is in focus.

**`B:followMinecraftScreenDrag=true`** : (True/False) Determines whether the window coordinates of the video player should follow the screen of Minecraft.

**`B:followMinecraftScreenSize=true`** : (True/False) Determines whether the window size of the video player should follow the screen size of Minecraft.

**`B:play-once-only=true`** : (True/False) Determines whether the cut-scene should be only played once to the user.

**`B:showSkipButton=true`** : (True/False) Determines whether the skip button should be shown in the video. The skip button is a button which is shown whenever the player finishes the current task. (Loading into a World, Splash Screen, etc)

**`D:transperency=1`** : (0 ≤ X ≤ 1 : X instanceof **Float**.class) Determines the transperency of the video screen if it shows up. (Note, if you set the transperency to 0, the video screen will not be shown at all, however the video itself will still be playing -- just not being seen) 