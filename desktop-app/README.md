# Windows 桌面应用

Tauri 2 原生宿主、Svelte 5 界面、随包 Python 与固定 QQ 网关。原生版不需要 Node、Python 开发环境或浏览器开发服务器。所有密钥、QQ 绑定与运行数据留在本机。

普通用户可按安装指南完成首次配置或覆盖升级。[1.1.0 中文安装包](https://github.com/LunarConcerto/Codex-QQ/releases/tag/app-v1.1.0) · [安装指南](../docs/install.md)

## 开发

在 Windows 安装 Node.js 24.14.0、Python 3.13、Rust GNU 与 MinGW UCRT GCC，使用系统 Edge / WebView2。`npm ci` 安装固定前端依赖，`npm run check`、`npm test`、`npm run build` 验证界面；测试不下载 Chrome。Rust 使用 `src-tauri/rust-toolchain.toml` 与 Cargo.lock。

从仓库根运行 `tools/build_desktop.ps1 -NoBundle` 检查 release 原生构建，完整安装包构建省略该参数。构建校验随包 Python 和固定网关并收集许可证。中文 NSIS 为当前用户安装，WebView2 缺失时由微软安装器处理。

签名使用 `TAURI_SIGNING_PRIVATE_KEY` 或当前 Windows 用户的加密签名材料。构建机依次读取 `%LOCALAPPDATA%\CodexQQSigning\LunarConcerto-CodexQQ.dpapi` 与 `%APPDATA%\CodexQQSigning\LunarConcerto-CodexQQ.dpapi`，核对发布公钥后使用。后者可在同一 Windows 用户下恢复本机签名材料。私钥和口令留在构建机。

## 验收和发行

界面、QQ 实际往返、安装回退、干净 Windows、原生 DPI 与真实登录自启分别保留验收证据。`--test-profile <绝对目录>` 隔离应用与 Codex 数据，仅用于验收；该参数错误时退出，不回退使用真实数据。`--health-check` 只验证安装资源，不证明 QQ 已连接。

原生更新只接受固定公钥签名且版本与签名绑定的应用安装包，拒绝降级；网关标签与应用 `app-v…` 标签分开。安装前等待任务、投递与配置事务安全，程序回退保留最新运行数据。窗口关闭进入托盘，“退出助手”才关闭所属服务。

`tools/package_desktop_release.py` 从同一安装包准备签名、哈希、许可证和中文说明。`tools/publish_desktop_release.py` 支持带 G1–G6 验收记录的完整发行。发布后回下载核对文件并验签。本分支从 GitHub 最新桌面发行的 latest.json 获取更新。从上游切换至本分支须手动安装一次。

手动运行 release-desktop.yml 生成安装器和验签程序。下载同一构建产物后，用 Tauri signer sign --app-version 绑定版本并离线签名，验证安装包与 latest.json 后发布。更新签名与 Windows Authenticode 独立。
