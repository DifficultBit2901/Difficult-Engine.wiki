# Introduction
Difficult Engine allows you to add custom achievements without using source code. Doing so requires the use of lua and some manual editing of json files (since I haven't added an editor yet).
# Achievements json
First navigate to `mods/YOUR MOD/data/` and add a file named `achievements.json`.
The file itself has a structure like this:

```
{
    "achievements": [
        {
            "name": "Achievement Name,
            "description": "Achievement Description",
            "tag": "achievement_tag",
            "hidden": false
        },
        {
            "name": "Different Name,
            "description": "Also a description",
            "tag": "different_tag",
            "hidden": true
        }
    ]
}
```
The name is the displayed name inside the achievement menu and when you unlock it. <br />
The description is also displayed there and should contain hints for how to unlock it. <br />
The tag is what's used to identify the achievement and distinguish it from others. It should contain some text unique to your mod. <br />
Hidden decides whether the achievement should show up in the menu before unlocking it. It will only appear after unlocking when this is set to true.

# Achievement icon
Achievements in Psych Engine have an icon that is displayed while unlocking it and in the achievement menu after it has been unlocked.
To add one to your achievement you need to go to `mods/YOUR MOD/images/achievements/` and add a png file. The name of the file needs to be the same as your achievement's tag.
The image should be around 150x140 in size.

# Unlocking the achievement
To unlock the achievement you need to use **grantAchievement(achievement_tag)** in a lua file. To prevent the song from starting/ending while unlocking you should `return Function_Stop`. To prevent the game from freezing when the achievement is already unlocked you should use **isAchievementUnlocked(achievement_tag)** to check whether it's already unlocked or not.