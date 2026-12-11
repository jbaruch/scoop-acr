# ACR Scoop bucket

Install the Agentic Context Registry CLI on Windows x64 with Scoop:

```powershell
scoop bucket add acr https://github.com/jbaruch/scoop-acr
scoop install acr/acr
acr version --json
```

The manifest pins the SHA-256 of the official ACR release ZIP. This bucket is temporary while [WinGet catalog submission #498706](https://github.com/microsoft/winget-pkgs/pull/498706) is pending. It will be retired once installation from the default WinGet catalog is verified.

The manifest updates automatically: the Excavator GitHub Actions workflow checks for new ACR releases every four hours and commits the new version and hash.
