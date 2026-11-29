# Changelog

Every version, newest first!

## 1.5.0, Aerial Combat Update
This is a BIG one! Aircraft can actually fight each other now, getting shot down looks way more dramatic, the autopilot got a complete rewrite, & theres a bunch of new stuff on top of that.

**Read this first!**
- **You need Minecraft 1.26.60 or newer now.** The new autopilot uses Script API 2.11.0, which only exists from 1.26.60, so on older versions the scripts wont load.
- **Aircraft items have new IDs:** `ia:<aircraft>_item` (like `/give @s ia:biplane_item`). Your old aircraft items turn into the new ones as soon as they're in your inventory, & they keep their name & color. Aircraft you already placed are totally fine.

**Aerial combat**
- Aerial battles: weapons hit other players & their aircraft, everyone gets told who shot down who, & the `ia_kills` scoreboard counts it. Turn it off with the new **Aerial battles** world setting
- Lock-on: keep a target in your sights for about a second. Guns fire on their own & lead the target, & missiles chase it
- The rotary cannon turns by itself toward monsters (& other players' aircraft with Aerial battles on)
- Weapons fire properly while flying on every device. On touch you tap to start firing & tap again to stop, or switch to hold-to-fire in the settings
- New **Weapons to fire** menu
- Your own bombs & rockets dont hurt you, your crew or your aircraft anymore
- A cap on how many bullets can fly at once, so big fights dont lag

**Getting shot down, crashing & wreckage**
- Nosedives: run out of fuel in the air & your plane dives straight down & explodes on impact. Cutting the engine to 0% in the air stalls it too, just throttle back up to recover. New **Nosedives** world setting
- Shot-down aircraft blow up in mid-air or go down burning, shed burning chunks on the way & explode on the ground
- Re-entry glow: shot-down aircraft glow hot orange as they fall, with plasma streaming off the bottom like a space capsule
- Some shot-down aircraft break apart in mid-air. New world setting for the chance (0-100%, default 40%)
- Wreckage: big pieces of the actual aircraft plus burning chunks. Metal is bent, twisted & glows red-hot, wood burns & chars black. It cleans itself up after about 2 minutes

**Autopilot (rewritten)**
- Fly to coordinates, a player, a biome (found from the world seed, like `/locate biome`), a structure, your Aircraft Finder's target, or straight ahead
- It takes off by itself, climbs to a safe height, goes over or around hills, trees & builds, & lands. Turn **Land when you get there** off to circle above instead

**Aerobatics**
- 18 moves for planes: rolls, loops, the Immelmann, Split-S, Cuban eight, hammerhead & more, plus knife-edge & inverted flight

**Parachutes**
- The Parachute System gives you an actual parachute you can steer! The HUD shows **EJECT READY** when you can eject

**Ownership**
- Whoever places an aircraft owns it, & owners can lock it
- **Pick up aircraft** turns it back into an item with its cargo & upgrades

**Aircraft Settings item**
- A new item you get the first time you join a world: My settings, Weapons to fire, Aerobatics, EJECT, the Controls guide & World settings for operators
- The Controls guide is redesigned with topics & shows the controls for your device
- Tilting with the aircraft is off by default now (turn it on in My settings) because it can clash with other add-ons

**Visuals**
- 3D items in hand (resource pack setting)
- Vibrant Visuals settings: shiny metal on/off & the surface detail
- New icons for every item I added
- The Biplane shows its banner on the wings like in Java. Using a different banner or dye swaps it & gives you the old one back

**Translations**
- Everything I added is translated into all 29 languages Minecraft has

**Other changes**
- The airship cruise throttle goes from 0% to 100%. Holding back at 0% backs it up slowly
- New `/ia:recover` command (no cheats needed)
- The Creative inventory has 4 groups: Aircraft, Aircraft Weapons, Aircraft Upgrades & Aircraft Parts
- My upgrades show their stats in the tooltip
- The vehicle hearts are hidden while you fly (the Hull gauge shows the health instead)
- The resource pack no longer needs the behavior pack as a dependency, so it works on Realms
- The close button (X) on the aircraft screens is where you can actually see it now

**Fixes**
- Messages showed "%%" instead of "%" (like "51%% repaired!")
- Boarding an airship, cargo airship or warship showed "Throttle: NaN%"
- The airship throttle could go negative
- Using a banner on an aircraft could burn it as fuel
- The "Sneak to get out" hint showed a raw text key
- The controls guide said you could add fuel without sneaking (you need to sneak)

## 1.4.0-beta, Realms Compatibility Update
- Works on Minecraft: Realms & Bedrock Dedicated Servers now!
- Removed the raytracing capability, because Realms doesnt allow it

## 1.3.1, Import Update
- Fixed the extra pack failing to import
- Added raytracing support

## 1.3.0, Arsenal Update
**New weapons**
- 12 new guns: light, medium & heavy machine guns, autocannons, cannons & rocket pods
- Ordnance: heavy bombs, cluster bombs, guided bombs, torpedoes & depth charges
- Heat-seeking & radar-guided missiles
- Countermeasures: flare & smoke dispensers
- Auto-fire

**New upgrades & modules**
- Ammo: armor-piercing, high-explosive & incendiary rounds, extended-range barrels, rapid reload, precision sights & high-capacity magazines
- Utility: autopilot, aircraft finder, searchlight, parachute system, supercharger, external cargo hooks, gunner control stations & the bomb bay module
- Defense: armor plating & reinforced airframe

**New settings**
- Airship cruise throttle, heavy weapons break blocks, wear while flying & repair materials

**Other**
- Aircraft models reworked with mount points for the weapons
- A crafting catalog for every new item
- New `immersive_aircraft:aircraft` tag

## 1.2.0, Flight Camera Update
**New**
- Rider tilt: you pitch & bank with the aircraft, in every seat
- Speed-based FOV, boost kick & light turbulence
- Free look (stick-only steering)
- Kick out passengers from the aircraft panel

**Fixes**
- The Java-style inventory screen works, from the seat or from outside, on desktop & mobile
- Weapons & the telescope work on mobile: any tap fires, whatever you're holding
- Tapping your own aircraft doesnt damage it anymore
- Telescope: click to zoom in, click again to zoom out, & the overlay never gets stuck
- No more script error when a plane crashes with you in it
- Engines dont die above build height anymore
- The rotary cannon doesnt disappear when you walk up to a plane anymore
- Settings have readable names
- Fixed thousands of content log errors from the steam trails

**Changes**
- Upgrades, parts, the rotary cannon & the bomb bay stack to 64
- Aircraft get pushed out of blocks instead of getting stuck
- Vibrant Visuals materials remade: metal shines, everything else is matte

## 1.1.0, Pack Settings Update
- All settings moved to the world's pack settings screen. No more commands!
- `/ia:aircraft` & `/ia:config` removed. Sneak + hit opens the panel, & `/ia:dev` is for operators
- No more flickering (z-fighting) on any model
- Third-person camera distances match the Java mod now
- Sneak + hit opens the panel & never breaks the aircraft
- Sneaking next to an aircraft lets you open its inventory
- The Cargo Airship & Warship show all their cargo on one screen
- Name tags cant rename aircraft anymore, same as Java

## 1.0.2, Take-Off Update
- Planes take off again!
- Easier take-off & more lift for planes
- Every aircraft is about 60% faster
- Fixed "not enough space" when placing
- Aircraft hop up 1-block steps instead of getting stuck
- New Java-style inventory screen
- New settings: speed multiplier & plane lift assist

## 1.0.1, Touch Controls Update
- New controls that work the same on touch, controller & keyboard
- Fixed aircraft properties not loading (nothing could lift off lol)
- Fixed broken icons on the Airship, Cargo Airship & Warship
- Vibrant Visuals normal maps added
- Tap an aircraft while holding an item to install it

## 1.0.0, Initial Release
- The full port of Immersive Aircraft, with all seven aircraft!

That's all! Until the next update, then! 🥂
