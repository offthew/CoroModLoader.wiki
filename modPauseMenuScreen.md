# Table of Contents
* [modApi.pauseMenu:addPauseButton](#modApiAddPauseButon)

## `modApi.pauseMenu:addPauseButton`

| Argument name | Type | Description | Require |
|---------------|------|-------------| ------- |
| `id` | string | Name of your pauseButton (must be unique) | ✔️ |
| `requirePath` | string | Path of the file the button will load **Example: `resource.mods.myMod.myMenu`** | ✔️ |
| `image` | string | Path of the image your button will use. **Default is `"mods/modLoader/img/pauseButtonBasic.png"`** | ❌ |

Add a new button to the pauseMenu, when button is clicked it'll require the file in `requirePath`.

Example:
```lua
modApi.pauseMenu:addPauseButton("MyButton","resource.mods.myMod.myMenu")
```
