# Differences from Java

This is a full port, but Bedrock has a few limits compared to what Java Edition can do. There are some differences that I may fix later, but for now here's everything that works differently:

| Java mod | Bedrock port | Why |
|---|---|---|
| Your first-person view rolls with the aircraft | Your character can tilt with the aircraft (turn it on in the [[Aircraft Settings Item]]), but the camera stays level | Bedrock doesn't let add-ons roll the camera |
| Hold the telescope to zoom | Click to zoom in, click again to zoom out | Bedrock can't tell add-ons a button is being held |
| Drawn cockpit gauges & dashboards | Text above the hotbar | Add-ons can't draw custom instruments |
| Banners show their patterns | Banners show their base color | Add-ons can't read the patterns from the item |
| WASD + mouse controls | Stick + look on every device | So it works the same on touch, controller & keyboard |
| Fire with a key | Hold Jump (Space) on keyboard & controller, tap to fire on touch | Jump kicks you out of vehicles on mobile |
| Config file | [[World Settings]] screen + `/ia:dev` | Bedrock's pack settings screen |

## Extra stuff that's only on Bedrock
- Sneak + hit opens the [[Aircraft Panel]]
- 21 new weapons & a whole bunch of new upgrades on top of the original ones ([[Weapons]], [[Upgrades]])
- [[Autopilot]], [[Aerobatics]] & the [[Parachute]]
- [[Aerial Combat]] with lock-on, ownership & locking
- Nosedives, breaking apart & burning wreckage ([[Crashes & Wreckage]])
- The [[Aircraft Settings Item]] & the [[Aircraft Finder]]
- 3D items in hand ([[Resource Pack Settings]])
- Stats scoreboards ([[Commands & Scoreboards]])

Aircraft are also a bit faster by default (speed multiplier 1.6 & lift assist 1.8). Set both to 1 in [[World Settings]] for the exact Java feel.
