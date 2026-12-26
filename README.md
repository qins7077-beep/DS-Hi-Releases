# DS Hi 官方发布与更新源

本仓库仅存放 **DS Hi 官方签名安装包（Release 资产）** 与 **应用内检查更新清单（`update.json`）**，不包含源码、密钥或私有提交历史。

## 最新版本

- 当前版本：`0.3.0-rc.4-r54`
- App 内更新主下载源（经验证）：https://aka.doubaocdn.com/s/JpnD2vxRkb
- GitHub 固定归档地址：https://github.com/qins7077-beep/DS-Hi-Releases/releases/download/v0.3.0-rc.4-r54/DS-Hi-0.3.0-rc.4-r54.apk
- SHA-256：`bf1b64640ead82ddc7a34c86990ed8cfb043bf698c0152533f82d5f9ec742a52`
- 文件大小：约 180.8 MB

## 说明

- App 默认从 `releases/latest/download/update.json` 静默检查更新（失败时回退 `main` 分支的 `update.json`）。
- r50 起更新器按「豆包/高速主源 → 现场测速选最优加速节点 → GitHub 固定地址直连」三层自动选择与跨源续传。
- 安装包签名证书固定（SHA-256 `2e85b83d0e9aa1e4487446c2bd72e2fcd1e61803b9cc5fa9723d2138b2f0bbf3`），App 端安装前会同时校验 SHA-256 与签名证书，任一层镜像都无法让包被篡改后通过校验。
