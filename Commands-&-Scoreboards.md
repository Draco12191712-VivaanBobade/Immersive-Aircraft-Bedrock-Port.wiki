# Commands & Scoreboards

You dont need any commands to play! Everything's in the [[Aircraft Settings Item]] & the [[Aircraft Panel]]. These are just extras.

## /ia:recover
**Anyone can use it, no cheats needed.** If your camera or controls ever get stuck after flying (weird FOV, stuck in third person, that kind of thing), run:

```
/ia:recover
```

It says "Camera and controls reset." & you're back to normal.

## /ia:dev
**Operators only, with cheats on.** Opens the developer tools:
- **Advanced settings (all options):** every option from the original mod's config, for this world. These override the normal [[World Settings]].
- **Clear advanced overrides:** puts everything back to your normal world settings.
- **Nearest aircraft panel:** opens the [[Aircraft Panel]] of the closest aircraft.
- **Give one of every aircraft**
- **Give every upgrade and weapon** (plus the Aircraft Settings item)

## /give
Aircraft items all end in `_item`:

| Aircraft | Command |
|---|---|
| Biplane | `/give @s ia:biplane_item` |
| Bamboo Hopper | `/give @s ia:bamboo_hopper_item` |
| Gyrodyne | `/give @s ia:gyrodyne_item` |
| Quadrocopter | `/give @s ia:quadrocopter_item` |
| Airship | `/give @s ia:airship_item` |
| Cargo Airship | `/give @s ia:cargo_airship_item` |
| Warship | `/give @s ia:warship_item` |
| Aircraft Settings item | `/give @s ia:aircraft_settings` |

Got old aircraft items from before 1.5.0? Dont worry, they turn into the new ones as soon as they're in your inventory, & they keep their name & color.

## Scoreboards
The pack keeps these stats for every player:

| Scoreboard | Counts |
|---|---|
| `ia_distance` | Distance flown |
| `ia_time` | Time in the air |
| `ia_fuel` | Fuel burned |
| `ia_damage` | Damage taken |
| `ia_crashes` | Crashes |
| `ia_kills` | Aircraft shot down (with Aerial battles on, see [[Aerial Combat]]) |

Show one on the side of the screen with:

```
/scoreboard objectives setdisplay sidebar ia_kills
```

Swap `ia_kills` for whichever one you want. Great for dogfight tournaments lol.
