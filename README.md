# Scoop bucket for apphound

[apphound](https://github.com/michelsalib/apphound) finds how a program was installed, where it lives,
which version it is, and how to update it.

```powershell
scoop bucket add apphound https://github.com/michelsalib/scoop-apphound
scoop install apphound/apphound
```

This installs the standalone `apphound.exe` from the GitHub release. Update with `scoop update apphound`.
For PowerShell completion, save the script next to your profile and load it from there:

```powershell
apphound completion powershell > "$(Split-Path $PROFILE)\apphound.ps1"
Add-Content $PROFILE '. "$PSScriptRoot\apphound.ps1"'
```

`bucket/apphound.json` is generated for each release by `scripts/packages.ts` in the apphound
repository, from the release's `SHA256SUMS`.
