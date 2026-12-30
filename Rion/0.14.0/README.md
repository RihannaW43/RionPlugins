# Rion’s UI 0.14.0

One Dalamud API 15 installation includes XIV Instant Messenger by NightmareXIV. Install through RionPlugins. Disable standalone XIV Instant Messenger first to avoid a duplicate /xim command. If another plugin already owns /xim, Rion leaves it alone.

## Chat

Use /rw chat to enable the game chat skin and integrated Messenger. The native chat log handles selection, Ctrl+C, channels, game links and player menus. Rion tints the existing controls. Click a new web link to see the five-second redirect warning. Choose Cancel or press Escape to stop it. Messenger has its own link preferences.

Use /xim for Messenger settings, logs, sounds, fonts, tabs and conversation windows. Use /rw tell with a selected player. If you disable and re-enable the integrated service, reload Rion in Dalamud to restart it. Messenger uses its own storage. The previous Rion chat files and standalone XIM data are left alone and are not imported.

## Wardrobe

Search the settings sidebar, choose Personas and select Add persona. Use current to capture your look. Shortcuts and groups are optional. Choose a base and optional title, then save. For an outfit choose a design or capture, set a name and groups, then save. Mod associations expand separately. The outfit archive, diagnostic monitor and HUD layout editor are retired. Last outfit restoration remains available.

## Source and build

The combined release is distributed under GNU AGPL v3. See LICENSE.md and the third-party notices. Source is published alongside Rion.zip at https://github.com/RihannaW43/RionPlugins/tree/main/Rion/0.14.0

Modified 2026-12-30. Based on NightmareXIV/XIVInstantMessenger 1.5.0.21. The embedded project uses Rion’s plugin lifetime, styling and visibility handling. NightmareUI uses the public world sheet for compatibility. ECommons 3.2.0.19 and ImageSharp 3.1.7 are included. Upstream projects retain their respective notices.

Use .NET SDK 10 and a Dalamud API 15 dev directory. From the extracted source run

    dotnet build Source/Rion.csproj -c Release -p:DalamudLib=PATH_TO_DALAMUD_DEV
    dotnet run --project Tests
    python pack.py

pack.py creates Rion.zip next to this file. It bundles the support assemblies, licences and Messenger images. Only Rion.dll is a Dalamud entry point.

Build and automated checks do not execute the FFXIV client. Test native tint, link clicks, /xim, incoming and outgoing tells, settings and window placement in game.
