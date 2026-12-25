# Donut Client 4.0 Plus · Christmas Edition

**R7** · Minecraft Java **1.21.11** · Fabric · Java **21**

Donut Client is a client-side Fabric mod with searchable modules, customizable HUD panels and saved profiles. R7 adds a winter theme to the menu and keeps all 87 add-on modules and their key bindings.

[Installation](#installation) · [Christmas settings](#christmas-settings) · [Build from source](#build-from-source) · [คู่มือภาษาไทย](docs/added-features-th.md)

![Donut Client R7 showing the snowman, lights and moonlit cabin in the module menu](docs/gallery/christmas-workshop.png)

## Installation

| Component | Version |
| --- | --- |
| Minecraft Java Edition | 1.21.11 |
| Java | 21 |
| Fabric Loader | 0.18.4 or newer |
| Fabric API | 0.141.4+1.21.11 or newer for Minecraft 1.21.11 |

1. Open the repository’s **Releases** tab and look for `donut-client-4.0-plus-r7-christmas.jar` under **Assets**. If the JAR is unavailable, [build it locally](#build-from-source).
2. Close Minecraft and open the `mods` folder of the Fabric profile you play on.
3. Install Fabric API and replace the previous Donut Client JAR with R7. Keep only one Donut Client JAR in this folder.
4. Launch the profile, enter a world and press **Right Shift**.

All seasonal artwork is included in the JAR. No separate resource pack is required.

## Christmas settings

Open **Right Shift → Appearance → Global**. The theme starts enabled and changes the menu only. Your world’s weather stays the same.

| Setting | What it does |
| --- | --- |
| **Christmas theme** | Switch between the Christmas and classic menus. |
| **Garland and lights** | Show or hide the garland, ornaments and twinkling lights above the module list. |
| **Snowfall** | Adjust the amount of falling snow from 0 to 100. The default is 62. |
| **Christmas accent** | Choose a seasonal accent without changing your classic accent. With GUI Tone enabled, this control edits the shared GUI Tone accent instead. |
| **Animation speed** | Set this to zero to pause menu animations while keeping the artwork visible. |

| Theme controls | Compact layout at 960 × 620 |
| --- | --- |
| ![Christmas accent presets and snowfall slider](docs/gallery/christmas-appearance.png) | ![Compact layout with the module controls visible](docs/gallery/christmas-compact.png) |

## Using the client

- **Modules** — Search by name, hover to preview a module and select it to configure its settings or assign a key. Mark frequently used modules as Favorites.
- **HUD** — Display movement keys and clicks per second with Keystrokes. Armor HUD shows equipped gear, rockets and the offhand item. Media and Spotify HUD read supported Windows media sessions.
- **Finders** — Chunk Finder marks building materials, Sus Chunk Finder checks storage and amethyst, and Prime Chunk Finder looks for combinations of blocks or recent activity. These are estimates based on loaded chunks. Generated structures can also trigger them.
- **Configs** — Save separate profiles for different HUD layouts, key bindings and module settings.

Use the client where the server rules permit it. Review automation settings before enabling them. Trading, teleporting and inventory actions can affect your game.

[Module guide](MODULES.md) · [R7 release notes](docs/release-r7.md) · [Thai feature comparison](docs/feature-comparison-th.md)

## Build from source

Use JDK 21 and the Gradle wrapper included in this repository. Run the following from the project root.

**Windows PowerShell**

```powershell
.\gradlew.bat build
```

**macOS and Linux**

```sh
sh ./gradlew build
```

The installable build is `build/libs/donut-client-4.0.jar`. The release filename adds the R7 Christmas label. The `-sources.jar` contains source code for developers.

<details>
<summary>Tests and artwork</summary>

The R7 build passed 196 unit tests and four Fabric client test suites in a local test environment. The theme was checked at 1600 × 1000 and 960 × 620. Multiplayer compatibility depends on the server and mod combination.

Run the client test suites on Windows with a graphical desktop available.

```powershell
.\gradlew.bat runClientGameTest -PaddonsTestsOnly=true
```

The [illustration generator](tools/ChristmasArt.java) is optional. Run `java tools/ChristmasArt.java` to regenerate the bundled Christmas textures before building.

[Verification report in Thai](VERIFICATION.md)

</details>

## Support

Report problems with this edition to the maintainer of this fork. Include the Minecraft and Fabric versions, enabled modules, steps to reproduce and the relevant error from `logs/latest.log`. Remove private chat, server addresses and account details before sharing logs. For layout issues, include your window size, UI scale and a screenshot.

## Credits and licensing

- **Donut Client contributors** — Original Donut Client 4.0 base and [MIT notice](LICENSE).
- **4ldenz** — Spectre workspace and adapted components. See the [visual port credits](docs/spectre-visual-port.md) and [GPL-3.0-only notice](src/main/resources/licenses/spectre-GPL-3.0.txt).
- **cody-raves** — [Gonuts](https://github.com/cody-raves/Gonuts) and its [MIT notice](src/main/resources/licenses/gonuts-MIT.txt).
- **OpenAI Codex** — Christmas interface, original seasonal illustrations and integration for this edition.

The distribution includes components under multiple licenses. See the [bundled notices](src/main/resources/licenses/) for component and font terms, including OFL-1.1 and CC0-1.0.
