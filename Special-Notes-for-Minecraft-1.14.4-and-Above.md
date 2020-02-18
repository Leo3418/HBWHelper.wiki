With version 1.1.0 release of HBW Helper came this mod's support for Minecraft
1.14.4. While this version was being worked on, Minecraft Forge, the platform
many Minecraft mods (including HBW Helper) are built on, did not fully support
Minecraft clients newer than 1.12.2, which made the the 1.14.4 variant of this
mod a little bit special. Since version 1.1.2, this mod supports Minecraft
1.15.x, which is similar to 1.14.4 from the perspective of Forge. This wiki
page will explain some things that are worth noticing before you install this
mod on Minecraft 1.14.4 or any newer version of the game.

## No Settings Screen on Minecraft 1.14.4 and Higher
If you have installed HBW Helper on an older version of Minecraft, you might
have used this mod's settings screen to adjust some options, such as choosing
the current Dream mode game on Hypixel. Unfortunately, the equivalent settings
screen cannot be shipped on Minecraft 1.14.4 and higher versions.

In 1.13 and 1.14, Mojang has made a lot of changes to Minecraft, rendered many
existing components in Forge, including the framework that allowed mods to have
a dedicated settings screen, incompatible with those new Minecraft versions.
The Minecraft Forge development team had to rebuild them, but they had to
remove the old unworkable parts before they complete the work. The developers'
time might be limited, so they might had to prioritize the most important
components, like mod loading, and put off updates of relatively-trivial
modules, such as the framework for mod settings screen.

~~I believe the plan of bringing the framework back to Forge is still active;
it is just a matter of time, depending on when Forge developers finish off the
more important jobs. Therefore, instead of thinking that the mod settings
screen framework is completely deprecated and building a new one by myself
solely for this mod, which can be time-consuming, it is wiser to wait for the
new framework.~~

As Minecraft Forge team
[announced](https://www.minecraftforge.net/forum/topic/79304-112114-and-lts-system/)
their ambitious LTS supporting plan and pushed forward to work on 1.15.x on the
New Year's Day of 2020, and I have not noticed the reintroduction of mod
settings screen framework in newer Forge versions, I do not think Forge
developers would still care about bringing it back any more. They have been
claiming those latest versions of Forge that do not have the framework as
"recommended" for some months. I have been considering about implementing a
settings GUI from scratch by myself, but this will take some time.

However, you, as a user, still need a way to change this mod's options in game.
So, I have decided to create a
[command](https://github.com/Leo3418/HBWHelper/wiki/Mod-Configuration#on-minecraft-1144-using-the-settings-command)
for doing that as a temporary solution.
A command is less intuitive and harder to use than a settings screen; however,
I think this is not a significant issue for the following reasons:
- The settings screen is, and will be, still available on Minecraft 1.12.2 and
  older versions. If you don't like the command, you can just stay on a old
  Minecraft version, like 1.8.9.
- HBW Helper does not have a lot of options, so the command is not very
  complicated.
- As mentioned above, the command is just a *temporary* solution. Once Forge
  brings the settings screen framework back, this mod will start using it. It
  is like a road work: the alternative path might be bumpy, but once the work
  is complete, you no longer need to worry about it.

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

If you have ever thought about configuring this mod on an older Minecraft
version with the settings screen first and then moving to 1.14.4 or above to
avoid using the settings command mentioned in the "no settings screen" section,
then unfortunately, this will not work because this mod's settings on
1.14.4/above and pre-1.14.4 versions are separate.

## No Support Planned for Minecraft 1.13.2, 1.14.2, 1.14.3
Although HBW Helper strives to support all Minecraft client versions that are
supported by Hypixel, because Minecraft Forge seemed to stop supporting
Minecraft 1.13.2, 1.14.2, and 1.14.3 without any stable release for each of
them, this mod does not, and will not, support them either.

As mentioned in the "no settings screen" section, Forge for the latest
Minecraft versions is still work-in-progress. Most components that existed in
Forge for Minecraft 1.12.2 but are absent in 1.14.4 were not in 1.13.2, 1.14.2,
and 1.14.3, either. Before the Minecraft Forge development team announced the
LTS supporting plan, when they move on to a new Minecraft release, they
immediately stop updating Forge for the previous Minecraft version they had
been supporting. So, the removed components will never be added back to Forge
for Minecraft 1.13.2, 1.14.2, and 1.14.3. If HBW Helper were to support those
Minecraft versions, then the settings command, the solution for the absent mod
settings screen framework, would probably have been a permanent thing rather
than a temporary workaround.

Considering that this mod can support multiple Minecraft versions with a single
JAR file (e.g. 1.11 through 1.12.2), you might ask why Minecraft 1.14.2 and
1.14.3 cannot be supported by the JAR file for 1.14.4. The answer is, Forge has
made some incompatible changes for 1.14.4, so this mod's source code for 1.14.4
must be modified to support 1.14.2 and 1.14.3. One extra thing: for similar
reason, this mod supports 1.8.9 while it does not support other 1.8.x releases.

## Support for Minecraft 1.8.9, 1.9.x, 1.10.x, 1.11.x, and 1.12.x Will Maintain
One of this mod's main goals is to support as many Minecraft client versions as
possible, not to support the latest versions or the popular versions only.
While HBW Helper comes to 1.14.4 and newer releases, all Minecraft versions on
which this mod has been already available will still be supported.

The only case where support for an old Minecraft version will certainly be
dropped is when Hypixel stops supporting that version. It is unlikely, but
still somewhat possible, that I will drop support for unpopular old Minecraft
versions when too many versions are concurrently supported. I will try my best
to avoid this, but please understand that I have many other things to do in my
life, and supporting more Minecraft versions usually requires more time and
effort.
