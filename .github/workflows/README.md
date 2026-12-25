# GitHub Actions iOS build

这个工作流在 macOS runner 上构建 OpenMinis 源码，并上传未签名 IPA，之后用你的签名工具（AltStore、SideStore、Apple Developer 证书等）签名安装。

在 GitHub 仓库的 Actions 页面手动运行 `Build OpenMinis iOS IPA`。项目构建时间长，Runner 超时可调整为 180 分钟。
