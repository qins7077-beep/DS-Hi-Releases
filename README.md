# DS Hi 官方发布与更新源

本仓库仅存放 **DS Hi 官方签名安装包（Release 资产）** 与 **应用内检查更新清单（`update.json`）**，不包含源码、密钥或私有提交历史。

## 最新版本

- 当前版本：`0.3.0-rc.4-r48`
- 固定下载地址：https://github.com/qins7077-beep/DS-Hi-Releases/releases/download/v0.3.0-rc.4-r48/DS-Hi-0.3.0-rc.4-r48.apk
- SHA-256：`37f1c6682de85f4e32a468b0fd1f8368f287248f231025ceaeb368b41e351df4`
- 文件大小：约 180.7 MB

## 说明

- App 默认从 `releases/latest/download/update.json` 静默检查更新（失败时回退 `main` 分支的 `update.json`）。
- 安装包签名证书固定（SHA-256 `2e85b83d0e9aa1e4487446c2bd72e2fcd1e61803b9cc5fa9723d2138b2f0bbf3`），App 端安装前会同时校验 SHA-256 与签名证书。
