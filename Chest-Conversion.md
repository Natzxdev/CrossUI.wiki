# Chest Conversion

CrossUI can show the chest menus of **any plugin** (shops, warps, auction houses, ...) to Bedrock players as native forms. Taps on a button are sent back to the plugin that owns the menu as real clicks.

This is **off by default**. Chest menus with ranks, gacha, crates or fast changing items can look wrong or flicker as a form, so you decide when to use it.

Plugins that use the [CrossUI API](Developer-API) always show forms to Bedrock players. This page is only about menus of other plugins.

![A chest GUI converted into a Bedrock Form](https://raw.githubusercontent.com/Natzxdev/CrossUI/main/Chest%20To%20Form%20Example.png)

## Turn it on

```yaml
bedrock:
  convert-chest-guis: true
```

Run `/crossui reload`. A Floodgate or Geyser-Spigot bridge is needed to detect Bedrock players (see [Installation](Installation)).

## Choose which menus are converted

| Option | Use |
| --- | --- |
| `title-blacklist` | Menus whose title matches are never converted. Plain entries are a case-insensitive "contains" match. Prefix with `regex:` for a regular expression. |
| `whitelist-mode` and `title-whitelist` | Convert **only** menus whose title matches the whitelist. Good when you want just a few menus. |

Put fast or animated menus (crates, roulettes, loading screens) and menus that look wrong as a form in `title-blacklist`.

## What the conversion does

- Only **chest containers** (9x1 to 9x6) are converted. Hoppers, dispensers, anvils and other types open normally.
- Empty slots and decoration (glass panes, iron bars, items with a blank name) are removed.
- Every named item becomes a button. The first lore line is shown under the button text.
- Items that say both "left click" and "right click" in the lore ask the player which one to run.
- Item names that are translation keys (`block.minecraft.grass_block`) are shown as readable names.
- Every button can show a picture of its item. See [Item Pictures](Item-Pictures).
- If a menu has no usable buttons, it is shown normally (`fallback-to-chest-when-empty`).

All the options are in [Configuration](Configuration).
