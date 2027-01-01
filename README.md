# Merix Online 1.3.2

**[Download the Windows launcher](https://raw.githubusercontent.com/CaseyWongWc/merix-cu-updates/main/Merix-Update.zip)** · [SHA-256 checksum](https://raw.githubusercontent.com/CaseyWongWc/merix-cu-updates/main/Merix-Update.zip.sha256)

For **Casualties: Unknown 1.1.0**, BepInEx, [Together 5.5.11](https://github.com/creaturefeaturelarry/casualties-together/releases/tag/v5.5.11) and its bundled CUCoreLib 1.2.1. You need the game and original mods separately. Back up your setup before switching versions.

## December 31 · Windows folder picker fix

**[Download Merix Quick Check](https://raw.githubusercontent.com/CaseyWongWc/merix-cu-updates/main/Merix-Quick-Check.zip)** · [SHA-256 checksum](https://raw.githubusercontent.com/CaseyWongWc/merix-cu-updates/main/Merix-Quick-Check.zip.sha256)

If **Choose game folder** did nothing, download this ZIP, extract it outside Steam, and open **Merix Quick Check.html** in Edge or Chrome. Close CU before updating. In Steam, right-click Casualties Unknown, select **Manage → Browse local files**, and choose that folder in Quick Check. Save the recovery ZIP before applying a patch. Keep recovery files private.

The Windows launcher ZIP above also includes the repaired page. Existing downloads keep the old page until you download a fresh copy. If your automatic updates are working, you can keep using them. Quick Check handles manual updates without PowerShell. The desktop scripts are unchanged and the new signed mod release is **2026.12.31.1**.

## Optional practice tools for hosts · December 31

**[Download the Firearms preview](https://raw.githubusercontent.com/CaseyWongWc/merix-cu-updates/main/Merix-Firearms-Preview.zip)** · [SHA-256 checksum](https://raw.githubusercontent.com/CaseyWongWc/merix-cu-updates/main/Merix-Firearms-Preview.zip.sha256)

Close CU and back up your setup. In the updater, update **Gun controls** first and check again. Choose **Practice Fill** or **Casing and jam switches** and click **Update selected**. Each preview needs a manual first selection. If you prefer the ZIP above, copy the DLLs you want into the host folder `BepInEx/plugins` once. Guests need Together and its bundled CUCoreLib. All options start off.

- **MerixPracticeFill 0.1.1** requires Guest Magazine 0.3.1. In a loaded Steam world with cheats enabled, the host presses **Left Ctrl + Left Shift + Page Down** to turn practice ammo on or off for all guests. Select an empty, unjammed gun with no magazine or chambered round. Hold a matching empty magazine in the other hand and type **`!f`** or **`!fill`** in chat. It fills the existing magazine and requests a reload. Supported capacities are 1–100 rounds. Both commands share a 10-second cooldown. Rack the gun if the chamber is empty.
- **MerixRunOptions 0.1.1** requires Firearms Controls 0.2.20. In solo play or a Steam host world with cheats enabled, pause and scroll to the bottom of **Firearms Controls** for **No spent casings** and **No new jams**.

If updating manually from Practice Fill 0.1.0, replace `MerixPracticeFill.dll`. Keep one copy of each add-on. To undo, close CU and remove only the preview DLLs.

A Together guest tested both commands with a BWSR1 and a matching empty magazine. Each command loaded 12/12. Normal ejection returned the full magazine. The host firing test confirmed casing suppression. **No new jams** still needs a test with a worn gun. Test with spare items.

## December 29 · 2026.12.29.1

**Hosts** — Back up and close CU, open Merix Online and check for updates. Select **Gun controls** and choose **Update selected**. Keep your current key bindings. The updated host helper adds `!r` and optional hand-swap loading for guests. See [guest magazine loading](#guest-magazine-loading).

## December 28 · 2026.12.28.1

- **Gun controls** now supports [New Firearms 2.0.6 and Gun Minigame 1.0.4](https://www.nexusmods.com/scavprototype/mods/122?tab=files) with CuHotbar 1.1.4. This refresh covers magazine selection, counts, the HUD, guest loading and rearming after changing layers or rejoining. The five weapon packs keep their existing files and item IDs.
- **Host magazine refill** is optional. Install Gun controls first, check again, then select the refill add-on on the host. Fresh installs default to off. Existing settings are preserved.
- **NPC sync 0.1.4** and **Together lifecycle fixes 1.0.6** support the full [More NPCs Expanded 1.16.2.0](https://www.nexusmods.com/scavprototype/mods/1300?tab=files) setup. Keep all matching files together. Skip both rows if you don't use it.
- **Launcher 1.3.2** automatically uses the GitHub ZIP on temporary server errors, refreshes Quick Check and retires the old NPC import. If you're using 1.3.0 or 1.3.1, you can still check the signed channel. Extract 1.3.2 into a fresh folder for the new checks.

### Update an existing setup

1. Save and close CU. For gun updates, install the matching author files first, including both DLLs and stock resources. Keep your settings. If you're staying on the old mods, keep their matching helpers together.
2. Open **Start Merix.cmd** from the extracted folder. Confirm the game location, click **Check for updates**, review the rows and click **Update selected**. A **Needs** row means a required mod or version is missing. If you see an unexpected local edit, stop and check it before replacing anything.
3. Check again for **Up to date**. Optional host refill becomes available after Gun controls matches. To enable it, start CU once after installing it, close CU, then set `RefillOnEject = true` in `BepInEx/config/merix.ejectrefill.cfg` on the host. It applies to eligible magazines returned to their owners across the server. Set it to false to turn it off.

### Download interrupted or seeing a 503?

Extract the **Merix Offline** ZIP from the release post or the [repository ZIP](https://codeload.github.com/CaseyWongWc/merix-cu-updates/zip/refs/heads/main) outside Steam. Leave the game path alone. Click **Browse** beside **Update source** and select the folder containing `index.json`. Run the usual check and update. Reopen the launcher to return to the online source. Check your automatic update preference afterwards.

The data ZIP is for the launcher. Keep it out of your plugins folder. Author downloads, including QoL, may still require internet access.

## Weapon commands

The launcher has a **Weapon commands** tab for each pack. Both sides should use matching versions. The SMG and marksman packs are separate options.

Use the commands below in a world where you have permission. Empty your hands first. With Merix Firearms Controls, press **N** to select a magazine, use your **Reload** key, then press **Z** to chamber a round if the chamber is empty. If Together uses **F** for Push or Throw Friend, choose a free Reload key in **F3**.

### Base Wars SMGs (9 weapons)

| Weapon | Rounds | Give both items |
| --- | ---: | --- |
| DkSMG-23 | 45 | `give @m basewars.dksmg23 basewars.dksmg23mag45` |
| DkSMG-24 | 45 | `give @m basewars.dksmg24 basewars.dksmg24mag45` |
| JU-LK1 | 25 | `give @m basewars.julk1 basewars.julk1mag25` |
| BW PDW-16 | 30 | `give @m basewars.bwpdw16 basewars.bwpdw16mag30` |
| BW SMG-X | 50 | `give @m basewars.bwsmgx basewars.bwsmgxmag50` |
| DK Easter-23 | 30 | `give @m basewars.dkeaster23 basewars.dkeaster23mag30` |
| ARC VMPR-23 | 37 | `give @m basewars.arcvmpr23 basewars.arcvmpr23mag37` |
| Reaper-X | 100 | `give @m basewars.reaperx basewars.reaperxmag100` |
| The 14th Defender | 42 | `give @m basewars.defender14 basewars.defender14mag42` |

### Base Wars Marksman (4 rifles)

| Weapon | Rounds | Give both items |
| --- | ---: | --- |
| BW DMR-11 | 20 | `give @m basewars.bwdmr11 basewars.bwdmr11mag20` |
| BW DMR-X | 12 | `give @m basewars.bwdmrx basewars.bwdmrxmag12` |
| DkMR-21 | 12 | `give @m basewars.dkmr21 basewars.dkmr21mag12` |
| BW Rifle-487 | 30 | `give @m basewars.bwrifle487 basewars.bwrifle487mag30` |

### Base Wars Snipers

**Base Wars Snipers** adds FX-Leviathan and Pigeon to the four preview rifles. DkSP-17, BWSR1, Epic Sniper-101 and Blacklight hit harder. **Merix Originals** has its own checkbox and keeps the six original designs compatible with existing commands.

| Weapon | Rounds | Give both items |
| --- | ---: | --- |
| DkSP-17 | 5 | `give @m basewars.dksp17 basewars.dksp17mag5` |
| BWSR1 | 12 | `give @m basewars.bwsr1 basewars.bwsr1mag12` |
| Epic Sniper-101 | 16 | `give @m basewars.epicsniper101 basewars.epicsniper101mag16` |
| Blacklight | 15 | `give @m basewars.blacklight basewars.blacklightmag15` |
| FX-Leviathan | 4 | `give @m basewars.fxleviathan basewars.fxleviathanmag4` |
| Pigeon | 6 | `give @m basewars.pigeon basewars.pigeonmag6` |

These are spawn-only CU adaptations. Pigeon accepts birdshot and slugs in one six-round box. FX-Leviathan models a heavy shot with a long recovery. The Roblox charge, vehicle and splash effects are outside this version. Use matching files and back up saves before trying new items.

### Older installations

If you are migrating from Together 5.5.9, back up the full installation and check the [official 5.5.11 release](https://github.com/creaturefeaturelarry/casualties-together/releases/tag/v5.5.11) first. Use **Upgrade Together** only for a supported standard layout. If a required set is missing, keep your current files together and check with your host.

On Together 5.5.11, close CU and move **CUCustomGiveMP5.dll** and **CUCoreHeal557.dll** out of **BepInEx/plugins** into a backup folder outside the game if present. Keep **CUBuildBridgeMP5.dll**. Check again and restart.

## NPCs and Disposal Protocol

The two NPC helpers check for full 1.16.2.0. For a mismatched setup or a startup warning, close CU and ask your host to verify the whole set before joining. Keep any logs and backups local.

[Disposal Protocol 1.3.0](https://www.nexusmods.com/scavprototype/mods/1655?tab=files) stays optional. Match your host. Use **Extra mods** with the original ZIP.

## Merix Originals

These six fictional weapons now have their own pack. Tick **Merix Originals** on your first check to refresh item names and magazines. The existing `basewars.` prefix stays in the console IDs for compatibility. The names in CU identify the collection.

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

## Rejoin a trusted lobby

With automatic arming already enabled for your trusted host, wait for **Host handshake ready** after joining. Finish any reload before leaving. You can return to the main menu and rejoin the same trusted lobby without manually arming again. This does not repeat a reload. Manual disarm and unresolved actions still block automatic recovery.

After a dropped connection, check **Pause → Firearms Controls** or **F3** before enabling controls again for a trusted host. Your original key bindings take priority.

## Guest magazine loading

On a host running the updated Gun controls, guests can use Together 5.5.11 with its bundled CUCoreLib 1.2.1. Use normal multiplayer chat. Other players can see these messages.

- **Quick reload** — Hold a gun with its magazine slot empty and type `!r` once. `!loadmag` and `!load mag` still work. The host looks for a compatible loaded magazine in your other hand first, then the fullest match in a direct inventory slot.
- **Switch Hands** — Type `!mag on` once. With the magazine in your active hand and the gun in the other hand, press Switch Hands (Q by default). If the gun is already active, switch to the magazine first, then back to the gun. Use `!mag off` to stop. Enable again after reconnecting or changing character.

Wait for the ammo count and allow two seconds between loads. Eject an installed magazine before changing it. Rack only if the chamber is empty. Host magazine refill is optional.

## Quick Check for Windows

If **Launcher.ps1** is blocked, extract the launcher ZIP above and open **Merix Quick Check.html** in Edge or Chrome. Keep Windows security settings unchanged. The browser option checks the signed online list each time you choose a game folder. There is no background service.

1. Close CU. In Steam, right-click Casualties: Unknown → Manage → Browse local files. Choose that folder in Quick Check. The browser may call this “Upload.” Matching happens locally. Only the signed list and selected online files are requested from GitHub.
2. Pick available rows. **Author files** require a separate original ZIP. Extract it outside Steam and use **Choose files** on that row. **Online** rows come directly from the published list.
3. Select **Prepare**, save the recovery ZIP privately, then save the patch ZIP. Extract the patch outside Steam. Copy its **BepInEx** folder into CU and merge folders. Recheck the game folder. Keep RECOVERY.txt in case you need to undo changes.

**Prosthetics 1.1.7** · Use the standalone [Nexus 40 download](https://www.nexusmods.com/scavprototype/mods/40?tab=files) first. After copying the patch, recheck for Wear slots 0.1.3. Players using 1.1.6 should keep the earlier helper until they update.

**New Firearms 2.0.6** · Choose the extracted [Nexus 122](https://www.nexusmods.com/scavprototype/mods/122) folder containing both DLLs. Quick Check compares 431 files, including resources, weapon data, magazines and rounds. It preserves the known MP5 and Uzi edits and existing settings. Other unknown edits stop that row for review.

Quick Check is a manual update and repair tool. Use the original desktop launcher for controls, setup switching and automatic updates. For a new game install, get BepInEx, Together and CUCoreLib first. Additional third-party mods may still be needed.

### Already playing?

If **Extra mods** is missing, extract the small updated launcher ZIP into a separate permanent folder. Open **Start Merix.cmd** there. Keep using your existing game folder. You can also replace the launcher files in your existing Merix Online folder while both apps are closed to keep its Windows Start shortcut. Never copy the launcher into BepInEx.

### First time

1. Save and close CU. Download the small launcher ZIP above, right-click **Extract All** and keep the folder outside Steam. Install [Microsoft PowerShell 7](https://learn.microsoft.com/powershell/scripting/install/install-powershell-on-windows) if prompted.
2. Double-click **Start Merix.cmd**. This sets up a missing Windows Start shortcut. Check that the game folder contains **CasualtiesUnknown.exe**. Leave the update source as supplied.
3. Tick **Merix main menu** and click **Update**. To keep two editable setups, select **My setup / Merix** and **Create Merix copy**. Switch to Merix before adding more mods.
4. Pick the extras you want. Scroll for the full list. Click **Update**. A red row tells you which version you need or which local change was preserved.
5. Tick **Auto-update** if you want selected installed mods updated each time you open Merix. Start the launcher before playing and use **Play on Steam**. Opening Merix while CU is running lets you review updates first.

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
- [Disposal Protocol](#npcs-and-disposal-protocol) uses the version above. Disposal Protocol includes destructive strikes. Agree on its use with your host first.

These files come from their authors. This launcher checks against a signed list and imports matching local ZIPs on request. Auto-update covers your selected installed online components only. This extra list targets CU 1.1.0.

### What you can add

- **Base Wars** includes the seven shotguns and five heavy weapons. The five chainguns keep their original IDs. Use `spawn basewars.shellbox96` for a refillable 96-shell supply case. Requires New Firearms 2.0.6 with Gun Minigame 1.0.4. Match your host's files before joining.
- **Gun controls** also require CuHotbar 1.1.4. Optional helpers include console macro escapes, CatPatch saved keys, multiplayer saves, skins, clothing sync, NPC cleanup, prosthetics slots and recovery fixes. Use matching prerequisites from the list.
- **QoL 1.1.9** comes directly from [the author's release](https://github.com/jimmyking9999999/QoL-Unknown/releases/tag/v1.1.9). Install it before choosing Multiplayer saves. Other third-party mods need separate installation.

### Recovery

Keep **MerixUpdates** and **MerixMenu/LocalState** for local backups. After an interrupted switch choose **Finish switch** before playing. Use **Restore last update** for the active setup to undo a mod update. Keep backups of your own saves. Share the download link, never your game folders or personal data.

Updates are signed and downloaded by file hash. This launcher has no background service. It does not automatically join a lobby, install unknown mods from another player, or upload your local files.

