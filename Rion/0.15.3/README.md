# Rion’s UI 0.15.3

Install or update through the RionPlugins Dalamud repository.
 
Run /rw setup, choose features and select Start my guide. Each enabled module gets its own settings page and guidance, including creating a persona, first outfit, action and shortcut. Use Add or change features to revisit your selection. Messenger settings are in /rw settings. Inventory tools are part of Inventory, gearsets part of Character, and aliases part of Side wheel. Quick Search and its travel, mount, minion and emote search modules are removed; wardrobe search and Studio remain.

## Chat
 
Minimal chat keeps the input right edge aligned and themes native tabs. Click the plain channel name to change modes. Hold Alt for original controls. Mouse-wheel scrolling and native commands remain available.

Open /rw settings → Messenger for history, channels, notifications, appearance, fonts and translation. CWLS titles show the channel name. Hold Alt for conversation actions or to see the native game controls. Game chat → Minimal game chat restores the extra controls when switched off. The game still draws and handles the log, text selection, menus and input. New web links keep the redirect warning.

## Wardrobe

Open Settings → Personas to create personas and outfits with the carousel editors. Right-click a persona in the carousel to edit it. Last outfits are saved independently for each character and persona; the explicitly fixed-outfit choice still overrides the last outfit. Extra designs follow the base in list order. Enabled toggles apply last, on top of outfits. Use designs limited to the intended features. Removing a toggle reapplies your saved persona and outfit and can replace unsaved appearance changes. The Toggles side-wheel button belongs to the current persona.

### Toggles

In Edit persona select Manage toggles. Add a preset or custom group, choose Only one active for exclusive variants such as hair, or leave it unchecked for layered accessories. Add a toggle, select a Glamourer design, and choose Equipment, Appearance or Both. Move toggles between groups and adjust their application order. Existing ungrouped toggles are retained under Other.

Open Toggles from the side wheel or type /rw toggles. Choose Wheel for a radial menu with group submenus, or On character for body-area callouts. The callouts follow the logged-in player and camera using projected body-height anchors, not exact animation bones. Adjust each group's body area, side and vertical offset in the editor. Hover to highlight; scroll to browse its variants; click to turn a toggle on or off. Layered groups display multiple stacked entries and paginate when needed. Right-click a label to edit its group. Escape or × closes the overlay. The visible callouts have individual input regions rather than a fullscreen input window.

Selecting a toggle restores the preceding clean appearance as needed, then reapplies the enabled layers in order. Removing a toggle also reapplies saved base and outfit design associations; use saved designs limited to the affected features. Linked mods not explicitly managed by those designs may need their own off state.

### Appearance priority

Give Rion priority over Glamourer automation is enabled by default (Settings → Review). Rion applies the appearance using its own Glamourer state-lock key, re-applies the selected outfit after a job change or a lost lock, and releases its own lock when disabled, on logout or unload. This may prevent manual changes through Glamourer while the setting is enabled. Rion never unlocks a state owned by another plugin. For manual Glamourer editing, turn priority off and re-enable it afterwards. Use /rw repair to reapply the selected outfit.

Customize+ uses a temporary profile targeted directly to the local player, rather than depending on the source profile's saved character assignment. The persona profile and optional outfit extra are combined, with the extra winning shared bone settings. Rion disables competing saved profiles referenced by personas/outfits or assigned to the current character when managing C+. Other profiles not involved in the wardrobe or currently logged-in character are left alone. The source profile's character bindings are not rewritten. A temporary profile replaces an existing temporary override on the same actor; the one created by Rion is removed on logout/unload.

## Studio

Open Studio with /rw studio or /rw props. Set an optional command and shortcut under Studio. Right-click a saved card and choose Add to action wheel. The Studio submenu follows the card group. 

Choose Add. Match a Penumbra mod to one unlocked emote or minion, give it a group and choose mod options. Save separate cards for each role. Click a card outside GPose to apply temporary settings to the active collection and request the action. Only your local character is controlled. Other users of the same collection may share its appearance. Set the minion to use this collection in Penumbra. Game restrictions still apply. Clear mod releases the temporary override without dismissing the minion. Use Edit or right-click to change a card.

The download icon writes the full mod to the local Exports folder. This uses Penumbra’s archive helper when available, with a compatible .pmp writer otherwise. The archive excludes .bak files and rejects linked files. Use Exports to open the folder. No mod or thumbnail is uploaded to GitHub by Studio.

Animated previews decode into a single retained, padded frame atlas; the frame is selected with its original timing instead of replacing the GPU texture every frame. The cache is bounded to eight atlases, each at most 16 MiB, with idle eviction and two concurrent decodes. Generated recordings retain full-colour PNG frames beside the GIF in a .frames directory; keep these together when moving recordings. Pause the preview to frame a still. Older damaged GIFs cannot recover image detail that was not recorded.

Browse for a picture or GIF. Photo and Gif recording start after three seconds with the game in front. Gif records directly from the game viewport before ImGui rendering, rejects black frames and retries them, and uses a full-colour preview with a portable GIF. It also attempts to save a silent Motion JPEG AVI alongside it. Recording captures 24 frames at a nominal 10 fps. The GIF path appears in chat. These controls are also available for personas and outfits.

## Source and build

The combined release is distributed under GNU AGPL v3. See LICENSE.md and the third-party notices. The corresponding source is published alongside Rion.zip at https://github.com/RihannaW43/RionPlugins/tree/main/Rion/0.15.3

Modified 2026-12-30. Settings embedded, donation banner removed, simplified conversation titles. Based on NightmareXIV/XIVInstantMessenger 1.5.0.21. The embedded project uses Rion’s plugin lifetime, styling and visibility handling. NightmareUI uses the public world sheet for compatibility. ECommons 3.2.0.19 and ImageSharp 3.1.7 are included. Upstream projects retain their respective notices.

Use .NET SDK 10 and a Dalamud API 15 dev directory. From the extracted source run

    dotnet build Source/Rion.csproj -c Release -p:DalamudLib=PATH_TO_DALAMUD_DEV
    dotnet run --project Tests
    python pack.py

pack.py creates Rion.zip next to this file. It bundles the support assemblies, licences and Messenger images. Only Rion.dll is a Dalamud entry point.

Build and automated checks do not execute the FFXIV client. Test native chat tint, channel label/dropdown and input resizing, link clicks, Messenger, incoming and outgoing tells, settings and window placement in game. Test persona changes and job changes with Glamourer automation enabled, profile changes and relogging to a different character with Customize+, Studio emotes/minions, toggle wheel/character callout mouse and camera behaviour, and GPU recording/playback on a live client. The automated tests cover group exclusivity, layer order, saved membership, callout spacing, atlas bounds, colours, padding and timing.
