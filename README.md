<p align="center">
  <img src="assets/logo.png" width="160" alt="Path of Crafting logo">
</p>

<h1 align="center">Path of Crafting (POC)</h1>

<p align="center">
  A free desktop companion for <b>Path of Exile 2</b>: paste an item, see what it really changes for your build.<br>
  Our own engine computes the numbers, and every limit is stated. When POC can't count everything yet, the figure is marked <i>partial</i> or <i>approximate</i> and lists what it leaves out; when it can't calculate a skill or a modifier yet, Path of Building 0.25.0 (included) serves as a last resort.
</p>

<p align="center">
  <a href="https://github.com/Path-of-Crafting/POC/releases/latest"><img src="https://img.shields.io/badge/Download-0.2.2%20for%20Windows-2ea44f?logo=github" alt="Download POC 0.2.2 for Windows"></a>
  <a href="https://ko-fi.com/Poc264545"><img src="https://img.shields.io/badge/Support-Ko--fi-f0b429?logo=kofi&logoColor=white" alt="Support on Ko-fi"></a>
  <a href="https://github.com/Path-of-Crafting/POC/issues"><img src="https://img.shields.io/badge/Feedback-Issues-6e5494?logo=github" alt="Feedback"></a>
</p>

> **Status: prototype 0.2.2 is out, the Duelist & Shadow update**: their new 1.0 skills are calculated (dual wield included), load your character straight from Path of Building with its new gems, the 1.0 weapons and uniques, Pathfinder Concoctions, and cleaner screens ([release notes](https://github.com/Path-of-Crafting/POC/releases/tag/v0.2.2)). **On 0.2.1? Click Update in the app.** **On 0.2.0 or older? Install 0.2.2 once by hand**; after that, the Update button does it for you. Free, for Windows: [download it here](https://github.com/Path-of-Crafting/POC/releases/latest).
> POC is a fan project. It is not affiliated with or endorsed by Grinding Gear Games.

## How to install

POC runs on Windows.

1. Download **POC-Setup-0.2.2.exe** from the [Releases](https://github.com/Path-of-Crafting/POC/releases/latest) page.
2. Run it. The installer is in English (French, Japanese and Spanish available), needs no administrator rights, and adds POC to your Start menu.
3. Microsoft Defender SmartScreen may show “Windows protected your PC”, because the app is not signed. If you trust where you got it, select **More info**, then **Run anyway**.
4. If Microsoft Defender puts POC in quarantine (a false positive that unsigned apps built like POC sometimes get), open **Windows Security > Virus & threat protection > Protection history**, select the POC item, then **Actions > Restore**. Only download POC from this repository's Releases page.

POC opens in English. To switch to French, Chinese, Japanese or Spanish: **Settings > General > Language**, then restart POC.

**Updates take one click.** When a new version is out, an **Update** button appears at the top of POC. It downloads the new version, checks that it really comes from us, installs it and reopens POC. Your settings are kept.

To uninstall, use **Apps** in Windows Settings, like any other program.

<details><summary>Prefer a portable ZIP?</summary>

Download <b>POC.zip</b> from the same page, extract <b>all</b> its files into a folder and keep them together, then double-click <b>POC.exe</b>. To uninstall: <b>Settings &gt; Your data &gt; Uninstall</b>, then delete the folder.
</details>

## What POC does

- **Load your character.** Import your character in Path of Building, then one click in POC loads it, new 1.0 gems included (a Path of Building code works too).
- **Compare an item.** Copy an item in game (Ctrl+C, or F2 with “Compare in game” on) or from trade, paste it into POC and pick a skill: see the damage (DPS) you gain or lose, net of the item you take off.
- **See what a swap costs you.** Lost resistances, and skills granted by the item you remove, are named.
- **What to reforge.** Pick a Rare item you wear: POC ranks its modifiers from the cheapest to the most costly to lose. The first one is the one to reforge.
- **Your passive tree.** Find your best next points for damage, or pick passives and connect them to your tree by the shortest route.
- **My build.** Import your build in one paste, or enter it by hand: class, ascendancy, skills and supports, items pasted from the game with Ctrl+C, and your campaign quest rewards.
- **Craft.** Paste an item, tick the modifiers you want: POC finds the cheapest way to get there, with its cost and its chance.
- **Made for patch 1.0.** The official 1.0 passive tree with every class; the new Duelist and Shadow skills, 1.0 weapons, uniques, supports and patch note changes; renamed gems keep their 1.0 names.
- **Clear limits.** When POC can't read everything, you still get a figure, marked **partial** or **approximate**, with what it leaves out named next to it. Survival (how tanky you are) isn't calculated yet.

## Coming next

- **Pick a skill, and the engine builds around it**: supports, gear and passives.
- **Price your items, spend your budget well, crafting steps**, and more, listed on the app's “Coming soon” page.

These are plans, not promises. Your feedback decides what comes first.

## Privacy

- POC runs on your PC and has no server. Your build and the items you paste are never sent anywhere.
- On its own, POC only contacts GitHub: for the passive tree images (GGG's official export), for the version check (at startup, unless you turn it off in Settings) and for the update download, only when you click **Update**. GitHub sees your IP address.
- Loading your character from Path of Building reads one file of Path of Building on your PC, only when you click the button; nothing is sent.
- Your data stays in a local folder that POC can delete for you (**Settings > Your data**).

## Feedback

Found a bug or have an idea? [Open an issue](https://github.com/Path-of-Crafting/POC/issues). The app's feedback page can also prepare the report for you.

## Support

POC is free. If it helps you, you can support its development on [Ko-fi](https://ko-fi.com/Poc264545). Donations are voluntary and unlock nothing.

## License

POC is free to use, but it is not open source: all rights reserved. You may not sell, redistribute, modify, decompile or republish it. Full terms: [LICENSE](LICENSE).

---

<sub>Path of Exile 2 is a trademark of Grinding Gear Games. All game names and data belong to their respective owners. Path of Building is MIT-licensed. POC: all rights reserved, see [LICENSE](LICENSE).</sub>
