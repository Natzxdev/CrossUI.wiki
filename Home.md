# CrossUI Wiki

**One UI call. Every client.**

CrossUI is a UI middleware and API for Minecraft servers. It shows one menu as a **Bedrock Form**, a **Java native Dialog** (1.21.6+) or a **classic chest GUI**, depending on the player's client.

**For plugin developers:** describe a menu, a text input or a confirmation once. CrossUI shows the best UI for each player. Plugins that use the CrossUI API always show forms to Bedrock players.

**For server admins:** put the jar in `plugins/`. Optionally, turn on [chest conversion](Chest-Conversion) to show the chest menus of any plugin as Bedrock forms. It is off by default.

![The same menu as a Bedrock form and a Java dialog](https://raw.githubusercontent.com/Natzxdev/CrossUI/main/Bedrock-vs-Java-Example.png)

## Pages

| Page | What is in it |
| --- | --- |
| [Installation](Installation) | Requirements, setup, updating |
| [Commands and Permissions](Commands-and-Permissions) | `/crossui` and its permission |
| [Configuration](Configuration) | Every `config.yml` option |
| [Chest Conversion](Chest-Conversion) | Showing chest menus of other plugins as Bedrock forms |
| [Item Pictures](Item-Pictures) | Pictures on Bedrock buttons and player heads |
| [Developer API](Developer-API) | Builders, items, ServicesManager, safe soft-depend |
| [Plugins Using CrossUI](Plugins-Using-CrossUI) | Plugins and examples built on CrossUI |
| [Troubleshooting](Troubleshooting) | Common problems and fixes |
| [FAQ](FAQ) | Short answers |

## Quick facts

| | |
| --- | --- |
| Servers | Spigot, Paper, Purpur, Folia |
| Minecraft | 1.21.x up to 26.4 |
| Java | 21 or newer |
| Extra plugins needed | None (PacketEvents is bundled). Floodgate or Geyser-Spigot is optional for Bedrock players |
| License | Plugin: GPL-3.0. API: MIT |

Source code and issues: https://github.com/Natzxdev/CrossUI
