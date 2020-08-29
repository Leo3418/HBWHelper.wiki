This section gives information regarding this mod's configuration, including
how to change this mod's settings and the meaning of each option.

## Opening the Settings Screen

1. Open the mod options screen of Minecraft Forge:

  - If you are in the main menu with the Minecraft logo, click on the "Mods"
    button.  **Note**: on Minecraft 1.14.4 and above, this is the **only** way
    to open the mod options screen.

  - **For Minecraft 1.8.9, 1.9.x, 1.10.x, 1.11.x and 1.12.x only**: If you are
    in the game, open the game menu (usually by pressing the `ESC` key), then
    click on the "Mod Options" button.

2. Select "HBW Helper" in the widget on the left side.

3. Click on the "Config" button below the widget.

Depending on the Minecraft version you are using, the look of mod settings
screen varies.  On Minecraft 1.14.4 and above, it looks like this:

![HBW Helper Settings screen on Minecraft 1.14.4 and
above](https://user-images.githubusercontent.com/14175175/91644850-dac72e00-e9f4-11ea-8f87-4b27f8bf5633.png)

On Minecraft 1.12.2 and below, it looks like this:

![HBW Helper Settings screen on Minecraft 1.12.2 and
below](https://user-images.githubusercontent.com/14175175/46024186-16d01680-c09b-11e8-9d63-b3646384ac44.png)

Those two different screens provide the same set of core functionalities on
changing this mod's settings.

## Options

### Show resource generation times

This option controls whether [diamond and emerald generation
times](https://github.com/Leo3418/HBWHelper/wiki/Diamond-and-Emerald-Generation-Time)
are shown on the [Heads-Up Display
(HUD)](https://minecraft.gamepedia.com/Heads-up_display).

### Show team upgrades

This option controls whether information regarding [resource generation speed
on your base
island](https://github.com/Leo3418/HBWHelper/wiki/Resource-Generation-Speed),
[traps](https://github.com/Leo3418/HBWHelper/wiki/Trap-Queue), and [other team
upgrades](https://github.com/Leo3418/HBWHelper/wiki/Team-Upgrades) are shown on
the HUD.

### Show armor information

This option controls whether [armor
information](https://github.com/Leo3418/HBWHelper/wiki/Armor-Information) is
shown on the HUD.

### Show status effects on HUD

This option controls whether [status effects
information](https://github.com/Leo3418/HBWHelper/wiki/Status-Effects) is shown
on the HUD.

### Always show status effects

This option controls whether status effects information is shown on the HUD
when you are not playing Bed Wars.  Enabling this option would allow you to use
this mod as a status effect HUD mod.  If the "Show status effects on HUD"
option is disabled, even if you enable this option, the status effects
information will not be shown.

| "Show status effects on HUD" | "Always show status effects" | Status effects are shown when in Bed Wars | Status effects are shown when not in Bed Wars |
| :---: | :---: | :---: | :---: |
| :x: Disabled | :x: Disabled | :x: False | :x: False |
| :x: Disabled | :heavy_check_mark: Enabled | :x: False | :x: False |
| :heavy_check_mark: Enabled | :x: Disabled | :heavy_check_mark: True | :x: False |
| :heavy_check_mark: Enabled | :heavy_check_mark: Enabled | :heavy_check_mark: True | :heavy_check_mark: True |

### Position of HUD

"Horizontal position of HUD" and "Vertical position of HUD" allow you to adjust
the location of this mod's user interface on the HUD.

![Measurement of position](https://user-images.githubusercontent.com/14175175/46026422-27cf5680-c0a0-11e8-86a2-6fc8a20ccf8d.png)

### Current Dream mode

This option lets you choose the current Dream mode game on Hypixel, so you may
join a Dream mode game from the [Bed Wars Quick Join
menu](https://github.com/Leo3418/HBWHelper/wiki/Bed-Wars-Quick-Join).

![Effect of this option](https://user-images.githubusercontent.com/14175175/42121765-dc8a6402-7c67-11e8-9ccf-cbcceb87c128.png)

Keep clicking on the button for this option in the settings page to cycle
through the list of Dream mode games until the name of the current game is
shown.

## Mod Settings on Minecraft 1.14.4/Above and Pre-1.14.4 Versions are Separate

If you have installed HBW Helper on a version of Minecraft older than 1.14.4,
and you upgrade to 1.14.4 or above, your original settings for this mod will
not be applied, although they are preserved and will still be applied if you go
back to the old Minecraft version.

If you have installed HBW Helper on Minecraft 1.14.4 or above, and you
downgrade to a version of Minecraft older than 1.14.4, your original settings
for this mod will not be applied either, although they are preserved and will
still be applied if you go back to 1.14.4 too.

This is because Minecraft Forge has changed the format of configuration files
as of Minecraft 1.13. The new format and the old one are not compatible.
