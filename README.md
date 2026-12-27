# VIctory Bogdy 简体中文汉化（启动器 + F9 / F10 内置菜单）

给 **VIctory Bogdy** 的 Windows 启动器（`VIctory-Bogdy-Launcher.exe`）和引擎内置菜单（F10 设置菜单、F9 面板、加载卡片、热键提示条）做的简体中文汉化补丁 + 预编译程序。

> **非官方汉化。** 与 VIctory Bogdy 作者及原项目无关，不是官方发行版，也不包含任何游戏文件。问题请提到本仓库的 Issues，不要向原项目反馈。
>
> 本仓库**不提供原项目的仓库地址或克隆链接**；需要对应版本源码时，请通过原项目官方渠道获取。

> 作者 B 站：[DDBirds](https://space.bilibili.com/192426856)

说明：游戏内 **F2 Bogdy Menu** 的中文是上游自带的（`zh-CN`，翻译：xuanwoa 及上游贡献者）；本仓库没有改动它，覆盖的是**桌面启动器**和**引擎内置菜单**这两层。

## 版本对照

| 组件 | 对应版本 | 补丁 | 说明 | 预编译文件（Release 附件） |
|---|---|---|---|---|
| 启动器 `VIctory-Bogdy-Launcher.exe`（当前） | v2.7.0（AMD + NVIDIA 统一启动器） | [`launcher-v2.7.0/launcher-zh-v2.7.0.patch`](launcher-v2.7.0/launcher-zh-v2.7.0.patch) · 8 文件，+1208/−27 | [launcher-v2.7.0/NOTES.md](launcher-v2.7.0/NOTES.md) | `VIctory-Bogdy-Launcher.exe` · 18,878,976 B · `5905194d…0a809` |
| 启动器（历史版本） | v2.5.0 | [`launcher-v2.5.0/launcher-zh-v2.5.0.patch`](launcher-v2.5.0/launcher-zh-v2.5.0.patch) · 6 文件，+1048/−24 | [launcher-v2.5.0/NOTES.md](launcher-v2.5.0/NOTES.md) | 见 `v2.5.0-zh.1` Release |
| 引擎内置菜单 `victory-amd.exe`（当前） | engine-v3.2.0 | [`engine-v3.2.0/engine-zh-v3.2.0.patch`](engine-v3.2.0/engine-zh-v3.2.0.patch) · 10 文件，+1116/−196 | [engine-v3.2.0/NOTES.md](engine-v3.2.0/NOTES.md) | `victory-amd-3.2.0-zh.zip` · 33,113,723 B · 内含 `victory-amd.exe` 39,936,512 B · `e1e2dbc0…4d59e` |
| 引擎内置菜单（历史版本） | engine-v3.1.1 | [`engine-v3.1.1/engine-zh-v3.1.1.patch`](engine-v3.1.1/engine-zh-v3.1.1.patch) · 10 文件，+1097/−192 | [engine-v3.1.1/NOTES.md](engine-v3.1.1/NOTES.md) | 见 `v2.7.0-zh.1` Release |

启动器 2.7.0 合并了上游的 AMD | NVIDIA 双版本界面；AMD 引擎已更新到 3.2.0（需要启动器 2.7.0，旧版 3.1.1 仍在启动器版本列表中）。两部分的完整哈希、构建命令与验证记录见各自 `NOTES.md`。当前发布标签为合并版本 `v2.7.0-zh.2`（启动器 2.7.0 + 引擎 3.2.0）。

## 预览

启动器 2.7.0（汉化版实际运行截图，语言栏选「中文」，顶部可切换 AMD | NVIDIA）：

| AMD 版本页 | AMD 性能页 | NVIDIA 版本页 |
|---|---|---|
| ![版本页](launcher-v2.7.0/preview/版本页.png) | ![性能页](launcher-v2.7.0/preview/性能页.png) | ![NVIDIA 版本页](launcher-v2.7.0/preview/NVIDIA版本页.png) |

引擎 F10 设置菜单（1080p 实际渲染快照，AMD 3.2.0）：

| F10 显示页 | F10 画面页 |
|---|---|
| ![F10 显示](engine-v3.2.0/preview/F10-显示.png) | ![F10 画面](engine-v3.2.0/preview/F10-画面.png) |

## 安装

### 启动器

1. 备份原目录下的 `VIctory-Bogdy-Launcher.exe` → `VIctory-Bogdy-Launcher.exe.orig`。
2. 从 Release 下载附件 `VIctory-Bogdy-Launcher.exe`（文件名已改好，无需重命名），覆盖原目录下的 `VIctory-Bogdy-Launcher.exe`。
3. 启动后在语言栏选「中文」；中文 Windows 首次打开且无保存记录时会自动使用简体中文。
4. 顶部 **AMD | NVIDIA** 可切换版本；NVIDIA 版本页及切换界面已汉化，安装 NVIDIA 版后设置项由上游 NVIDIA 引擎（自带 `zh-CN`）提供中文标签。
5. **自更新提醒**：启动器默认每次打开及每 4 小时检查新版，一旦下载到新版会用官方 exe 覆盖本地汉化版。长期使用请在「设置」里关闭「自动更新启动器」（`auto_update_off`），或自行改版本号 / 自建更新源。
6. 回滚：把 `.orig` 改回原名即可。

汉化版为自编译的未签名 release 构建（官方 `BUILD_LAUNCHER.ps1` 流程），SmartScreen 可能提示；命令行参数、`config.json`、已安装版本与官方一致。

### 引擎内置菜单

1. 备份现有安装中的 `victory-amd.exe`、`build-info.json`、`SHA256.txt`、`shader-replace\`、`shader-replace-amd\`。
2. 解压 Release 附件 `victory-amd-3.2.0-zh.zip`，用其中文件替换上述项目（保持目录结构不变）。
3. 首次启动 3.2.0 会重新准备着色器（需要一段时间）；存档与设置保留。3.2.0 需要启动器 2.7.0（`v2.7.0-zh.1` / `v2.7.0-zh.2` 的启动器均可）。
4. 进游戏按 **F10 → 画面 → 语言**，选「**简体中文**」；或设置环境变量 `BOGDY_LANGUAGE=zh-CN`。中文 Windows 下「自动」跟随系统，默认即中文。
5. 回滚：还原备份文件即可。

## 汉化了什么 / 没汉化什么

- **启动器已汉化**：AMD 界面 936 条词条（导航、主页、设置、版本、存档、存储、Mod、我的电脑、性能、新闻等）、79 条错误提示、语言切换栏「中文」按钮、F10 设置页语言选项名、设置 schema 的 `zh-CN` 字段；2.7.0 新增的 AMD | NVIDIA 切换与 NVIDIA 页面 147 条词条（开始游戏、设置、我的电脑、版本、存档、存储、Mod、手机、性能、新闻、错误弹窗等），AMD 与 NVIDIA 语言栏均新增「中文」；中文全角冒号；语言检测跟随 Windows（含 `zh*` → `zh-CN`），中文 Windows 自动选中文。
- **启动器未汉化 / 已知限制**：窗口标题与部分品牌字样、底层系统 / 驱动 / 网络及 NVIDIA 引擎返回的英文报错、日志文件；配置键名与取值保持英文。NVIDIA 更新说明上游仅提供西语 / 英语，中文下显示英文。另有 4 条提示文案按「不暴露原项目地址」原则，把原项目域名改写为「项目网站」。启动器会把 `zh-CN` 传给 NVIDIA 引擎 CLI（`BOGDY_HOST_LANG=zh-CN`）以取得中文设置标签，但本机未安装 NVIDIA 版本，该项待实机核验。
- **引擎已汉化**：`locales/zh-CN.json` 776 条（3.2.0 新增 15 条、更新 8 条）—— 新 F10 设置菜单（分类、设置项及说明、取值、徽标、按键提示）、F9 面板、加载 / 进度卡片与倒计时、热键提示条、控制说明与状态文案；含 3.2.0 的自定义分辨率提示、后台帧率上限、游戏音量、后台静音等文案；语言设置新增「简体中文」，F10 语言行显示为 English / Español / Français / 简体中文；随包 schema 重新生成。
- **引擎排版修复**：`wrap()` 支持 CJK 逐字断行与标点避头尾；位图网格面板中文 / 全角按两列宽度推进并拉宽字形；提示条列宽按显示宽度计算。
- **引擎未汉化 / 已知限制**：极少数原本只有「西语 / 英语」两分支的动态拼接状态提示（如多帧生成提醒、按键显示名）在中文下回退英文；日志与命令行输出、配置键名保持英文。NVIDIA 引擎（Coroq 1.5.1 修改版）自带 9 种语言含 `zh-CN`，不在本仓库改动范围；F2 Bogdy Menu 的中文由上游自带，也不在本仓库范围。
- 未做实机进游戏验证；以单元测试、官方构建脚本与界面截图 / 多语言渲染快照为准。各目录 `NOTES.md` 有完整验证记录（引擎 3.2.0 全工作区测试除 2 个与本机环境相关、与汉化无关的上游用例外通过，详见 `engine-v3.2.0/NOTES.md`）。

## 从源码构建

构建方式完全跟随原项目官方脚本。请先通过原项目官方渠道获取对应版本源码树（启动器标签 `launcher-v2.7.0` / 引擎标签 `v3.2.0`、分支 `src/engine-v3.2.0`），再套用本仓库补丁：

```powershell
# 在获取到的上游源码根目录执行（补丁路径按本仓库实际位置填写）
git apply --whitespace=nowarn <本仓库路径>\launcher-v2.7.0\launcher-zh-v2.7.0.patch
git add -A; git commit -m "zh-CN"
pwsh scripts\BUILD_LAUNCHER.ps1 -Work C:\vbuild -Out <输出目录>
```

```powershell
git apply --whitespace=nowarn <本仓库路径>\engine-v3.2.0\engine-zh-v3.2.0.patch
pwsh scripts\BUILD_AMD.ps1
```

要点：

- 启动器构建脚本要求工作区已提交（`git status` 干净）；`-Work` 不要放在含用户名的目录（默认 `C:\vbuild` 即可），否则个人路径检查会拒绝产物。
- 引擎脚本默认 `x86-64-v3`、`amd` profile（fat LTO），产物在 `build\artifacts\<commit>-x86-64-v3-<时间>\`。
- 修改设置表 / 语言包标签后重新生成随包 schema：`$env:BOGDY_WRITE_SCHEMA="1"; cargo test -p bogdy-hle --lib the_shipped_schema_is_the_tables; Remove-Item Env:BOGDY_WRITE_SCHEMA`。

## 目录结构

```
Victory-Bogdy-zh-CN/
├─ launcher-v2.7.0/
│  ├─ launcher-zh-v2.7.0.patch    启动器汉化补丁（8 个文件，含 NVIDIA 页面 147 条）
│  ├─ NOTES.md                    汉化范围、哈希、安装 / 回滚、验证记录
│  └─ preview/                    启动器中文界面截图（AMD 版本页、AMD 性能页、NVIDIA 版本页）
├─ launcher-v2.5.0/               启动器 2.5.0 历史版本（补丁、说明、2 张预览）
├─ engine-v3.2.0/
│  ├─ engine-zh-v3.2.0.patch      引擎 3.2.0 汉化补丁（10 个文件，776 条语言包与 CJK 排版修复）
│  ├─ locales/zh-CN.json          简体中文语言包源文件（776 条）
│  ├─ NOTES.md
│  └─ preview/                    3.2.0 F10 菜单中文渲染快照（显示页、画面页）
├─ engine-v3.1.1/                 引擎 3.1.1 历史版本（补丁、说明、语言包、2 张预览）
├─ CHANGELOG.md
├─ THIRD_PARTY_NOTICES.md
├─ LICENSE                        GPL-3.0（全文，随上游许可）
└─ .gitignore                     忽略 exe / pdb / zip 与构建目录
```

## 发布 Release 时的清单

- 标签：`v2.7.0-zh.2`（启动器 2.7.0 + 引擎 3.2.0 内置菜单合并版本）。
- 附件：`VIctory-Bogdy-Launcher.exe`、`victory-amd-3.2.0-zh.zip`。
- Release 说明中写明两个附件的 SHA-256、安装说明与对应源码（上游对应版本源码 + 本仓库补丁 + 上述构建命令），满足 GPL-3.0 对二进制发布「提供对应源码」的要求。

## 许可与致谢

- **致谢**：感谢 VIctory Bogdy 项目及其贡献者提供的启动器与引擎源码；感谢 **F2 Bogdy Menu** 简体中文翻译者 xuanwoa 及上游贡献者。
- 本汉化补丁为 VIctory Bogdy 的衍生作品，随上游采用 **GPL-3.0-or-later**，见 [`LICENSE`](LICENSE)；上游代码与资源版权归 VIctory Bogdy 项目及其贡献者所有。
- **F2 Bogdy Menu** 的简体中文（`zh-CN`）由上游提供，翻译署名：xuanwoa 及上游贡献者。
- 中文字体使用 Windows 系统自带的 Segoe UI、微软雅黑（Microsoft YaHei）等，不随仓库 / 预编译程序分发任何字体文件。
- 其他第三方组件与完整声明见 [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md)。

---

### English summary

Unofficial Simplified Chinese localization for **VIctory Bogdy**: the Windows launcher (`VIctory-Bogdy-Launcher.exe`, v2.7.0 with the unified AMD | NVIDIA switch and NVIDIA pages) and the AMD engine's in-game menus (F10 settings menu, F9 panel, loading cards, hotkey notices; engine-v3.2.0). Patches target the corresponding upstream source trees (obtain them through the original project's official channels; this repository intentionally does not link to the original repository). The current `v2.7.0-zh.2` Release attaches `VIctory-Bogdy-Launcher.exe` and `victory-amd-3.2.0-zh.zip`; earlier `v2.7.0-zh.1` and `v2.5.0-zh.1` Releases keep the older engine/launcher builds. The launcher auto-updater will overwrite the localized launcher, so turn off automatic launcher updates before using it. The NVIDIA engine (a modified Coroq 1.5.1) already ships its own nine-language catalogs including `zh-CN` and is not modified here; the localized launcher passes `BOGDY_HOST_LANG=zh-CN` to its CLI. The F2 Bogdy Menu already ships a Simplified Chinese catalog upstream (translation by xuanwoa and upstream contributors) and is not modified here. Licensed under GPL-3.0-or-later, same as upstream. Not affiliated with the VIctory Bogdy project.