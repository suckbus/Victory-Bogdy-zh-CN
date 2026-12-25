# 引擎内置菜单汉化说明（engine-v3.1.1）

对应上游：VIctory Bogdy 引擎 **3.1.1**（原项目 `engine-v3.1.1` 分支提交 `9f3551c` 的源码树）。
补丁文件：`engine-zh-v3.1.1.patch`（10 个文件，+1097 / −192，含新建语言包与重新生成的设置 schema）。

## 改了什么

- **`locales/zh-CN.json`（新增，761 条）**
  - `tag: "zh-CN"`、`name: "简体中文"`，别名 `zh`、`zh-Hans`、`zh-Hans-CN`、`zh-SG`（匹配时下划线会规范成连字符）。
  - 覆盖 F10 设置菜单（分类、设置行标签、说明段落、取值、徽标、按键提示）、F9 性能面板、加载 / 进度卡片、热键提示条、控制说明与状态文案。
  - 占位符集合与 `en` 语言包完全一致，键集合完全一致（由 `bogdy-core` 的 i18n 测试校验）。
  - 源文件同时放在 [`locales/zh-CN.json`](locales/zh-CN.json) 便于单独取用。
- **语言选项**
  - `crates/bogdy-game/src/settings.rs`：语言设置说明补充简体中文，`choices` 新增 `zh-CN`。
  - `crates/bogdy-hle/src/settings/menu.rs`：F10 语言行显示名 `en → English`、`es → Español`、`fr → Français`、`zh-CN → 简体中文`；测试名单与快照测试加入 `zh-CN`。
  - `crates/bogdy-hle/src/settings/source.rs`：设置 schema 的 `LANGUAGES` 由 `["en","es"]` 扩为 `["en","es","zh-CN"]`，分组标签改为按 `LANGUAGES` 全量生成（原为硬编码 en/es）。
  - `scripts/settings.schema.json`：随包 schema 重新生成，分组标签含 `zh-CN`。
- **中文渲染 / 排版适配**（原代码按只含空格的拉丁文本设计）
  - `crates/bogdy-gpu/src/overlay/scene.rs`：`wrap()` 支持 CJK 逐字断行；中文标点避头尾（逗号、句号、右括号等不落行首，左括号不落行尾）；拉丁文本行为不变；新增单测 `wrap_breaks_chinese_between_characters`。
  - `crates/bogdy-gpu/src/overlay.rs`：位图网格面板（游戏内热键提示条等）按显示宽度推进列：中文 / 全角占 2 格、字形宽度同步拉宽，避免重叠或错位。
  - `crates/bogdy-gpu/src/overlay/note.rs`：提示条面板列宽改用 `display_width`（中文按 2 列计算）。
- **测试**
  - `crates/bogdy-core/src/i18n.rs`：内置语言包数量断言 3 → 4。
  - `crates/bogdy-game/tests/settings_golden.rs`：V2.5.0 黄金表测试把 language 行加入「说明文案已重写」名单，并把新增的 `zh-CN` 选项加入新增选项遮罩（其余字段仍与 V2.5.0 对齐）。

## 没汉化什么 / 已知限制

- 极少数原本只有「西语 / 英语」两分支的动态拼接状态提示（例如 `bogdy-gpu/src/fgmulti.rs` 的多帧生成提醒、`bogdy-hle/src/modules/gameinput/mnk.rs` 的按键显示名）在中文环境下回退英文。
- 日志与命令行输出、配置文件键名与取值保持英文；仅显示层翻译。
- **F2 Bogdy Menu** 的中文（`zh-CN`）由上游自带（翻译：xuanwoa 及上游贡献者），本补丁不修改、不覆盖它。

## 安装 / 回滚

1. 备份现有安装中的 `victory-amd.exe`、`build-info.json`、`SHA256.txt`、`shader-replace\`、`shader-replace-amd\`。
2. 解压 Release 附件 `victory-amd-3.1.1-zh.zip`，用其中文件替换上述项目（保持目录结构不变）。
3. 进游戏按 **F10 → 画面 → 语言**，选「**简体中文**」；或在系统环境变量设置 `BOGDY_LANGUAGE=zh-CN`。中文 Windows 下「自动」会跟随系统，默认即中文。
4. 回滚：还原备份文件即可。

## 从源码构建

补丁基于原项目 `engine-v3.1.1` 分支源码树。按以下步骤操作（不提供原项目克隆地址，请通过原项目官方渠道获取源码）：

```powershell
git apply --whitespace=nowarn <本仓库路径>\engine-v3.1.1\engine-zh-v3.1.1.patch
pwsh scripts\BUILD_AMD.ps1
```

- 上游脚本默认 `x86-64-v3`、`amd` profile（fat LTO），产物在 `build\artifacts\<commit>-x86-64-v3-<时间>\`。
- 修改设置表 / 语言包标签后重新生成随包 schema：
  ```powershell
  $env:BOGDY_WRITE_SCHEMA="1"; cargo test -p bogdy-hle --lib the_shipped_schema_is_the_tables; Remove-Item Env:BOGDY_WRITE_SCHEMA
  ```

## 验证

- `cargo test --workspace`：41 个测试二进制全部 `ok`，0 failed。跳过 2 个**与本机环境相关、与汉化无关**的用例：
  1. `bogdy-gpu` `cardmem::tests::should_not_count_kept_textures_and_free_buffer_heap_space_as_occupied`：按非 AMD 默认预算写死期望，AMD 卡上 `amd_target_percent` 取 88% 后断言不成立，未改该上游逻辑。
  2. `bogdy-loader` `minidump::tests::a_dump_is_small_and_holds_no_personal_path`：本地 `cargo test` 把用户目录编进调试信息，官方发布构建用路径重映射规避。
- 官方 `BUILD_AMD.ps1` 构建成功（`dirty=false`，commit `bc9c053`，x86-64-v3 / amd / fat LTO）。
- 用 `BOGDY_UI_SNAPSHOT=<目录> cargo test -p bogdy-hle --lib settings::menu::tests::snapshot_of_the_menu` 生成四语言快照，确认中文正常显示与换行：见 [`preview/F10-显示.png`](preview/F10-显示.png)、[`preview/F10-画面.png`](preview/F10-画面.png)。
- 未做实机进游戏验证（需要真实运行环境并会改动设置）。

## 文件哈希

| 文件 | 大小 | SHA-256 |
|---|---|---|
| `victory-amd.exe` | 33,478,656 B | `9eb565c41be8b9ca39433a60efc70f561104f3edc0e8150a7dccdd1b60a22b7d` |
| `victory-amd-3.1.1-zh.zip`（含 exe、`build-info.json`、`SHA256.txt`、`shader-replace\`、`shader-replace-amd\`） | 26,733,402 B | `D463B8C622A34F66386B7878884DC70DD25516973C3EBF66D806E9171CCE07BB` |

`build-info.json`：`commit bc9c0533`，`dirty false`，`profile amd`，`cpuTarget x86-64-v3`。