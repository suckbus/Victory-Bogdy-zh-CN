# 更新日志

## v2.7.0-zh.2 — 2026-12-27

引擎汉化更新到上游 **VIctory Bogdy 3.2.0（AMD）**；启动器仍是 2.7.0（补丁与附件字节不变）。新引擎需要启动器 2.7.0。

### 引擎（`engine-v3.2.0/`，对应上游标签 `v3.2.0` / 分支 `src/engine-v3.2.0`）

- `locales/zh-CN.json` 更新为 **776 条**（+15 条新增、8 条按 3.2.0 英文文案更新）：新增 F10 自定义分辨率（`menu.size.*`）、后台帧率上限、游戏音量、后台静音、加载倒计时（`splash.left_seconds` / `splash.left_minutes`）；去掉已不存在的 DLSS 相关表述，更新超分百分比等说明。
- 语言选项、F10 语言行、设置 schema、`bogdy-core` 语言数量断言同步加入 `zh-CN`；随包 `scripts/settings.schema.json` 在 3.2.0 基线上重新生成。
- 保留并验证 3.1.1 的中文排版修复：CJK 逐字换行与标点避头尾、位图网格双宽推进、提示条列宽按显示宽度；3.2.0 新 F10 菜单的显示页、超分与帧生成页、画面页等 10 个页面中文快照正常。
- 补丁 `engine-zh-v3.2.0.patch`（10 文件，+1116/−196）在干净 `v3.2.0` 源码树 `git apply --check` 通过；官方 `BUILD_AMD.ps1` 构建成功（本地提交 `6efe8a05`，`x86-64-v3`、`amd` profile）：`victory-amd.exe` 39,936,512 B，SHA-256 `e1e2dbc08191ef458885f6a4f0878973f582dede4fb4a1c4d182ef9718b4d59e`。
- 整包附件 `victory-amd-3.2.0-zh.zip`（含 exe、`build-info.json`、`SHA256.txt`、`LICENSE`、`shader-replace\`、`shader-replace-amd\`）：33,113,723 B，SHA-256 `7721918c143a999b1d4edbf24752df6050b6a2a6eb90e7b1b4caa56b2809fa9d`。
- 测试：全工作区测试除 2 个与本机环境相关、与汉化无关的上游用例外通过（`bogdy-gpu` 的 `cardmem` 显存预算断言、`bogdy-loader` 的 `minidump` 路径断言，与 3.1.1 本机已知情况相同）；`bogdy-gpu` 其余 1592 项、`bogdy-hle` 661 项等通过。

### 启动器（`launcher-v2.7.0/`）

- 无改动；附件仍为 `VIctory-Bogdy-Launcher.exe`（18,878,976 B，SHA-256 `5905194d…0a809`）。

### 已知事项

- 3.2.0 首次启动会重新准备着色器并可能较慢；存档与设置保留。
- 未做实机进游戏验证；以单元测试、官方构建脚本与 F10 多语言渲染快照为准，详见 `engine-v3.2.0/NOTES.md`。
- 启动器自更新默认开启：长期使用请在「设置」关闭「自动更新启动器」（`auto_update_off`）；NVIDIA 版本的已知限制同 `v2.7.0-zh.1`。

## 附件命名与文档调整（2026-12-27）

- Release 启动器附件统一为与目标一致的文件名 `VIctory-Bogdy-Launcher.exe`（v2.7.0-zh.1 由 `VIctory-Bogdy-Launcher-2.7.0-zh.exe` 改名，v2.5.0-zh.1 由 `VIctory-Bogdy-Launcher-2.5.0-zh.exe` 改名；文件内容与 SHA-256 不变，下载后直接覆盖即可）；引擎附件 `victory-amd-3.1.1-zh.zip` 名称不变。
- README 顶部新增作者 B 站行：`> 作者 B 站：[DDBirds](https://space.bilibili.com/192426856)`。
- README「许可与致谢」与 `THIRD_PARTY_NOTICES.md` 增加对 VIctory Bogdy 项目及贡献者、F2 Bogdy Menu 译者 xuanwoa 及上游贡献者的致谢。

## v2.7.0-zh.1 — 2026-12-26

适配上游 **Launcher 2.7.0 + NVIDIA v1.0** 的启动器汉化更新；AMD 引擎仍是 3.1.1 Deluxe，原有引擎汉化补丁与附件不变。

### 启动器（`launcher-v2.7.0/`，对应上游标签 `launcher-v2.7.0`）

- 保留 2.5.0 的 `zh-CN` 界面词典 **936 条**、`ERRORS_ZH` **79 条**、中文语言栏与设置 schema `zh-CN` 字段；按「不暴露原项目地址」原则的 4 处「项目网站」改写保留。
- 适配 2.7.0 的「跟随 Windows」语言检测：`zh*` 自动选 `zh-CN`，其余按上游 `es / fr / pt-BR / en` 规则回退；`zh-CN` 缺项回退英文，中文使用全角冒号。
- 2.7.0 新增的 **AMD | NVIDIA** 切换与 **NVIDIA 页面** 全部汉化：`nvidia.js` 新增 `zh-CN` 词典 **147 条**，覆盖开始游戏、设置、我的电脑、版本、存档、存储、Mod、手机、性能、新闻、错误弹窗等；NVIDIA 侧边栏语言栏新增「中文」按钮。
- `nvidia.rs` 的引擎语言白名单加入 `zh-CN`，把 `BOGDY_HOST_LANG=zh-CN` 传给 NVIDIA 引擎 CLI；NVIDIA 引擎（Coroq 1.5.1 修改版）自带 9 种语言含 `zh-CN`，本仓库未改动其源码。
- 同步更新上游源码扫描型测试（新增 `should_speak_chinese_with_the_engine`）；`cargo test --lib` **621 passed / 0 failed / 16 ignored**。
- 官方 `BUILD_LAUNCHER.ps1` 构建成功（commit `d2e37962`）：`VIctory-Bogdy-Launcher-2.7.0-zh.exe`，18,878,976 B，SHA-256 `5905194dd7feeebb25a0682c78b194f9385951cfdf4ef769364ebd078aa0a809`。
- 预览图更新为 AMD 版本页、AMD 性能页、NVIDIA 版本页 3 张（实际运行汉化版截图）。

### 引擎（`engine-v3.1.1/`）

- 无改动：上游 `src/engine-v3.1.1` 仍为 `9f3551c`，`victory-amd-3.1.1-zh.zip` 字节与 SHA-256 保持不变。

### 已知事项

- 启动器自更新默认开启：每次打开及每 4 小时检查新版，发现新版会用官方 exe 覆盖本地汉化版。长期使用请在启动器「设置」中关闭「自动更新启动器」（`auto_update_off`）。
- NVIDIA 更新说明（`Offer.notes`）上游仅提供西语 / 英语，中文环境下显示英文；NVIDIA 版引擎未在本机安装实测，`BOGDY_HOST_LANG=zh-CN` 的 CLI 中文标签待实机核验。
- 启动器为未签名构建，SmartScreen 可能提示。
- 未做实机进游戏验证；以单元测试、官方构建脚本与界面截图为准，详见各目录 `NOTES.md`。

## v2.5.0-zh.1 — 2026-12-25

首个版本：启动器 2.5.0 与引擎 3.1.1 内置菜单的简体中文汉化合并发布。

### 启动器（`launcher-v2.5.0/`）

- 新增完整 `zh-CN` 界面词典 **936 条**（与 `en` / `es` / `fr` / `pt-BR` 键集合一致，占位符一致），中文使用全角冒号「：」，缺项回退英文。
- 新增 `ERRORS_ZH` **79 条**错误提示中文匹配与文案。
- 语言栏在 ES / EN / PT / FR 之后新增「**中文**」按钮；中文 Windows 首次打开且无保存记录时自动使用简体中文。
- 后端设置 schema 新增 `zh-CN` 文本字段；F10 设置页语言选项扩为 `en / es / fr / zh-CN`，并补充选项中文显示名「简体中文」。
- 同步更新上游仓库自带的源码扫描型测试（语言份数、词典切分、全角冒号、多语言提示计数）。
- 按「不暴露原项目地址」原则，将中文文案中 4 处原项目域名改写为「项目网站」，不改变交互流程。

### 引擎内置菜单（`engine-v3.1.1/`）

- 新增 `locales/zh-CN.json` 简体中文语言包 **761 条**，覆盖 F10 设置菜单、F9 面板、加载 / 进度卡片、热键提示条、控制说明、状态与错误文案。
- 语言设置新增「简体中文」选项（`zh-CN`），F10 语言行显示为 English / Español / Français / 简体中文；中文 Windows 下「自动」跟随系统。设置 schema 随语言列表重新生成。
- 中文排版修复：
  - `bogdy-gpu/src/overlay/scene.rs`：`wrap()` 支持 CJK 逐字断行，逗号、句号、右括号等标点不落在行首，左括号不落在行尾。
  - `bogdy-gpu/src/overlay.rs`：位图网格面板按显示宽度推进，中文 / 全角字符占两格并拉宽字形。
  - `bogdy-gpu/src/overlay/note.rs`：提示条列宽改用 `display_width`。
- 保留上游 **F2 Bogdy Menu** 自带的 `zh-CN`，未改动。

### 已知事项

- **启动器自更新默认开启**：每次打开及每 4 小时检查新版，发现新版会用官方 exe 覆盖本地汉化版。长期使用请在启动器「设置」中关闭「自动更新启动器」，或自行改版本号 / 自建更新源。
- 启动器为自行构建的未签名 exe，SmartScreen 可能提示。
- 引擎中极少数原本只有西语 / 英语两分支的动态拼接状态提示（如多帧生成提醒、按键显示名）在中文环境下回退英文；日志与命令行输出、配置文件键名保持英文。
- 未做实机进游戏验证；以单元测试、官方构建脚本与 F10 菜单多语言渲染快照为准，详见各目录 `NOTES.md`。