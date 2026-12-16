# 剑盾纪事

一款像素风的 Windows 桌面任务看板。「剑」放想主动推进的事，「盾」放要持续守住的事。看板平时留在普通窗口下方，编辑文字时才获取焦点。任务、顺序和移除历史都保存在本机。

[下载 Windows x64 预览版](https://github.com/wp-i/swordshield-notes/releases/tag/v0.1.0) · [界面预览](#界面预览) · [使用方法](#使用方法) · [从源码运行](#本地运行)

## 界面预览

| 主看板 | 移除历史 |
| --- | --- |
| ![剑盾纪事双栏任务看板](artifacts/readme-board-current.png) | ![剑盾纪事移除历史](artifacts/readme-history-current.png) |

## 下载与安装

1. 打开 [v0.1.0 发布页](https://github.com/wp-i/swordshield-notes/releases/tag/v0.1.0)，下载 `Sword-Shield-Chronicle_0.1.0_x64-setup.exe`。预览版仅提供 Windows 10/11 x64 安装包。
2. 安装包尚未签名，Windows 可能显示来源提示。可在下载目录打开 PowerShell，运行下方命令，将输出的 `Hash` 与发布页的 SHA256 核对，确认一致后再双击安装。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\Sword-Shield-Chronicle_0.1.0_x64-setup.exe
```

首次安装默认启用当前用户的开机启动。看板没有任务栏或托盘入口，关闭后可通过桌面快捷方式或开始菜单重新打开。

[安装包对应的使用说明](https://github.com/wp-i/swordshield-notes/blob/v0.1.0/README.md)与当前开发版有差异。上方截图来自 `main` 分支。长标题滚动提示、多行编辑和桌面快捷方式检查等[后续改动](https://github.com/wp-i/swordshield-notes/compare/v0.1.0...main)尚未包含在 v0.1.0 安装包中。如需体验，请[从源码运行](#本地运行)。

## Windows 兼容性

| 环境 | 当前验证状态 |
| --- | --- |
| Windows 10 x64 | 已完成原生窗口运行、桌面层级、非激活显示和安装包回归验证 |
| Windows 11 x64 | 已完成 NSIS 安装包的安装、启动、桌面快捷方式和基础使用验证 |
| Windows 11 ARM64 | 暂无原生安装包，也未完成验证 |

Windows 11 的结论仅覆盖已执行的 x64 安装包路径，不代表 ARM64 或所有企业安全策略环境已经通过。若桌面目录中存在快捷方式但桌面没有显示图标，请同时检查 Windows 的“显示桌面图标”设置。

## 使用方法

1. 在剑或盾所在栏输入任务，按 `Enter` 添加。
2. 双击任务标题进行编辑。
3. 拖动卡片调整顺序，或拖到另一栏切换分组。
4. 第一次点击卡片右侧斩击按钮进入确认状态，再次点击完成移除。
5. 右上角历史按钮显示或隐藏只读移除历史。
6. 点击最小化按钮进入单 Logo 模式，点击 Logo 恢复看板。

## 技术栈

- Tauri 2 / Rust：Windows 窗口行为、单实例与原生安装包
- React 19 / TypeScript / Vite：界面与交互
- SQLite / rusqlite：本地持久化的唯一数据源
- dnd-kit：任务排序与跨组拖拽

窗口控制、领域状态和持久化分别维护边界，React 组件只消费快照并提交命令，不作为第二份数据源。

## 本地运行

建议使用与 CI 一致的 Node.js 22（最新补丁版）。另需 npm、Rust 稳定版、Microsoft C++ 生成工具和 WebView2。已下载源码可直接在仓库根目录从 `npm ci` 开始。

```powershell
git clone https://github.com/wp-i/swordshield-notes.git
Set-Location swordshield-notes
npm ci
npm run tauri dev
```

需要保存任务时，请使用上面的桌面启动命令。单独运行 `npm run dev` 可以在浏览器预览看板，但任务只保存在内存中，刷新页面后会清空。

常用检查：

```powershell
npm test
npm run build
cargo test --manifest-path src-tauri/Cargo.toml
npm run tauri build
```

生成的 NSIS 安装包位于 `src-tauri/target/release/bundle/nsis/`。

## 隐私

剑盾纪事不需要注册账号，也不会主动联网同步任务。Windows 下的数据库通常位于 `%APPDATA%\com.swordshieldnotes.desktop\board.sqlite3`。WebView2 缺失时，Windows 安装流程可能需要联网获取运行环境。

## 参与贡献

欢迎提交 Bug、Windows 交互验证记录和聚焦于现有产品边界的改进。开始前请阅读 [CONTRIBUTING.md](CONTRIBUTING.md)。涉及窗口层级、焦点、拖拽、缩放或透明效果的修改，请附真实 Windows 截图或录屏。

## 许可证与素材

源代码和仓库内原创视觉资产以 [MIT License](LICENSE) 发布。直接依赖及其许可证见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。项目没有打包任何第三方游戏图片、音频、商标或特效素材。
