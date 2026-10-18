# Differences from Java

This is a full port, but Bedrock has a few limits compared to what Java Edition can do. Here's everything that works differently.

| Java mod | Bedrock port | Why |
|---|---|---|
| Your first-person view rolls with the aircraft | Your character tilts with the aircraft, but the camera stays level | Bedrock doesn't let add-ons roll the camera |
| Hold the telescope to zoom | Click to zoom in, click again to zoom out | Bedrock can't tell add-ons a button is being held |
| Drawn cockpit gauges & dashboards | Text above the hotbar | Add-ons can't draw custom instruments |
| Banners show their patterns | Banners show their base color | Patterns can't be read from the item |
| WASD + mouse controls | Stick + look on every device | Jump & Sneak do other things on mobile |
| Config file | [[World Settings]] screen + `/ia:dev` | Bedrock's pack settings screen |
| - | Sneak + hit opens the [[Aircraft Panel]] | Extra, Bedrock only! |

Aircraft are also a bit faster by default (speed multiplier 1.6 & lift assist 1.8). Set both to 1 in [[World Settings]] for the exact Java feel.