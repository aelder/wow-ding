# WoW Ding

Posts your character’s name and new level, for example **“Ding! Élara reached level 42 in WoW.”** The addon briefly draws a marker and asks WoW Forever to save a screenshot. The desktop watcher decodes the name and level locally. Discord receives a text message with mentions disabled.

## Get started on Linux

**Debian or Ubuntu.** Download [WoW-Ding-Linux.deb](https://github.com/aelder/wow-ding/releases/latest/download/WoW-Ding-Linux.deb). From the download folder, run `sudo apt install ./WoW-Ding-Linux.deb`, then open **WoW Ding** from the applications menu. The package requires Python 3.10 or later and uses your distribution’s Tk and Pillow packages.

**Fedora.** Download [WoW-Ding-Linux.rpm](https://github.com/aelder/wow-ding/releases/latest/download/WoW-Ding-Linux.rpm), run `sudo dnf install ./WoW-Ding-Linux.rpm` from the download folder, then open **WoW Ding** from the applications menu.

**Other x86-64 desktops.** Download [WoW-Ding-Linux-x86_64.tar.gz](https://github.com/aelder/wow-ding/releases/latest/download/WoW-Ding-Linux-x86_64.tar.gz), extract it somewhere you plan to keep it, and run `./wow-ding/wow-ding` from the extraction directory. Keep the executable together with its `_internal` folder. This build bundles Python, Tk and Pillow and targets glibc 2.36 or later. All Linux builds need an X11 or XWayland display, `secret-tool` and an unlocked desktop keyring that provides Secret Service.

1. Select the **World of Warcraft** folder inside your Wine or Proton prefix, or choose its **_forever_** directory containing **Wow.exe**. For a Steam installation, the prefix is usually under the Steam library’s `steamapps/compatdata/<id>/pfx/drive_c`. Use the Linux filesystem path shown by the folder picker.
2. Paste your Discord channel webhook and click **Install addon and connect**. Leave **Start the watcher at desktop login** checked to resume after sign-in. You can close setup while the watcher runs.
3. In WoW Forever, enter `/reload` and then `/ding ping`. The setup window shows when Discord accepts the test. If WoW cannot find the addon, restart the client and enable **Ding** in AddOns.

Reopen **WoW Ding** to change settings. **Disconnect** stops watching and removes the saved webhook, login entry and unmodified addon files. Then remove the package with `sudo dnf remove wow-ding` on Fedora or `sudo apt remove wow-ding` on Debian and Ubuntu. For the portable build, delete the extracted folder. Settings default to `~/.config/wow-ding/` and delivery history to `~/.local/state/wow-ding/`. The app honors `XDG_CONFIG_HOME` and `XDG_STATE_HOME`. For a local capture check, run `wow-ding --dry-run /path/to/Screenshots`.

## Get started on macOS

1. Download [WoW-Ding-macOS.zip](https://github.com/aelder/wow-ding/releases/latest/download/WoW-Ding-macOS.zip), unzip it, and drag **WoW Ding.app** into Applications. The universal app requires macOS 13 or later and runs on Apple silicon and Intel. This release uses an ad-hoc signature. If macOS asks for developer verification on first launch, follow [Apple’s first-open instructions](https://support.apple.com/en-us/102445).
2. Open **WoW Ding**, choose the World of Warcraft folder containing the `_forever_` Mac client, and paste your Discord channel webhook. Click **Install addon and connect**.
3. In WoW Forever, enter `/reload` and then `/ding ping`. The setup window shows when Discord accepts the test. If WoW does not recognize the command, restart the game and enable **Ding** in AddOns.
4. Close the window to keep watching. Use the bell in the menu bar to reopen settings or quit. Turn on **Open at login** in settings to resume after your next sign-in.

The app stores the webhook in your login Keychain. Settings and delivery history are in `~/Library/Application Support/WoW Ding/`. Each game folder and channel pairing has its own history. **Disconnect** stops delivery and removes the login item, saved webhook, and unmodified addon files. To uninstall, disconnect, quit from the bell menu, and move the app to the Trash. You can delete the local history separately.

## Get started on Windows

1. Download **WoW-Ding.msi** from the [latest release](https://github.com/aelder/wow-ding/releases/latest), or use the installer shared with you. Double-click it on a Windows 10 or 11 x64 PC with WoW Forever installed.
2. **WoW Ding** opens after installation. Check the detected game folder, paste a Discord channel webhook, and click **Install addon and connect**. To make a webhook, open the Discord text channel’s **Edit Channel → Integrations → Webhooks**, choose **New Webhook**, and click **Copy Webhook URL**. Creating one requires the channel’s Manage Webhooks permission.
3. In WoW Forever, enter `/reload` and then `/ding ping`. Look for a labeled test containing your character’s name and current level in Discord. The setup window confirms when Discord accepts it. You can then close setup. Future level-ups post automatically, including after your next Windows sign-in.

The MSI contains the addon, the watcher and Python. Each player supplies a webhook for their intended channel. Share the [installer download](https://github.com/aelder/wow-ding/releases/latest/download/WoW-Ding.msi) with friends.

### Settings and removal

Open **WoW Ding** from Start to change the game folder or webhook. Leave the webhook blank to reuse the saved one. The URL lives in Windows Credential Manager under **WoW Ding/Discord webhook**. Windows may show an unknown-publisher notice for the unsigned installer. Obtain the file from someone you trust.

If the game folder is empty or incorrect, click **Browse** and choose `World of Warcraft` or its `_forever_` folder. If the game is open during setup and the slash command is unknown, restart WoW and enable **Ding** in AddOns. If a test does not appear, check that the UI is visible and WoW can write to `_forever_\Screenshots`. The local-only `/ding test` command is available for capture diagnostics.

Use **Settings → Apps → Installed apps → WoW Ding → Uninstall** to remove the installer-managed app, startup shortcut, saved webhook and unmodified addon files. Local delivery history and screenshots remain on your PC. Discord lets you revoke the webhook by deleting it in the channel settings.

## Privacy and storage

- WoW saves a **full screenshot**, which can include chat, player names and the surrounding scene. Review or delete these files locally as you normally would. An unprocessed capture must still exist for the watcher to read it. Point the watcher at a trusted local directory. The checksum detects damage and accidental matches, and anyone able to write to that directory can construct a marker.
- The addon uses the event payload and standard UI functions. It reads the player’s base character name with `UnitName("player")` and the manual test level with `UnitLevel("player")`. The webhook sends the character name and level as text. Realm, account, screenshots, filenames and timestamps stay local. If the client restricts access to the name, a real event falls back to a level-only post and a manual ping is skipped.
- Live state is under `%LOCALAPPDATA%\WoWDing` on Windows. Setup selects a delivery database for the configured folder and channel. It holds the initial start time, event IDs (which include a capture timestamp), character names, levels, test flags, delivery status and retry state. It contains no screenshot or webhook token. Changing the destination starts a fresh history. To reset the history, stop the watcher and remove its state file. The next live start establishes a fresh cutoff.
- To disable, stop the watcher, remove the optional Startup shortcut, and disable **Ding** in WoW. Delete the webhook in Discord to revoke the URL.

## Compatibility and verification

Target: **WoW Forever 1.60.1, build 70840, interface 16001**. The installed Windows client matched the mirrored Blizzard UI source. Its generated event definition specifies a numeric first argument for `PLAYER_LEVEL_UP`. The client documents global `Screenshot()` and both screenshot result events. Blizzard’s own Edit Mode calls that global. [Build](https://github.com/Gethe/wow-ui-source/blob/5987a8e2304c1331346dc861d5ccacf4c510cf0f/version.txt) · [Level event](https://github.com/Gethe/wow-ui-source/blob/5987a8e2304c1331346dc861d5ccacf4c510cf0f/Interface/AddOns/Blizzard_APIDocumentationGenerated/UnitDocumentation.lua#L3830-L3838) · [Screenshot function](https://github.com/Gethe/wow-ui-source/blob/5987a8e2304c1331346dc861d5ccacf4c510cf0f/Interface/AddOns/Blizzard_APIDocumentationGenerated/ClientDocumentation.lua#L93-L97) · [Result events](https://github.com/Gethe/wow-ui-source/blob/5987a8e2304c1331346dc861d5ccacf4c510cf0f/Interface/AddOns/Blizzard_APIDocumentationGenerated/VideoDocumentation.lua#L164-L181) · [Edit Mode usage](https://github.com/Gethe/wow-ui-source/blob/5987a8e2304c1331346dc861d5ccacf4c510cf0f/Interface/AddOns/Blizzard_EditMode/Shared/EditModeDialogs.lua#L514)

On November 6, 2026, an in-game `/ding test` produced a 3840 × 2160 JPEG on this build. The running watcher reported level 42. The automated tests exercise the real addon event handler with a simulated level-up and check HTTP requests against a local server. A live Discord connection test also returned a confirmed message. A natural level-up remains a separate live acceptance check. Other WoW editions are outside the verified target. This independent project makes no claim of Blizzard approval. [Blizzard UI Add-On Development Policy](https://us.forums.blizzard.com/en/wow/t/ui-add-on-development-policy/24534)

## Development

### Linux

From the repository root, build the release packages in an x86-64 Debian 12 container and run the installed apps against a local HTTPS webhook fixture:

```sh
mkdir -p dist
docker build --platform linux/amd64 -f linux/Dockerfile -t wow-ding-linux-build .
docker run --rm --platform linux/amd64 --network none -v "$PWD:/src:ro" -v "$PWD/dist:/src/dist" wow-ding-linux-build ./linux/build.sh
docker run --rm --platform linux/amd64 --network none --add-host discord.com:127.0.0.1 -v "$PWD:/src:ro" wow-ding-linux-build ./linux/test.sh
```

On Fedora, install `rpm-build`, `git-core`, and `desktop-file-utils`, then run `./linux/build-rpm.sh` from a checkout with release tags. The script packages the source tag specified by `linux/wow-ding.spec` and writes `dist/WoW-Ding-Linux.rpm`.

### macOS

Build the universal app with Xcode or its Command Line Tools installed. Python is only used by the test harness. From the project folder:

```sh
./macos/build.sh
uv run --python 3.12 --with-requirements dev.txt ./macos/test.sh
```

The build produces `dist/WoW Ding.app` and `dist/WoW-Ding-macOS.zip`. The native tests render captures from the shipped Lua addon, compare Swift and Python marker decoding, install into a temporary game folder, check Discord requests with a simulated response, and restart the watcher with a pending delivery. For a live acceptance check, run the packaged app with a WoW Forever Mac client and use `/ding ping` in game.

### Windows

Use Python 3.12 for Windows x64 and the WiX 4.0.6 CLI (`dotnet tool install wix --version 4.0.6 --tool-path .tools`). From the project folder:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r dev.txt -r win.txt
.\.venv\Scripts\python.exe -m unittest discover -s tests -v
.\build.ps1 -Wix .\.tools\wix.exe
```

The resulting `dist\WoW-Ding.msi` is the shareable installer. Its version comes from the release tag on the checked-out commit, such as `v1.5.0`. On an untagged commit, pass it explicitly with `-Version 1.5.0`. Windows only upgrades an existing install when this version is higher. To test the CLI during development, run `.\.venv\Scripts\python.exe watch.py "path-to-Screenshots"` for a local dry run. Add `--send` for live delivery with a hidden webhook prompt. Each packaged release should also exercise an install, upgrade and uninstall, plus the packaged-app test using `WOWDING_EXE` on a Windows account with a saved webhook.

Each tile has side length equal to 1/96 of the UI height. The first tile is one cell inward from the top-left corner. Each eight-bit row encodes one byte. After eleven rows the next block starts immediately to the right. The header carries magic bytes `D6 39`, a type byte, level (1–255), four bytes of server time and two random bytes. Types `20` (named level-up) and `22` (named test ding) append a length byte and up to 48 UTF-8 bytes of character name. Legacy types `10` (level only) and `11` (local diagnostic) omit the name. All types end with CRC-8 (polynomial `07`, initial zero). Values here are hexadecimal for magic, types and polynomial. Integers are big-endian, with the most significant bit on the left. The addon waits two rendered frames before capture. The decoder samples tile interiors, checks contrast, signature, type, level and CRC, and accepts JPEG, PNG and TGA. A per-capture ID lets repeated images of one marker resolve to the same queued notification.

The test harness runs the shipped Lua in LuaJIT (or Lua 5.1 on macOS), draws the actual texture positions into images, and feeds them through the Python decoder. Tests also exercise capture queuing, failure and timeout cleanup, partial writes, restart recovery, diagnostic suppression and Discord error handling.
