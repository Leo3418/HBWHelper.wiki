This section explains the options in this mod's settings.

## Adjusting the Settings
The way to adjust this mod's settings depends on which Minecraft version you install this mod on.

### On Minecraft 1.14.4: Using the Settings Command
Due to limitations of Minecraft Forge for Minecraft 1.14.4, this mod does not
have a graphical user interface for adjusting the settings. For more details,
click
[here](https://github.com/Leo3418/HBWHelper/wiki/Special-Notes-for-Minecraft-1.14.4-and-Above#no-settings-screen-on-minecraft-1144).

Instead, you have to use the settings command - `/hbwhs` - to change this mod's options.

![Output of the Settings Command](https://user-images.githubusercontent.com/14175175/63939443-e3abb980-ca99-11e9-8699-eb12f3c95d14.png)

#### Usage
- Typing only `/hbwhs` gives you a list of option names and their corresponding
  values.
- Typing `/hbwhs desc` gives you a list of option names and their descriptions.
- Typing `/hbwhs desc [option]` gives you the option's detailed explanation and
  allowed values (replace `[option]` with the proper option name). For example:
  - `/hbwhs desc hudX` can tell you the range of integer values this option
    accepts.
  - `/hbwhs desc currentDreamMode` can tell you what Dream modes are supported
    by this mod.
- Typing `/hbwhs set [option] [new value]` changes an option's value. Spaces
  are allowed in the new value. For example:
  - `/hbwhs set alwaysShowEffects true` will let this mod always show status
    effect information on the HUD.
  - `/hbwhs set currentDreamMode Lucky Blocks` will set the current Dream mode
    to Lucky Blocks.

#### Notes
- When you type in the command, it will show up in red in the message box. This
  is normal for this command.
- All commands, options, or values you type in are case-sensitive, so please
  type carefully. I apologize for the lack of auto-completion for this command,
  but I have not discovered the correct way to implement it for a client-side
  command on Forge for Minecraft 1.14.4.
- When you are using the `/hbwhs set` command, pay attention to the number of
  spaces between the option name and the new value. There should only be 1
  space between them.

### On Older Minecraft Versions: Opening the Settings Page
1. Open the mod options page of Minecraft Forge:
  - If you are in the game, open the game menu (usually by pressing the `ESC`
      key), then click on `Mod Options`.
  - If you are in the main menu with the Minecraft logo, click on `Mods`.
2. Select "HBW Helper" in the widget on the left side.
3. Click on the `Config` button below the widget.

![HBW Helper Settings page](https://user-images.githubusercontent.com/14175175/46024186-16d01680-c09b-11e8-9d63-b3646384ac44.png)

## Options
### `Show resource generation times`
This option controls whether
[diamond and emerald generation time](https://github.com/Leo3418/HBWHelper/wiki/Diamond-and-Emerald-Generation-Time)
is shown on the
[Heads-Up Display (HUD)](https://minecraft.gamepedia.com/Heads-up_display).

### `Show team upgrades`
This option controls whether information regarding
[resource generation speed on your base island](https://github.com/Leo3418/HBWHelper/wiki/Resource-Generation-Speed),
[traps](https://github.com/Leo3418/HBWHelper/wiki/Trap-Queue), and
[other team upgrades](https://github.com/Leo3418/HBWHelper/wiki/Team-Upgrades)
are shown on the HUD.

### `Show armor information`
This option controls whether
[armor information](https://github.com/Leo3418/HBWHelper/wiki/Armor-Information)
is shown on the HUD.

### `Show status effects on HUD`
This option controls whether
[status effects information](https://github.com/Leo3418/HBWHelper/wiki/Status-Effects)
is shown on the HUD.

### `Always show status effects`
This option controls whether status effects information is shown on the HUD when
you are not playing Bed Wars.  
Enabling this option would allow you to use this mod as a status effect HUD mod.  
If the `Show status effects on HUD` option is disabled, even if you enable this
option, the status effects information will not be shown.

| `Show status effects on HUD` | `Always show status effects` | Status effects are shown when in Bed Wars | Status effects are shown when not in Bed Wars |
| :---: | :---: | :---: | :---: |
| Disabled | Disabled | False | False |
| Disabled | Enabled  | False | False |
| Enabled  | Disabled | True  | False |
| Enabled  | Enabled  | True  | True  |

### Position of HUD
`Horizontal position of HUD` and `Vertical position of HUD` allow you to adjust
the location of this mod's user interface on the HUD.

![Measurement of position](https://user-images.githubusercontent.com/14175175/46026422-27cf5680-c0a0-11e8-86a2-6fc8a20ccf8d.png)

### `Current Dream mode`
This option lets you choose the current Dream mode game on Hypixel, so you may
join a Dream mode game from the
[Bed Wars Quick Join menu](https://github.com/Leo3418/HBWHelper/wiki/Bed-Wars-Quick-Join).

![Effect of this option](https://user-images.githubusercontent.com/14175175/42121765-dc8a6402-7c67-11e8-9ccf-cbcceb87c128.png)

Keep clicking on the button for this option in the settings page to cycle
through the list of Dream mode games until the name of the current game is
shown.
