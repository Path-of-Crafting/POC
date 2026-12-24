# What POC does and doesn't do on your PC

## In short
- POC has no server of its own. Your build and your items stay on your PC.
- No account to create, no password asked, no usage statistics.
- It installs for your user only, without administrator rights.
- The code isn't public. Here is what you can check yourself.

## What POC reads
- The build you paste, or the file you choose.
- The last character you imported in Path of Building, or the last build you saved there, to fetch it and keep it up to date. You can turn the automatic update off.
- The item under your cursor when you press the overlay key: a single Ctrl+C per press.
- The title of the window in front, to know whether the game is active.
- Whether the game runs as administrator, asked to Windows, so it can tell you why the overlay key does nothing.

## What POC never does
- Read or change the game's memory or files.
- Play, click or chain actions for you.
- Ask for your Path of Exile password or session.

## The sites it contacts
| Site | Why | When |
|---|---|---|
| GitHub | Tree images, updates | At launch, and when an update is available |
| Official trade site | Price of an item: it receives the lines being searched | When you ask for a price |
| poe.ninja | Public currency rates | When POC shows prices |
| pobb.in, poe.ninja, maxroll.gg, pob.codes, poe2db.tw, pastebin.com, rentry.co | To read the build behind your link | When you paste a build link |

Updates are signed: POC checks the signature before installing one, when you close the app.

## Check it yourself
1. **The fingerprint**: every release lists its SHA-256 on the [download page](https://github.com/Path-of-Crafting/POC/releases/latest). Compare it with `Get-FileHash POC-Setup.exe` in PowerShell.
2. **The sandbox**: open POC in Windows Sandbox (Windows Pro). It can't see any of your files there.
3. **The network**: Windows Resource Monitor shows every connection POC makes.
4. **Offline**: turn your internet off, damage calculations still work.

## Why Windows warns you when installing
POC isn't signed, and Windows warns about any unsigned app it doesn't know well yet.

## Uninstall
Windows Settings, Apps, Path of Crafting, Uninstall.
