# Autopilot

The autopilot basically flies for you, kind of like a self-driving car but for planes! It takes off, climbs to a safe height, flies around hills, trees & builds to get to wherever you want, & then lands by itself.

## Setting it up
1. Craft the **Autopilot Module** (1 Gyroscope, 1 Comparator, 2 Redstone, 2 Iron Ingots) & put it in a **weapon slot**. Every aircraft except the Cargo Airship can take it (the Cargo Airship has no weapon slots).
2. Sit in the pilot seat holding an **Aircraft Finder** (it doesn't have to be bound to anything) & use it. The [[Aircraft Panel]] opens. Press **Autopilot destination**.
3. Pick a destination (see below). As soon as you pick one, the autopilot turns on!
4. Leave **Land when you get there** on if you want it to land. With it off, it shows "Destination reached" & circles high above the spot.

## Turning it off
- Fire the module again (it's a weapon, so firing toggles it on & off).
- Or press **Turn the autopilot off** in the menu.
- In a plane, pulling the stick all the way back also cancels it.
- It turns itself off when the fuel runs out ("Autopilot off: out of fuel").

## Destinations
### Fly to coordinates
Type in an X & a Z. Thats it.

### Fly to a player
Pick anyone online in the same dimension. If they're on the ground it lands 8+ blocks away from them (not on top of them, don't worry). If they're flying, it follows them instead.

### Find a biome
Pick a biome & the autopilot looks up the closest one from the **world seed**, the same way `/locate biome` does. So it knows where the biome is even if nobody has ever explored it! "Found: ..." pops up almost right away, then it flies there & aims well inside the biome, not right at the edge.

- **Overworld:** Plains, Forest, Dark Forest, Taiga, Snowy Lands, Ice Spikes, Mountains, Desert, Badlands, Savanna, Jungle, Swamp, Cherry Grove, Mushroom Fields, Ocean, Beach, River, Pale Garden
- **Nether:** Nether Wastes, Crimson Forest, Warped Forest, Soul Sand Valley, Basalt Deltas

### Find a structure
Bedrock dosen't give add-ons any way to locate structures (I tried!), so the autopilot searches every loaded chunk around you (out to 512 blocks, closest first) for each structure's signature block. Anything you can see gets found in about a second. If there's none nearby, it flies a widening search pattern until one shows up, then lands right next to it.

- **Overworld:** Village (it finds the bell), Desert Pyramid, Jungle Temple, Ocean Monument, Ruined Portal
- **Nether:** Nether Fortress, Bastion Remnant
- **End:** End City

Want one that's far away? Run `/locate structure ...` yourself & use **Fly to coordinates**.

### Fly to my Aircraft Finder's target
Hold an Aircraft Finder that's bound to another aircraft. It flies there & lands. See [[Aircraft Finder]].

### Fly straight ahead
Keeps your heading at a safe height. Good for long trips!

## What it does on the way
- **Taking off:** "Autopilot: taking off". Planes first turn to a clear heading if something's in the way, then roll & lift off. Helicopters & airships just go straight up (the Gyrodyne spins its rotor up first).
- **Cruising:** it climbs to at least y 100 on long trips & always stays well above the hills, trees & builds ahead, going over or around anything tall. "Autopilot: N blocks to go" counts down.
- **Landing:** "Autopilot: landing".
  - Planes find a flat runway near the destination, line up & touch down. They usually stop 30-60 blocks from the exact spot.
  - Everything else hovers over a flat spot & comes straight down within a few blocks.
  - **"Landed"** means it's done & the autopilot is off.
  - If there's nowhere safe to land (thick forest, water, cliffs), you get "No safe place to land here. Circling; take the controls to land."

## Good to know
- Only the pilot can use the autopilot.
- You can't do [[Aerobatics]] while the autopilot is on.
- Planes don't stall into a dive while the autopilot is flying.
