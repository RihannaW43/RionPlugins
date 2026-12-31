# Rion's UI testing and stable release channels

The existing Dalamud repository URL stays unchanged:
https://raw.githubusercontent.com/RihannaW43/RionPlugins/main/repo.json

## Testing-first policy
1. Develop each new version on the `testing` branch. Use a unique, monotonically increasing four-part assembly version (for example 0.15.6.0, then 0.15.6.1 if revised).
2. Build against the matching Dalamud API, run regression checks, and verify the ZIP manifest and assembly versions agree. Keep the corresponding source ZIP beside the binary in `Rion/<version>/` on the testing branch.
3. After build/test verification, update ONLY the Rion entry's testing fields in `main/repo.json`: TestingAssemblyVersion, TestingDalamudApiLevel, TestingChangelog, DownloadLinkTesting (pointing at the versioned testing-branch ZIP). The shared repository index is the sole exception to the no-main-before-approval rule; stable AssemblyVersion, DownloadLinkInstall, DownloadLinkUpdate, Changelog and stable code remain unchanged. IsTestingExclusive stays false. The testing version must be higher than stable.
4. In Dalamud, opt in via the plugin's “Receive plugin testing versions” option. Refresh the installer and update to the testing build. Test actual in-game functionality. Back up user settings when necessary and maintain downgrade compatibility.
5. Only after explicit user approval, promote the exact tested source and binary to main (do not rebuild different bits), update stable manifest fields, and reset testing metadata to the stable version unless another separately approved beta exists. Never merge/publish new program changes to main automatically.
6. If a beta fails, fix it on testing with a higher assembly version; or withdraw the testing manifest entry (return its fields to the stable version) if needed. Stable users stay on the previous approved release.

Initial stable baseline: 0.15.5.0. No newer beta has been advertised yet.
