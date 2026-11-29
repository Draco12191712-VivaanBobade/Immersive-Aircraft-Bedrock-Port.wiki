# FAQ & Troubleshooting

## Questions

**Do I need experiments turned on?**
Nope! Just activate both packs (behavior & resource) in your world.

**What version of Minecraft do I need?**
**1.26.60 or newer.** The autopilot's biome search uses Script API 2.11.0, which only came out in 1.26.60, so on older versions the scripts wont load at all.

**Does it work on mobile? Consoles? Realms? Servers?**
Yes to all of them! On touch you fly with the joystick & by looking around, & you tap to fire. See [[Controls]].

**Where are the settings?**
Your own settings are in the [[Aircraft Settings Item]]. The world settings are in **Settings > Behavior Packs > Immersive Aircraft > gear icon**, or in the Aircraft Settings item if you're an operator. See [[World Settings]]. The shiny metal & 3D items are in the resource pack settings instead, see [[Resource Pack Settings]].

**I lost my Aircraft Settings item!**
Grab another from the Creative inventory (**Equipment** > **Aircraft**), or run `/give @s ia:aircraft_settings`.

**How do I get my aircraft back as an item?**
Sneak + hit it & press **Pick up aircraft**. It keeps its cargo & upgrades inside. See [[Aircraft Panel]].

**Can other players steal my aircraft?**
Not if you lock it! Sneak + hit it & press **Lock**. Then only you can board, open, change or pick it up. See [[Aerial Combat]].

**How do I repair it?**
Use (tap) the damaged aircraft. Each click fixes 2.5% & costs a little hunger. More on the [[Fuel & Engines]] page.

## Flying problems

**My plane won't take off!**
Check that there's fuel in the boiler, then hold the stick forward on open ground. Planes need a runway, so give them some room. Looking slightly up helps.

**My plane suddenly dived!**
Either you cut the throttle to 0% in the air (just throttle back up to recover), or you ran out of fuel. See [[Crashes & Wreckage]]. You can turn nosedives off in [[World Settings]].

**The engine stopped mid-air.**
You're out of fuel. Check the fuel time on the [[Aircraft Panel]]. If it's a Gyrodyne, you're out of food!

**The airship keeps flying when I let go of the stick.**
That's the cruise throttle, it's on purpose! Pull back to bring it down to 0%. You can turn it off in [[World Settings]].

**The autopilot can't find a structure.**
Structures are found in loaded chunks, so fly closer (or toward where you think it is) & try again. Biomes are found from the world seed, so those work even in places nobody has explored. See [[Autopilot]].

## Weapons

**My weapon won't fire.**
Check that there's ammo in the cargo (gunpowder, arrows, TNT...) & that you're in the seat that controls that weapon. Also check **Weapons to fire** in the [[Aircraft Settings Item]], you might have only one weapon picked. See [[Weapons]].

**My weapons shoot by themselves!**
That's auto-fire, it shoots at monsters in your sights. You can turn it off in [[World Settings]].

**My weapons dont hurt other players.**
Turn on **Aerial battles** in [[World Settings]]. (It's on by default, so someone probably turned it off!)

## Other stuff

**It says there's not enough space when I place it.**
The message names the block that's in the way & its coordinates. Move it or pick a more open spot.

**I can't board while sneaking.**
That's on purpose! Sneaking next to an empty aircraft switches boarding off so you can open the inventory. Stop sneaking to get in.

**How do I open the inventory?**
Press your inventory key while seated, or sneak next to the aircraft & press Use (**Open** on mobile). See [[Inventory & Slots]].

**I broke my aircraft by accident!**
In Creative, one hit breaks it, same as Java. Use sneak + hit to open the panel instead. You also get the aircraft item back with its upgrades saved inside it.

**A mob got into my aircraft.**
Use **Kick out passengers** in the [[Aircraft Panel]]. You can also turn off **Mobs can board aircraft** in [[World Settings]].

**My banner shows the wrong pattern.**
Banners only show their base color, sadly Bedrock doesnt let add-ons read banner patterns. See [[Differences from Java]].

## Troubleshooting

**I'm still seeing stuff from an older version** (old messages, bugs I already fixed).
Minecraft is running the old copy. Delete both Immersive Aircraft packs in **Settings > Storage** & import the new file. One way to check is the repair message: it should say "51% repaired!", not "51%% repaired!".

**The add-on does nothing at all.**
Make sure both packs are active in the world, & that you're on Minecraft 1.26.60 or newer.

**My camera or controls are stuck after flying.**
Run `/ia:recover`. See [[Commands & Scoreboards]].

**Players look weird with other add-ons while flying.**
Leave **Tilt with the aircraft** off (it's off by default). See [[Flight Camera]].

**Surfaces look flat or broken with Vibrant Visuals.**
Set **Surface detail** back to **Normal maps** in the [[Resource Pack Settings]].

## Found a bug?
Please report it on [GitHub](https://github.com/Draco12191712-VivaanBobade/Immersive-Aircraft-Bedrock-Port/issues), not to the original mod! Turn on **Settings > Creator > Content Log GUI** & send me any red lines, it helps alot.
