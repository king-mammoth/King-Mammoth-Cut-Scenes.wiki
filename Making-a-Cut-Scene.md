## Making Cut Scenes for Minecraft
By default, the mod generates a JSON file (called ExampleScene.json) that gives an example of what a cut scene would look like. The file contents are shown below:

```
{
  "event": [
    "loadworld",
    ""
  ],
  "url": "https://www.youtube.com/watch?v=MmB9b5njVbA",
  "width": -1,
  "height": -1,
  "autoplay": 1,
  "cc_load_policy": 1,
  "controls": 0,
  "disablekb": 1,
  "end": 0,
  "fs": 0,
  "iv_load_policy": 0,
  "loop": 0,
  "modestbranding": 1,
  "rel": 0,
  "start": 0,
  "cc_lang_pref": "",
  "color": "",
  "hl": ""
}
```
All cut scene JSON files should be located in the `config/KingMammothCutScenes` folder.
By default, the mod reads all files in the `config/KingMammothCutScenes` folder which have a **`.json`** extension. If you want to disable certain cut scenes, you should add a **`.disabled`** extension at the end of the file, so it doesn't read the file into the mod. You may only have **1 event for 1 File**. The values you can tweak and change in the file include:

**`event`**: (JSON Array : length == 2) A JSON array with a length of 2, where the first value of the array determines the **event that should be handled**, and the second value of the array determines the **specific item, block, or mob killed** if needed in the event.

- The first value of the array should be a String that contains the event that should be triggered. Event values include the following:
	1) `splashscreen` : Triggered right when the **Forge Splash Screen** is shown.
	2) `createworld` : Triggered when **World Creation** is present.
	3) `loadworld` : Triggered when the player **Loads a World**.
	4) `exitworld` : Triggered when the player **Leaves the World**. 
	5) `obtainitem` : Triggered when the player **Obtains a Specific Item**.
	6) `killmob` : Triggered when the player kills a **Specific Mob**.
	7) `location` : Triggered when the player visits a **Specific Dimension**.
Note: If you have the `loadworld` event in one of your JSON files, the event is only triggered if the world the player is entering **already exists**. Otherwise, during world creation, it follows the `createworld` event.
- The second value of the array should be also a String that contains the specific Entity required for the event to trigger. For example:
	1) If you are using the `obtainitem` class, you would put in the second value the **unlocalized name** of the item or block that would trigger the event.
	2) If you are using the `killmob` class, you would put in the second value the **mob name** of the mob that would trigger the event when killed.
	3) If you are using the `location` class, you would put in the second value the **dimension id** of the dimension that you would want the event to trigger at. The dimension id should be in a String, like "0" for the Overworld, or "-1" for the Nether.
        4) Otherwise, if your event specified isn't 1 of the 3 listed above, leave the second value of the array blank, like "".

**`url`**: (X instanceof **String**.class) A String that contains the URL for a **Youtube Video**. Most Youtube links are supported, but some examples include `https://www.youtube.com/watch?v=MmB9b5njVbA`. The mod loads the videos using **Youtube Links Only**. 

**`width`**: (-1 ≤ X : X instanceof **int**.class) An Integer which contains the **width** for the Video Player. If set to -1, it will default to the width of the Minecraft screen.

**`height`**: (-1 ≤ X : X instanceof **int**.class) An Integer which contains the **height** for the Video Player. If set to -1, it will default to the height of the Minecraft screen.

The rest of the parameters are custom **JQuery Parameters** that are appended to the Youtube URL. You can read about each of these [here](https://developers.google.com/youtube/player_parameters#Parameters) to see what each of the values do. Some parameters that aren't supported are removed because they aren't necessary for the mod.

	
	
