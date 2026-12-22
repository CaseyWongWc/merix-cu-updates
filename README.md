# Merix Online 1.2.3

**[Download the Windows launcher](https://raw.githubusercontent.com/CaseyWongWc/merix-cu-updates/main/Merix-Update.zip)** · [SHA-256 checksum](https://raw.githubusercontent.com/CaseyWongWc/merix-cu-updates/main/Merix-Update.zip.sha256)

For **Casualties: Unknown 1.1.0**, Together **5.5.9**, CUCoreLib **1.2.1** and BepInEx. Install the matching game and required mods first. Only approved add-ons, an optional controls preset and the launcher are distributed here.

## Base Wars Snipers (preview)

**Release 2026.12.22.5** adds a separate optional download of four rifles and four matching magazines. Keep the launcher you already have for the download. Launcher **1.2.3** adds a **Sniper commands** button and checks for two old plugins.

1. Save and close CU. Match the host's **New Firearms 2.0.5** and **Gun Minigame** files on both PCs.
2. Open **Start Merix.cmd → Check for updates**. Tick **Base Wars Snipers (preview)**, then click **Update**. Check again for **Up to date**. You can also use **Merix Quick Check.html** and save the recovery ZIP before installing the patch.
3. In a test world where you have permission, empty your hands and paste one line in the game console. Load the magazine, chamber a round and check the safety. Back up your save before trying the preview. Keep the pack installed on all PCs while those items are in use.

| Rifle | Magazine | Give both items |
| --- | ---: | --- |
| DkSP-17 | 5 | `give @m basewars.dksp17 basewars.dksp17mag5` |
| BWSR1 | 12 | `give @m basewars.bwsr1 basewars.bwsr1mag12` |
| Epic Sniper-101 | 16 | `give @m basewars.epicsniper101 basewars.epicsniper101mag16` |
| Blacklight | 15 | `give @m basewars.blacklight basewars.blacklightmag15` |

These are spawn-only CU adaptations. In a two-PC trial both players fired all four and the ammo counts matched. Damage balance, long sessions, saved items and guests missing the pack still need testing.

### Older installation warning

On Together 5.5.9, close CU and move **CUCustomGiveMP5.dll** and **CUCoreHeal557.dll** out of **BepInEx/plugins** into a backup folder outside the game if present. Keep **CUBuildBridgeMP5.dll**. Check again and restart. If the game warns that NPC protection did not start, close it and share the relevant error lines from **BepInEx/LogOutput.log** privately with your host before joining. Keep the companion files your host supplied together. The launcher never deletes these plugins.

## NPCs and Disposal Protocol

**Release 2026.12.22.4** updates NPC sync to **0.1.2** and Together lifecycle fixes to **1.0.3**. Both helpers now check for the full game edition of More NPCs Expanded 1.13.0.1. Earlier NPC installations keep their existing files. The helper update leaves your saved controls alone.

**Already on the two mod versions below?** Save and close CU. Open Merix Online, click **Check for updates**, select **NPC sync** and **Together lifecycle fixes**, then **Update selected**. Your existing online launcher can fetch both helpers. If you play without More NPCs Expanded, skip them.

**Need either author mod?** Download the small launcher ZIP above once. Extract the complete ZIP outside Steam. If you use the in-game shortcut, close the old launcher and replace its files in the same launcher folder. Your game folder stays where it is.

1. Save and close CU. Get the original [More NPCs Expanded 1.13.0.1 full game ZIP](https://www.nexusmods.com/scavprototype/mods/1300?tab=files) and [Disposal Protocol 1.3.0 ZIP](https://www.nexusmods.com/scavprototype/mods/1655?tab=files) for the mods your host uses. Everyone in a Disposal Protocol lobby should match the host's version.
2. Open **Start Merix.cmd → Extra mods**. Use **Choose ZIP** for each download. Leave the author ZIPs compressed. Merix verifies the files and backs up known versions before replacing them. Existing personal settings stay in place.
3. Return to the main screen and **Check for updates**. With More NPCs installed, select **NPC sync** and **Together lifecycle fixes**, then **Update selected**. Check again before launching. If another companion needs a matching update or a row is blocked, keep the working set together and ask your host to check the versions.

**Browser option** · Open **Merix Quick Check.html** in Edge or Chrome. Extract each author ZIP into a separate folder first. Choose the CU folder, then **Choose files** for each extracted mod folder. Save the recovery ZIP before copying the patch. Check CU again for the two helpers.

Automatic updates cover selected installed online components. Author archives are imported locally. You can undo the most recent desktop install with **Restore last update**. Each import and helper update is a separate step.

We checked the trader inventory, delayed NPC cleanup and one Piercer K1 call from each side of a two-player session. K2–K5 effects and long sessions still need testing.

## Base Wars 0.3.1 · Six new weapons

### Merix Originals

Skipper, Firefly, Breakwater, Switchback, Kestrel and Nightglass are fictional designs created for this CU expansion. They appear under the Base Wars launcher entry for compatibility with existing saves and commands. They were designed independently of the Roblox Base Wars roster.

Close CU, open **Merix Online**, choose **Base Wars** and click **Update**. If you already have Base Wars 0.2.3, the update adds just 42 small files. If you installed 0.3.0, only 30 images and six item descriptions change. Keep your current launcher. New players need New Firearms 2.0.5 and Gun Minigame first. Use the same versions as your host.

Skipper, Nightglass and Firefly now have dark metal finishes. Breakwater, Kestrel and Switchback use industrial white. Small matching color marks help identify the magazines. The artwork update keeps the same stats and item IDs.

These original weapons are spawn-only. Each one takes its own magazine. In a world where you have permission to give items, paste one line in the game console. Use the normal gun controls to insert the magazine, chamber a round and take the weapon off safe.

| Weapon | Capacity | Modes | Console command |
| --- | ---: | --- | --- |
| Skipper | 24 | Single / auto | `give @m basewars.dksm24 basewars.dksm24mag24` |
| Firefly | 30 | Single / auto | `give @m basewars.jusm30 basewars.jusm30mag30` |
| Breakwater | 36 | Single / three-round burst | `give @m basewars.jusm36 basewars.jusm36mag36` |
| Kestrel | 12 | Single | `give @m basewars.jusr12 basewars.jusr12mag12` |
| Nightglass | 7 | Single | `give @m basewars.dksr7 basewars.dksr7mag7` |
| Switchback | 20 | Single / auto | `give @m basewars.dkc20 basewars.dkc20mag20` |

The earlier shotguns, chainguns and supply case keep their IDs. The optics are cosmetic. Keep a backup before changing your setup.

## Return to a trusted lobby

Close CU, open Merix Online, select **Gun controls** and click **Update**. Start CU again. This update keeps your controls. You can keep your current launcher.

With automatic arming already enabled for your trusted host, wait for **Host handshake ready** after joining. Finish any reload before leaving. You can return to the main menu and rejoin the same trusted lobby without manually arming again. This does not repeat a reload. Manual disarm and unresolved actions still block automatic recovery.

## Load a magazine on an updated server

**Guests can skip the download for this.** Hold a gun with no magazine in your main hand and a matching loaded magazine in your other hand. Type `!loadmag` in ordinary multiplayer chat, with no spaces. Send it once and wait for the ammo count. Other players can see the message.

Tested with the P90 (50) and Base Wars DKA16 (24) on a guest without New Firearms. An empty chamber stays empty. This only inserts a magazine. It does not swap, refill or load tube-fed guns.

**Hosts** with the matching pack can close CU, open Merix Online, select **Gun controls** and click **Update**. Restart CU and host normally. You can keep your existing keys. This feature needs release 2026.12.21.1 or later.

## Quick Check for Windows

If **Launcher.ps1** is blocked, extract the launcher ZIP above and open **Merix Quick Check.html** in Edge or Chrome. Keep Windows security settings unchanged. The browser option checks the signed online list each time you choose a game folder. There is no background service.

1. Close CU. In Steam, right-click Casualties: Unknown → Manage → Browse local files. Choose that folder in Quick Check. The browser may call this “Upload.” Matching happens locally. Only the signed list and selected online files are requested from GitHub.
2. Pick available rows. **Author files** require a separate original ZIP. Extract it outside Steam and use **Choose files** on that row. **Online** rows come directly from the published list.
3. Select **Prepare**, save the recovery ZIP privately, then save the patch ZIP. Extract the patch outside Steam. Copy its **BepInEx** folder into CU and merge folders. Recheck the game folder. Keep RECOVERY.txt in case you need to undo changes.

**Prosthetics 1.1.7** · Use the standalone [Nexus 40 download](https://www.nexusmods.com/scavprototype/mods/40?tab=files) first. After copying the patch, recheck for Wear slots 0.1.3. Players using 1.1.6 should keep the earlier helper until they update.

**New Firearms 2.0.5** · Choose the extracted [Nexus 122](https://www.nexusmods.com/scavprototype/mods/122) folder containing both DLLs. Quick Check compares 431 files, including resources, weapon data, magazines and rounds. It preserves the known MP5 and Uzi edits and existing settings. Other unknown edits stop that row for review.

Quick Check is a manual update and repair tool. Use the original desktop launcher for controls, setup switching and automatic updates. For a new game install, get BepInEx, Together and CUCoreLib first. Additional third-party mods may still be needed.

### Already playing?

If **Extra mods** is missing, extract the small updated launcher ZIP into a separate permanent folder. Open **Start Merix.cmd** there. Keep using your existing game folder. You can also replace the launcher files in your existing Merix Online folder while both apps are closed to keep its Windows Start shortcut. Never copy the launcher into BepInEx.

### First time

1. Save and close CU. Download the small launcher ZIP above, right-click **Extract All** and keep the folder outside Steam. Install [Microsoft PowerShell 7](https://learn.microsoft.com/powershell/scripting/install/install-powershell-on-windows) if prompted.
2. Double-click **Start Merix.cmd**. This sets up a missing Windows Start shortcut. Check that the game folder contains **CasualtiesUnknown.exe**. Leave the update source as supplied.
3. Tick **Merix main menu** and click **Update**. To keep two editable setups, select **My setup / Merix** and **Create Merix copy**. Switch to Merix before adding more mods.
4. Pick the extras you want. Scroll for the full list. Click **Update**. A red row tells you which version you need or which local change was preserved.
5. Tick **Auto-update** if you want selected installed mods updated each time you open Merix. Start the launcher before playing and use **Play on Steam**. Opening Merix while CU is running lets you review updates first.

Your existing update address still works on the matching build. Use launcher 1.2.2 for the latest **Extra mods** and **Quick Check** lists. No full pack download is needed. The original 1.0.2 / Together 5.5.8 / Core 1.2 build has its own smaller classic list.

### From the CU title screen

- **Merix Updates** opens the updater or brings its window to the front. For controls, setups and downloads choose **Merix options** just below it.
- **Merix options → Download updates and quit** checks your selected installed add-ons. Review the verified downloads, then choose **Quit CU and install** or cancel. The launcher waits for a normal exit. Reopen CU after the launcher confirms success.
- **Apply Merix controls** opens a preview in the launcher. Choose **Keep mine** to leave your keys alone. Edit your keys in CU any time. **Reset to Merix current** reapplies the latest published bindings. **Restore my controls** restores the original settings files and archives later edits. Mod updates leave controls alone.
- **My setup / Merix folders** lets you open either folder. Switch with CU closed. The Merix copy starts with your own BepInEx files, including local configs. Both setups share one Steam game, saves, game-wide bindings and a download cache. Restore applied controls before switching, then review your selection and auto-update preference.
- **Copy download link** copies this page. If the shortcut is missing, run **Start Merix.cmd** once from the extracted launcher folder. A Steam-only launch skips automatic updates.

### Extra mods from the original authors

With CU closed, click **Extra mods** to check your active setup. Use **Choose ZIP** to select the original, unextracted file for one mod. Merix verifies that exact download before installing. It protects changed files and skips a duplicate DLL. **Restore last update** undoes the most recent install.

- [Tails Trinkets](https://www.nexusmods.com/scavprototype/mods/1082) uses the 1.0.3 download. Its plugin identifies itself as 1.0.1.
- [Plushies Unknown](https://www.nexusmods.com/scavprototype/mods/1024) uses the 1.3 download including ICEneco. One copy is enough.
- **FJ Pets 0.2.0** is a separate optional mod. Request the ZIP from its author.
- [More NPCs Expanded and Disposal Protocol](#npcs-and-disposal-protocol) use the versions above. Disposal Protocol includes destructive strikes. Agree on its use with your host first.

These files come from their authors. This launcher checks against a signed list and imports matching local ZIPs on request. Auto-update covers your selected installed online components only. This extra list targets CU 1.1.0.

### What you can add

- **Base Wars 0.3.1** includes all seven shotguns and the six-weapon **Merix Originals** expansion. The five chainguns keep their original IDs. Use `spawn basewars.shellbox96` for a refillable 96-shell supply case. Requires New Firearms 2.0.5 with Gun Minigame. Match your host's files before joining.
- **Gun controls** also require CuHotbar 1.1.4. Optional helpers include console macro escapes, CatPatch saved keys, multiplayer saves, skins, clothing sync, NPC cleanup, prosthetics slots and recovery fixes. Use matching prerequisites from the list.
- **QoL 1.1.9** comes directly from [the author's release](https://github.com/jimmyking9999999/QoL-Unknown/releases/tag/v1.1.9). Install it before choosing Multiplayer saves. Other third-party mods need separate installation.

### Recovery

Keep **MerixUpdates** and **MerixMenu/LocalState** for local backups. After an interrupted switch choose **Finish switch** before playing. Use **Restore last update** for the active setup to undo a mod update. Keep backups of your own saves. Share the download link, never your game folders or personal data.

Updates are signed and downloaded by file hash. This launcher has no background service. It does not automatically join a lobby, install unknown mods from another player, or upload your local files.

