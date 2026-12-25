<p align="right">
  <a href="./README.md">简体中文</a> | <strong>English</strong>
</p>

# RepoLens Releases

Binary release distribution repository for the RepoLens desktop app, hosting prebuilt installers and SHA-256 checksum manifests.

## Download & Install

Visit the [Releases page](https://github.com/imangoMah/RepoLens-releases/releases) to download the latest version for your platform:

### macOS (Apple Silicon `arm64`)

1. Download `RepoLens-*-macos-arm64.dmg`, open it, and drag `RepoLens.app` into **Applications**.
2. Builds are currently not notarized with a paid Apple Developer ID certificate. If macOS blocks launching a browser-downloaded build ("cannot be verified" or "is damaged"), run the following command once in Terminal to clear the quarantine attribute:

```bash
xattr -cr /Applications/RepoLens.app
```

### Windows (`x86_64`)

- Download `RepoLens-*-windows-x86_64.zip`, extract it, and run `RepoLens.exe`, or install using the matching `.msi` installer.

## Checksum Verification

Every release includes a `SHA256SUMS.txt` manifest so you can verify the SHA-256 integrity of downloaded packages before installing.
