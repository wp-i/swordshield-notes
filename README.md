# 剑盾纪事

Windows 桌面上的双栏任务看板。「剑」放想主动推进的事，「盾」放要持续守住的事。任务、顺序和移除历史都保存在本机。

[下载 Windows x64 安装包](https://github.com/wp-i/swordshield-notes/releases/latest) · [使用方法](#使用方法) · [界面预览](#界面预览)

## 界面预览

| 主看板 | 移除历史 |
| --- | --- |
| ![剑盾纪事双栏任务看板](artifacts/readme-board-current.png) | ![剑盾纪事移除历史](artifacts/readme-history-current.png) |

## 下载与安装

前往 [Releases](https://github.com/wp-i/swordshield-notes/releases/latest) 下载 v0.1.0 的 `Sword-Shield-Chronicle_0.1.0_x64-setup.exe`，双击安装即可。

当前为早期预览版，仅提供 Windows 10/11 x64 安装包。安装包尚未购买代码签名证书，Windows 可能显示来源提示；请只从本仓库 Release 下载并核对发布页哈希。

安装包会为当前用户创建桌面快捷方式和开始菜单入口，并默认加入当前用户的开机启动项。桌面快捷方式是关闭这个无任务栏、无托盘组件后的主要重新启动入口，因此安装器会检查它是否真实创建成功。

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

需要 Node.js、Rust stable、Microsoft C++ Build Tools 和 WebView2。

```bash
npm ci
npm run tauri dev
```

常用检查：

```bash
npm test
npm run build
cargo test --manifest-path src-tauri/Cargo.toml
npm run tauri build
```

生成的 NSIS 安装包位于 `src-tauri/target/release/bundle/nsis/`。

## 隐私

剑盾纪事不需要注册账号，也不会主动联网同步任务。应用数据保存在 Tauri 应用标识对应的本地数据目录中。WebView2 缺失时，Windows 安装流程可能需要联网获取运行环境。

## 参与贡献

欢迎提交 Bug、Windows 交互验证记录和聚焦于现有产品边界的改进。开始前请阅读 [CONTRIBUTING.md](CONTRIBUTING.md)。涉及窗口层级、焦点、拖拽、缩放或透明效果的修改，请附真实 Windows 截图或录屏。

## 许可证与素材

源代码和仓库内原创视觉资产以 [MIT License](LICENSE) 发布。直接依赖及其许可证见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。项目没有打包任何第三方游戏图片、音频、商标或特效素材。
