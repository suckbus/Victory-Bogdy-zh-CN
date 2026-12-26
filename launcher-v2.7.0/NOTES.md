# 启动器汉化说明（launcher 2.7.0）

对应上游：VIctory Bogdy 启动器 **2.7.0**（标签 `launcher-v2.7.0`，提交 `2183cd7`；补丁以其为基线）。
补丁文件：`launcher-zh-v2.7.0.patch`（8 个文件，+1208 / −27）。

## 改了什么

- `launcher/ui/app.js`（沿用 2.5.0 词典并适配 2.7.0）
  - 完整 `zh-CN` 界面词典 **936 条**（键集合、占位符与 `en` / `es` / `fr` / `pt-BR` 一致），中文标点使用全角冒号「：」，缺项回退英文。
  - `ERRORS_ZH` **79 条**错误提示匹配与中文文案，并挂入 `ERRORS['zh-CN']`。
  - 语言检测适配上游 2.7.0 的「跟随 Windows」逻辑：`zh*` → `zh-CN`，`es/ca/gl/eu/ast` → `es`，`fr` → `fr`，`pt` → `pt-BR`，其余回退 `en`；兼容旧键：`ui.lang` 保存 `zh-CN`，`lang` 仍保存 `en` 供旧版本回退。
  - 5 份词典均补 `f10.v.zh-CN: 简体中文`，供 F10 设置页语言选项显示。
  - 按「不暴露原项目地址」原则，将 4 条提示文案中原项目域名改写为「项目网站」（`pre.fsr`、`rep.help`、`rep.offer`、`web.moved`），不改交互逻辑。
- `launcher/ui/index.html`
  - AMD 页面语言栏在 ES / EN / PT / FR 后新增「中文」按钮（`data-lang="zh-CN"`）。
  - 新增 NVIDIA 侧边栏的语言栏同样追加「中文」按钮（`data-nvlang="zh-CN"`）。
- `launcher/ui/nvidia.js`（2.7.0 新增的 AMD | NVIDIA 切换与 NVIDIA 页面）
  - 新增 `zh-CN` 词典 **147 条**，覆盖 NVIDIA 版的开始游戏页、设置页、我的电脑、版本、存档、存储、Mod、手机、性能、新闻及错误弹窗、预设、分享设置码等全部界面文案。
  - `nt()` 改为逐键回退英文（`TEXT[lang][k] ?? TEXT.en[k] ?? k`）。
- `launcher/src-tauri/src/nvidia.rs`
  - `Cli::speaking()` 的语言白名单由 `es / en / pt-BR / fr` 扩为 **加入 `zh-CN`**，使 NVIDIA 引擎 CLI（`bogdy-cli.exe`）返回的设置项 / 检查项标签可通过 `BOGDY_HOST_LANG=zh-CN` 使用简体中文（上游 NVIDIA 引擎自带 `zh-CN` 语言包，未改动）。
  - 新增单元测试 `should_speak_chinese_with_the_engine`。
- `launcher/src-tauri/src/gamesettings.rs`
  - 引擎设置 schema 的 `Text` 结构体新增 `zh-CN` 字段（`#[serde(rename = "zh-CN")] zh_cn`）。
- `launcher/src-tauri/src/f10.rs`
  - F10 设置页语言选项值由 `en/es/fr` 扩为 `en/es/fr/zh-CN`，同步更新计数断言。
- `launcher/src-tauri/src/lib.rs`、`prepare.rs`
  - 上游自带的「源码扫描型」测试（切分 5 份词典、多语言计数、全角冒号断言）同步适配新增语言。

## 没汉化什么 / 已知事项

- 启动器窗口标题 `BY BOGDY AMD PORT PC EDITION`、`NVIDIA PORT PC EDITION` 与部分品牌字样保持原样。
- 底层系统 / 驱动 / 网络返回的英文报错、日志文件内容未翻译；配置键名与取值保持英文，只在显示层翻译。
- NVIDIA 更新说明（`nv_check_update` 的 `Offer.notes`）上游仅提供西语 / 英语，中文环境下仍显示英文。
- **NVIDIA 版引擎未在本机安装验证**：本次只验证了汉化版启动器的 AMD 页面与 NVIDIA 版本页；`BOGDY_HOST_LANG=zh-CN` 对 NVIDIA 设置 / 检查项的中文输出按上游 NVIDIA 分支（`zh-CN` 在 `Locale.Codes` 内）推断可用，待装有 NVIDIA 版的机器实测。NVIDIA 引擎自带的 F10 / F2 中文、AMD 引擎 3.1.1 的 F9 / F10 中文均不由本补丁负责（AMD 部分见 [`engine-v3.1.1/`](../engine-v3.1.1/NOTES.md)）。
- 未实机进游戏验证；以单元测试、官方构建脚本与界面截图为准。

## 安装 / 回滚

1. 备份原启动器目录下的 `VIctory-Bogdy-Launcher.exe` → `VIctory-Bogdy-Launcher.exe.orig`。
2. 用 Release 附件 `VIctory-Bogdy-Launcher.exe`（文件名与目标一致，无需重命名）覆盖原 `VIctory-Bogdy-Launcher.exe`。
3. 启动后右上角或侧边语言栏选「中文」；中文 Windows 首次打开且无保存记录时会自动使用简体中文。
4. 顶部 **AMD | NVIDIA** 可切换版本；NVIDIA 版的设置项来自 NVIDIA 引擎，需先安装 NVIDIA 版本后才显示。
5. **自更新提醒**：启动器默认每次打开及每 4 小时检查新版，发现新版时官方 exe 会覆盖本地汉化版。长期使用请在「设置」里关闭「自动更新启动器」（`auto_update_off`），或改版本号 / 自建更新源。
6. 回滚：把 `.orig` 改回原名即可；配置与已安装版本不受影响。

## 从源码构建

补丁基于原项目标签 `launcher-v2.7.0` 的源码树。按以下步骤操作（不提供原项目克隆地址，请通过原项目官方渠道获取源码）：

```powershell
git apply --whitespace=nowarn <本仓库路径>\launcher-v2.7.0\launcher-zh-v2.7.0.patch
git add -A; git commit -m "zh-CN"
pwsh scripts\BUILD_LAUNCHER.ps1 -Work C:\vbuild -Out <输出目录>
```

- `-Work` 不要放在含用户名的目录（例如 `C:\Users\<用户名>\...`），否则脚本的「exe 不含个人路径」检查会拒绝产物；默认 `C:\vbuild` 即可。
- 脚本要求工作区已提交（`git status` 干净）才会构建。
- 产物未签名，SmartScreen 可能提示；脚本会打印 SHA-256。

## 验证

- `cargo test --lib`（`launcher/src-tauri`）：**621 passed, 0 failed**，16 ignored（含新增 `nvidia::tests::should_speak_chinese_with_the_engine`）。
- 补丁在干净的上游 `launcher-v2.7.0` 源码树上 `git apply --check` 通过。
- 官方 `BUILD_LAUNCHER.ps1 -Work C:\vbuild` 构建成功（`commit d2e37962a2cbd3f8e94c5626507a9a415633db34`），通过个人路径检查。
- 实际运行汉化版副本并截图：AMD 版本页、AMD 性能页、NVIDIA 版本页均为中文，语言栏「中文」高亮，顶部 AMD | NVIDIA 切换正常，见 [`preview/版本页.png`](preview/版本页.png)、[`preview/性能页.png`](preview/性能页.png)、[`preview/NVIDIA版本页.png`](preview/NVIDIA版本页.png)。

## 文件哈希

| 文件 | 大小 | SHA-256 |
|---|---|---|
| `VIctory-Bogdy-Launcher.exe`（Release 附件，同名替换） | 18,878,976 B | `5905194dd7feeebb25a0682c78b194f9385951cfdf4ef769364ebd078aa0a809` |

（上游官方 2.7.0 exe 的哈希不在本仓库提供。）