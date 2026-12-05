# Node Upgrade

A Satisfactory mod: pay items to raise or lower the purity of any resource node (**Impure → Normal → Pure**). Miners and extractors already built on the node run at the new speed immediately.

**Download and full description: [ficsit.app/mod/NodeUpgrade](https://ficsit.app/mod/NodeUpgrade)**, or install it with Satisfactory Mod Manager.

![The upgrade menu](images/menu.jpg)

## Features
- Native-looking menu (key **Y**, rebindable): built from the game's own window, buttons, cost slots, icons and fonts. Press the key again to close it.
- A hint line under the game's look-at prompt, *Press [Y] to upgrade this node*, on nodes you can upgrade and on the miners and extractors built on them. It is inserted into the game's own prompt widget with an SML widget hook and updates only when the looked-at actor changes.
- Instant effect on miners and extractors already standing on the node.
- Downgrade refunds 50% of what was actually paid for that step, rounded down; a node never goes below its original purity.
- Payment and purity change happen together or not at all.
- Saved with the game; no tick and no scan of the map.
- Hosted multiplayer: every player can upgrade and downgrade with their own items, at the host's prices. The host runs the rules; clients send requests through a remote call object and receive the modified nodes and the host's cost table by replication. No dedicated server yet.
- Editable costs in `Resources/costs.json` (`/nu reload` in the chat).
- 13 languages, following the game language.

## Building from source
1. Set up the Satisfactory modding environment (Unreal Engine CSS, Visual Studio 2022, Wwise, SML starter project) as described in the [official modding documentation](https://docs.ficsit.app/satisfactory-modding/latest/).
2. Put the contents of this repository in `Mods/GameFeatures/NodeUpgrade/` of the starter project.
3. Generate the Visual Studio project files, build **Development Editor / Win64**, then package **NodeUpgrade** with Alpakit.

Build with the SML 3.12.1 starter project (CL520140 headers) and Unreal Engine 5.6.1-css-87 or newer. The game update changed the native resource extractor layout, so existing binaries need to be rebuilt and repackaged. Windows only. Multiplayer can be tested on one PC with two copies of the game, as described in the official modding docs (Testing Your Mods).

The rebuilt Windows client was tested on Satisfactory CL523335 with SML 3.12.1. In a separate build that included the dedicated-server changes from [#4](https://github.com/Machli3/NodeUpgrade/pull/4), the client joined a Windows server and successfully paid for two Limestone upgrades using a temporary Concrete-only cost table.

| Folder | Contents |
|---|---|
| `Source/` | All the C++ code (menu, look-at hint, rules, save data, targeting, chat commands). |
| `Content/` | The input action, the input mapping context, the Game Feature Data asset and the translations (`Localization/`). |
| `Resources/` | `costs.json` (prices per resource) and the in-game icon. |
| `Config/` | Alpakit and access transformer settings. |

## AI usage
This mod was made with the help of an AI assistant (Anthropic Claude): the C++ code, the translations (not yet reviewed by native speakers), the logo and these texts were written by the AI, following the author's design. Game design, balancing and in-game testing were done by the author.

The menu follows the game language (here in French):

![The upgrade menu in French](images/menu-fr.jpg)

## License
[MIT](LICENSE) for the mod's own code and files.

## Credits
Satisfactory, its item icons and its UI assets belong to Coffee Stain Studios. This mod is not affiliated with Coffee Stain Studios.
