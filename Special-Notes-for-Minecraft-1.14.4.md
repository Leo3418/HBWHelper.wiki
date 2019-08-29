With version 1.1.0 release of HBW Helper comes this mod's support for Minecraft 1.14.4. While this version was being worked on, Minecraft Forge, the platform many Minecraft mods (including HBW Helper) are built on, did not fully support Minecraft clients newer than 1.12.2, which made the the 1.14.4 variant of this mod a little bit special. This wiki page will explain some things that are worth noticing before you install this mod on Minecraft 1.14.4.

## No Settings Screen on Minecraft 1.14.4
If you have installed HBW Helper on an older version of Minecraft, you might have used this mod's settings screen to adjust some options, such as choosing the current Dream mode game on Hypixel. Unfortunately, the equivalent settings screen cannot be shipped on Minecraft 1.14.4.

In 1.13 and 1.14, Mojang has made a lot of changes to Minecraft, rendered many existing components in Forge, including the framework that allowed mods to have a dedicated settings screen, incompatible with those new Minecraft versions. The Minecraft Forge development team had to rebuild them, but they had to remove the old unworkable parts before they complete the work. The developers' time might be limited, so they might had to prioritize the most important components, like mod loading, and put off updates of relatively-trivial modules, such as the framework for mod settings screen.

I believe the plan of bringing the framework back to Forge is still active; it is just a matter of time, depending on when Forge developers finish off the more important jobs. Therefore, instead of thinking that the mod settings screen framework is completely deprecated and building a new one by myself solely for this mod, which can be time-consuming, it is wiser to wait for the new framework.

However, you, as a user, still need a way to change this mod's options in game. So, I have decided to create a command for doing that as a temporary solution. A command is less intuitive and harder to use than a settings screen; however, I think this is not a significant issue for the following reasons:
- The settings screen is, and will be, still available on Minecraft 1.12.2 and older versions. If you don't like the command, you can just stay on a old Minecraft version, like 1.8.9.
- HBW Helper does not have a lot of options, so the command is not very complicated.
- As mentioned above, the command is just a *temporary* solution. Once Forge brings the settings screen framework back, this mod will start using it. It is like a road work: the alternative path might be bumpy, but once the work is complete, you no longer need to worry about it.

## Mod Settings on Minecraft 1.14.4 and Older Versions are Separate
If you have installed HBW Helper on an older version of Minecraft, and you upgrade to 1.14.4, your original settings for this mod will not be applied, although they are preserved and will still be applied if you go back to the old Minecraft version.

If you have installed HBW Helper on Minecraft 1.14.4, and you downgrade to an older version of Minecraft, your original settings for this mod will not be applied either, although they are preserved and will still be applied if you go back to 1.14.4 too.

This is because Minecraft Forge has changed the format of configuration files as of Minecraft 1.13. The new format and the old one are not compatible.

If you have ever thought about configuring this mod on an older Minecraft version with the settings screen first and then moving to 1.14.4 to avoid using the settings command mentioned in the "no settings screen" section, then unfortunately, you cannot do this because this mod's settings on 1.14.4 and older versions are separate.

## No Support Planned for Minecraft 1.13.2, 1.14.2, and 1.14.3
Although HBW Helper strives to support all Minecraft client versions that are supported by Hypixel, because Minecraft Forge seemed to stop supporting Minecraft 1.13.2, 1.14.2, and 1.14.3, this mod does not, and will not, support them either.

As mentioned in the "no settings screen" section, Forge for the latest Minecraft versions is still work-in-progress.

## Support to Minecraft 1.14.4 Might Cease Once a Newer Minecraft Release is Available

## Support for Minecraft 1.8.9, 1.9.x, 1.10.x, 1.11.x, and 1.12.x Will Maintain