<p align="right">
  <strong>简体中文</strong> | <a href="./README.en.md">English</a>
</p>

# RepoLens Releases

RepoLens（阅迹）桌面版安装包发布仓库，仅提供预编译二进制安装包与 SHA-256 校验清单。

## 下载与安装

前往 [Releases 页面](https://github.com/imangoMah/RepoLens-releases/releases) 下载对应平台的最新版本：

### macOS (Apple Silicon `arm64`)

1. 下载 `RepoLens-*-macos-arm64.dmg`，打开后将 `RepoLens.app` 拖入 **应用程序（Applications）**。
2. 当前版本未配置付费 Apple 公证证书。如果通过浏览器下载后打不开（macOS 提示“无法验证开发者”或“已损坏”），在终端执行一次清除隔离属性命令即可：

```bash
xattr -cr /Applications/RepoLens.app
```

### Windows (`x86_64`)

- 下载 `RepoLens-*-windows-x86_64.zip` 解压后直接运行 `RepoLens.exe`，或下载同名 `.msi` 安装包进行安装。

## 完整性校验

每个版本均附带 `SHA256SUMS.txt`，可在安装前核对安装包的 SHA-256 校验值。
