# For Pack Makers

## Developer tools
`/ia:dev` opens the developer tools. It needs cheats on & operator.
- **Advanced settings (all options):** every option from the original mod's config, for this world. These override the normal [[World Settings]].
- **Clear advanced overrides**
- **Nearest aircraft panel**
- **Give one of every aircraft**
- **Give every upgrade & weapon**

## Replacing or removing aircraft recipe
Want different recipes in your modpack? Add a recipe to your own behavior pack:
1. Use the same recipe type, `minecraft:recipe_shaped`.
2. Use the same identifier, like `ia:biplane`.
3. Put your pack **above** Immersive Aircraft in the behavior pack list.

To remove a recipe completely, give it `"tags": [""]`.

## Good to know
- Script API: `@minecraft/server` 2.10.0 & `@minecraft/server-ui` 2.2.0, no beta APIs
- Each aircraft keeps an invisible marker item in one extra slot after its real slots. That's how the inventory screen knows which aircraft it's showing, so please don't clear it wth commands.
- Everything is GPL v3, & the source is on [GitHub](https://github.com/Draco12191712-VivaanBobade/Immersive-Aircraft-Bedrock-Port).