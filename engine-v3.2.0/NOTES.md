# 引擎汉化说明（engine 3.2.0）

对应上游：VIctory Bogdy AMD 引擎 **3.2.0**（分支 `src/engine-v3.2.0`，标签 `v3.2.0`，提交 `a92212c`；补丁以其为基线）。
补丁文件：`engine-zh-v3.2.0.patch`（10 个文件，+1116 / −196）。

## 改了什么

- `locales/zh-CN.json`：简体中文语言包 **776 条**（3.1.1 为 761 条；新增 15 条、按新文案更新 8 条；与 `en.json` 键集合一致、占位符 0 处不匹配）。
  - 新增 F10 自定义分辨率相关：`menu.size.own / help / saved / odd / width / height / aspect`。
  - 新增音频与后台相关：`setting.background_fps_cap.label/about`、`setting.game_volume.label/about`、`setting.mute_unfocused.label/about`。
  - 新增加载画面倒计时：`splash.left_seconds`、`splash.left_minutes`。
  - 更新被 3.2.0 改写的英文对应文案：`menu.default.dlss_or_fsr`、`menu.value.sharpen_taau`、`menu.value.sharpen_xess`、`setting.resolution.about`、`setting.scaling_mode.about`、`setting.upscaler.about`、`setting.upscaler_mode.about`、`setting.upscaler_sharpening.about`。
- `crates/bogdy-game/src/settings.rs`：语言设置说明补上 Simplified Chinese，`choices` 新增 `c("zh-CN", 3.0)`。
- `crates/bogdy-hle/src/settings/menu.rs`：F10 语言行显示名 `en→English`、`es→Español`、`fr→Français`、`zh-CN→简体中文`；测试名单与快照测试加入 `zh-CN`。
- `crates/bogdy-hle/src/settings/source.rs`：启动器/设置 schema 的 `LANGUAGES` 由 `["en","es"]` 扩为 `["en","es","zh-CN"]`，分组标签按 `LANGUAGES` 全量生成。
- `crates/bogdy-core/src/i18n.rs`：内置语言包数量断言 3 → 4。
- `scripts/settings.schema.json`：随包 schema 在 3.2.0 基线上重新生成，分组标签含 `zh-CN`。
- **中文渲染适配（原代码只考虑了带空格的拉丁文本）**：
  - `crates/bogdy-gpu/src/overlay/scene.rs`：`wrap()` 支持 CJK 逐字断行（中文标点避头尾，逗号、句号、右括号等不落在行首，左括号不落在行尾），拉丁文本行为不变；新增单元测试 `wrap_breaks_chinese_between_characters`。3.2.0 的新 F10 菜单继续使用该换行与宽度测距，中文排版正常。
  - `crates/bogdy-gpu/src/overlay.rs`：位图网格面板（热键提示条等）按显示宽度推进列：中文 / 全角占 2 格、字形宽度同步拉宽为 2 格。
  - `crates/bogdy-gpu/src/overlay/note.rs`：提示条面板列宽改用 `display_width`（中文按 2 列计算）。
- `crates/bogdy-game/tests/settings_golden.rs`：合并 3.2.0 新增的 V3.2 说明文案遮罩（`upscaler_mode`、`resolution`、`upscaler`、`upscaler_sharpening`、`scaling_mode`）与 `language` 行的 `zh-CN` 遮罩。

## 没汉化什么 / 已知事项

- 游戏内 **F2 Bogdy Menu** 的中文由上游自带（xuanwoa 及上游贡献者），本仓库未改动。
- 极少数原本只有「西语 / 英语」两分支的动态拼接状态提示（如多帧生成提醒、按键显示名）在中文下回退英文；日志与命令行输出、配置键名保持英文。
- 启动器界面由启动器补丁负责（当前 [`launcher-v2.7.0/`](../launcher-v2.7.0/NOTES.md)）；NVIDIA 引擎自带 `zh-CN`，不在本仓库范围。
- 未做实机进游戏验证；以单元测试、官方构建脚本、F10 多语言渲染快照为准。
- 测试说明：`cargo test --workspace --no-fail-fast` 除 **2 个与本机环境相关、与汉化无关的上游用例**外全部通过（`bogdy-gpu` 的 `cardmem::tests::should_not_count_kept_textures_and_free_buffer_heap_space_as_occupied` 显存预算断言；`bogdy-loader` 的 `minidump::tests::a_dump_is_small_and_holds_no_personal_path` 环境路径断言），与 3.1.1 本机出现的两个已知失败相同。其余核心 crate 通过：`bogdy-core` / `bogdy-game` / `bogdy-hle` 全部通过，`bogdy-gpu` 1592 passed（仅上述 1 个失败）。

## 安装 / 回滚

1. 备份现有安装中的 `victory-amd.exe`、`build-info.json`、`SHA256.txt`、`shader-replace\`、`shader-replace-amd\`。
2. 解压 Release 附件 `victory-amd-3.2.0-zh.zip`，用其中文件替换上述项目（保持目录结构不变）。
3. 首次启动 3.2.0 会重新准备着色器（需要一段时间）；存档与设置保留。
4. 进游戏按 **F10 → 画面 → 语言**，选「**简体中文**」；或设置环境变量 `BOGDY_LANGUAGE=zh-CN`。中文 Windows 下「自动」跟随系统，默认即中文。
5. 回滚：还原备份文件即可（3.2.0 需要启动器 2.7.0；回退到 3.1.1 同样可被 2.7.0 启动器管理）。

## 从源码构建

补丁基于原项目标签 `v3.2.0`（分支 `src/engine-v3.2.0`）的源码树。按以下步骤操作（不提供原项目克隆地址，请通过原项目官方渠道获取源码）：

```powershell
git apply --whitespace=nowarn <本仓库路径>\engine-v3.2.0\engine-zh-v3.2.0.patch
pwsh scripts\BUILD_AMD.ps1
```

- 官方脚本默认 `x86-64-v3`、`amd` profile（fat LTO），产物在 `build\artifacts\<commit>-x86-64-v3-<时间>\`。
- 修改设置表 / 语言包标签后重新生成随包 schema：`$env:BOGDY_WRITE_SCHEMA="1"; cargo test -p bogdy-hle --lib the_shipped_schema_is_the_tables; Remove-Item Env:BOGDY_WRITE_SCHEMA`。

## 验证

- 补丁在干净的上游 `v3.2.0` 源码树上 `git apply --check` 通过。
- 中文语言包与英文键一一对应（776 / 776），占位符 0 处不匹配。
- 官方 `BUILD_AMD.ps1` 构建成功（本地提交 `6efe8a059062e65515d1d40ab9ecb89dbfcaa789`，`x86-64-v3`、`amd` profile）。
- F10 多语言快照测试（1080p，`BOGDY_LANGUAGE=zh-CN`）：显示页、超分与帧生成页、画面页等 10 个页面中文排版正常，见 [`preview/F10-显示.png`](preview/F10-显示.png)、[`preview/F10-画面.png`](preview/F10-画面.png)。

## 文件哈希

| 文件 | 大小 | SHA-256 |
|---|---|---|
| `victory-amd.exe`（zip 内） | 39,936,512 B | `e1e2dbc08191ef458885f6a4f0878973f582dede4fb4a1c4d182ef9718b4d59e` |
| `victory-amd-3.2.0-zh.zip` | 33,113,723 B | `7721918c143a999b1d4edbf24752df6050b6a2a6eb90e7b1b4caa56b2809fa9d` |

（上游官方 3.2.0 引擎 exe 的哈希不在本仓库提供。）