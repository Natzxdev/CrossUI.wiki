# FAQ

**Do I need PacketEvents?**
No. It is bundled and relocated inside the jar.

**Do I need Floodgate or Geyser?**
Only to show forms to Bedrock players. Java players get dialogs or chest menus without them.

**Which Minecraft versions work?**
1.21.x up to 26.4. Native Java dialogs need 1.21.6 or newer. Older clients get a chest menu.

**Does it work on Folia?**
Yes. Callbacks run on the thread that owns the player.

**Why are chest menus of other plugins not converted?**
[Chest conversion](Chest-Conversion) is off by default. Set `bedrock.convert-chest-guis: true`.

**Why is it off by default?**
Menus with ranks, gacha, crates or fast changing items can look wrong as a form. You choose when to turn it on.

**Do plugins that use the CrossUI API need chest conversion?**
No. They always show forms to Bedrock players.

**Do Java dialog buttons show item pictures?**
No. Java dialog buttons are text only. Use `.item(...)` to show an item above the buttons.

**Why do the pictures on Bedrock buttons appear late?**
The client downloads them from `bedrock.icon-pack-url`. See [Item Pictures](Item-Pictures).

**Does it collect data?**
Only anonymous [bStats](https://bstats.org) numbers: plugin and server version, the Bedrock bridge in use, and which features are enabled. No player data.

**Plugins compiled against CrossUI 2.0.x do not work with 2.1.0.**
The API package changed to `io.github.natzxdev.crossui.api`. Compile the plugin again against 2.1.0.

**Where do I report a bug?**
https://github.com/Natzxdev/CrossUI/issues
