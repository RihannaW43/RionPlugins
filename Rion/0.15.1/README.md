# Rion’s UI 0.15.1

Install or update through the RionPlugins Dalamud repository. Keep the standalone messenger disabled to avoid a duplicate /xim command.

## Chat
 
Minimal chat moves the current channel into the selector beside the input. Click to change channels. Native shortcuts such as /p still work. Hold Alt to reveal the scrollbar and original controls. Adjust the theme under Game chat. The previous zero background default migrates to 72% opacity.

Open /rw settings → Messenger for history, channels, notifications, appearance, fonts and translation. /xim opens this page. CWLS titles show the channel name. Hold Alt for conversation actions or to see the native game controls. Game chat → Minimal game chat restores the extra controls when switched off. The game still draws and handles the log, text selection, menus and input. New web links keep the redirect warning.

## Wardrobe

Open Settings → Personas to create personas and outfits with the carousel editors. Extra designs follow the base in list order. Enabled toggles apply last, on top of outfits. Use designs limited to the intended features. Removing a toggle reapplies your saved persona and outfit and can replace unsaved appearance changes. The Toggles side-wheel button belongs to the current persona.

## Studio

Open /rw studio or /rw props. Studio is added once to the action wheel. Configure its optional side-wheel button in Side wheel. Set an extra command and hotkey under Search. The setup module picker groups inventory tools under Inventory, gearsets under Character and travel, mounts, minions and emotes under Quick search.

Choose Add. Match a Penumbra mod to one unlocked emote or minion, give it a group and choose mod options. Save separate cards for each role. Click a card outside GPose to apply temporary settings to the active collection and request the action. Only your local character is controlled. Other users of the same collection may share its appearance. Set the minion to use this collection in Penumbra. Game restrictions still apply. Clear mod releases the temporary override without dismissing the minion. Use Edit or right-click to change a card.

The download icon writes the full mod to the local Exports folder. This uses Penumbra’s archive helper when available, with a compatible .pmp writer otherwise. The archive excludes .bak files and rejects linked files. Use Exports to open the folder. No mod or thumbnail is uploaded to GitHub by Studio.

New recordings use smoother downscaling and store full-colour PNG previews beside the GIF in a .frames directory. Keep these together when moving recordings. Pause the preview to frame a still. Older GIFs retain their original quality.

Browse for a picture or GIF. Photo and recording start after three seconds with the game in front. Video saves a silent Motion JPEG AVI and uses the matching GIF as the animated thumbnail. Recording captures 24 frames at a nominal 10 fps. The capture path appears in chat. These controls are also available for personas and outfits.

## Source and build

The combined release is distributed under GNU AGPL v3. See LICENSE.md and the third-party notices. Source is published alongside Rion.zip at https://github.com/RihannaW43/RionPlugins/tree/main/Rion/0.15.1

Modified 2026-12-30. Settings embedded, donation banner removed, simplified conversation titles. Based on NightmareXIV/XIVInstantMessenger 1.5.0.21. The embedded project uses Rion’s plugin lifetime, styling and visibility handling. NightmareUI uses the public world sheet for compatibility. ECommons 3.2.0.19 and ImageSharp 3.1.7 are included. Upstream projects retain their respective notices.

Use .NET SDK 10 and a Dalamud API 15 dev directory. From the extracted source run

    dotnet build Source/Rion.csproj -c Release -p:DalamudLib=PATH_TO_DALAMUD_DEV
    dotnet run --project Tests
    python pack.py

pack.py creates Rion.zip next to this file. It bundles the support assemblies, licences and Messenger images. Only Rion.dll is a Dalamud entry point.

Build and automated checks do not execute the FFXIV client. Test native tint, link clicks, /xim, incoming and outgoing tells, settings and window placement in game.
