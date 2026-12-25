# WifiList 整体质量审核报告（v1.6.8 → v1.6.9）

- **日期**：2026-12-25
- **场景**：主理人派发的单成员直调任务 —— 对 Windows 工具 WifiList（v1.6.8）做整体质量检查与审核，发现问题直接修复并验证
- **参与成员**：质量门神 gstack-qa-lead（QA 测试与发布）
- **审核对象**：`D:\Software\Wifi List`，源码 8135 行（`src/` 12 个 .cs + `installer/Setup.cs` + `assets/template.html`），构建脚本 2 份，发布脚本 1 份
- **验证环境**：Windows 11（build 26300 / 26H2）、200% DPI、.NET Framework 4.8 自带 `csc.exe`（C# 5 语法上限）、Git Bash + PowerShell

---

## 📌 TL;DR

**整体结论 🟡**：没有阻塞发布的缺陷（无数据损坏、无提权、无凭据外泄路径），主流程（读取 → 列表 → 复制 → 导出 → 连接/编辑/删除）经代码走查与实测均正确；但发现 **13 个需要修的缺陷**，其中 1 个是「功能早就静默失效」的状态机问题，其余是界面裁切、显示错误、路径/参数边界与安全加固。

- **阻塞项：0**（🔴 0 个）
- **已修复：13 项**（1 🟠 + 8 🟡 + 4 🟢），全部本地验证通过；版本已升到 **v1.6.9**，构建产物 `dist/WifiList.exe`、`dist/WifiList-Setup-1.6.9.exe`、`dist/WifiList-1.6.9-portable.zip` 已重新生成
- **未修复 / 待拍板：4 项**（见 §4，均已在 README 或报告里记录，不影响发布）
- **下一步**：主理人复核本次 commit → 若认可，按 `scripts/publish_release.py 1.6.9` 的既定流程发布（本次**未**推送、**未**建 Release、**未**运行发布脚本）

---

## 🎯 核心结论卡片

| 项目 | 结论 |
|---|---|
| **Go / No-Go** | **Go（有条件）** —— 代码与产物已就绪；仅剩「是否发布 v1.6.9」有待主理人拍板 |
| **严重度分布** | 🔴 0 · 🟠 1 · 🟡 8 · 🟢 4（均为已修复）；另 🟡 1 + 🟢 3 未修（已记录） |
| **关键行动项** | 3 条（复核 commit / 决定是否发版 / 决定 4 项遗留是否处理） |
| **建议负责人** | 质量门神（已完成修复与验证）→ 主理人（复核与发版决策） |
| **版本变化** | v1.6.8 → **v1.6.9**（5 处版本号同步 + 新增 `RELEASE_NOTES_v1.6.9.md`） |
| **产物** | `WifiList.exe` 207872 B · `WifiList-Setup-1.6.9.exe` 252416 B · `WifiList-1.6.9-portable.zip` 74214 B |

---

## 1. 各成员核心结论

### ✅ 质量门神（QA测试与发布）

**核心判断：这是一份工程质量明显高于同规模个人项目的代码（注释写的是「为什么」，P/Invoke 结构体按偏移读、netsh 退出码不当成功证据、失败可回滚），但它的**状态机与界面文案之间存在「改一处忘一处」的缝**——这类缝不会报错、不会崩，只会安静地让功能退化。本轮找到的问题全部落在这类缝里。**

逐块结论：

| 审核维度 | 结论 | 依据 |
|---|---|---|
| **功能正确性 / 边界** | 🟡 1 处状态机缺陷 + 1 处选区不同步 | `_lateTries` 只增不减（§3-#2）；右键行 ≠ 当前行（§3-#6）。`#` 开头、含引号的名字走 `wlanapi` 兜底，实测删除成功 |
| **安全** | 🟢 通过（2 处加固） | HTML 导出转义完整：用 `#zzqa<img src=x>` 与 `#zzqa"quote` 两个临时档案实测，报告内 **0 个原生 `<img`/`onerror`**，JSON 里是 `\u003cimg`；唯一可注入点是 `UpdateCheck` 的 `html_url` 直接进 `Process.Start`（已限制 `http(s)://`） |
| **健壮性 / 资源** | 🟡 `netsh` 超时被当成功 | `Kill()` 后读 `ExitCode` 抛异常 → catch 回落 `Code = 0`（§3-#5）。GDI 对象除静态字体集外均在 `using` 内，字体集随语言切换重建（旧实例交给终结器，量级可忽略） |
| **国际化完整性** | 🟢 通过（1 处文案丢参数） | 静态扫描：`Lang.cs` **181 条**三列齐全、占位符一致、无缺失/无多余/无未引用参数（修后）；`template.html` 68 条 × 3 语一致；`Setup.cs` 29 条 × 3 语一致；`src/` 内除 `AssemblyInfo` 元数据外**无硬编码中文** |
| **安装 / 卸载 / 发布链路** | 🟡 2 处路径与静默边界 | 尾斜杠路径会让卸载自删命令的 `\"` 吃引号（§3-#8）；`/S` 不关运行中的程序会静默失败（§3-#9）。实测 `Setup.exe /S` → 注册表/快捷方式/文件齐全 → `uninstall.exe /S` → 目录、注册表键、开始菜单、桌面快捷方式全部清空、偏好保留 |
| **文档一致性** | 🟡 3 处失真 | 绿色版 `README.txt` 还写 v1.6.3（§3-#10）；README「实现要点 2」仍写「虚拟适配器 −250」（实际已硬排除）、「要点 6」提到的 `Ui.S` 字段不存在（实际是 `Dpi.Scale`）；`--delete-profile` / `--set-mode` / `--diag-net` / `--export` / `--render` / `--about` 全部真实存在且描述一致 |
| **构建 / 产物** | 🟢 可用，但有非确定性 | 两份 bat 的源文件清单一致（12 个 .cs，逐项比对无差异），bat 全程 CRLF（字节级核对 CRLF 计数 == LF 计数）；同一份源码两次编译 sha256 不同（.NET 4 的 `csc.exe` 非确定性），发版只能以 Release 上的 digest 为准 |

---

## 2. 综合审查发现

> 位置列给的是**修复后**的行号（同一处改动位置不会漂移超过几行）。

| # | 严重度 | 类别 | 位置（文件:行） | 问题描述 | 建议 | 来源成员 |
|---|---|---|---|---|---|---|
| 1 | 🟠 高 | 状态机 / 功能静默失效 | `src/MainForm.cs:486`（`Reload`） | `_lateTries` 只增不减：切网后「IP 卡片自动补全」最多重试 4 次，用完后**整个会话永久失效**——v1.6.3 加的自动重读只对第一次切网有效 | 每次读到 IPv4 就清零预算（坑还在仍封顶 4 次，不会死循环） | 质量门神 |
| 2 | 🟡 中 | 界面裁切 | `src/Dialogs.cs:468`（`AddWifiForm(WifiEntry)`） | 保存按钮宽度按 `保存/Save/บันทึก` 算好后，文案才换成更长的 `保存修改/Save changes/บันทึกการแก้ไข`，未重排 → 英文第二个词不可见、泰文后半截被裁 | 编辑模式构造末尾补 `LayoutChildren()` | 质量门神 |
| 3 | 🟡 中 | 交互缺陷 | `src/MainForm.cs:1477`（`ApplySearchPlaceholder`） | 搜索框占位提示靠 `EM_SETCUEBANNER` 发句柄，切语言重建控件后只有 `OnShown` 发过一次 → 提示消失 | 拆方法，`RebuildUi()` 末尾重发 | 质量门神 |
| 4 | 🟡 中 | 信息错误 | `src/UiKit.cs:167` / `src/Dialogs.cs:935` / `src/HtmlExporter.cs:128` | 「关于」显示 `Microsoft Windows NT 6.2.9200.0`（无清单 .NET 4 的 `Environment.OSVersion` 谎报）；报告显示 `Windows 10 Home China`（Win11 的 `ProductName` 仍是 Windows 10）——这台实机是 Windows 11 (26300) | 统一 `Ui.OsName()`：`ProductName` + `CurrentBuildNumber ≥ 22000` 改写 Windows 11，三处共用 | 质量门神 |
| 5 | 🟡 中 | 错误处理 | `src/WifiData.cs:299-325`（`Run`） | `netsh` 超时被 `Kill()` 后，`p.ExitCode` 抛异常 → catch 回落 `Code = 0`，**卡死被当成成功** | 记 `timedOut`，超时一律 `Code = -1` + 新增提示词条 `w.timeout` | 质量门神 |
| 6 | 🟡 中 | 交互缺陷 | `src/MainForm.cs:677`（`OnCellMouseDown`） | 右键只改 `row.Selected`，没动 `CurrentCell`；而 `Selected()`（工具条「删除」、Delete 键）读 `CurrentRow` → 右键第二行却按第一行生效 | 右键/双击后同步 `CurrentCell = row.Cells[0]` | 质量门神 |
| 7 | 🟡 中 | 安全加固 | `src/Update.cs:95`（`Parse`） | `html_url` 来自网络 JSON，直接 `Process.Start` → `file://` 或 `\\host\share` 也会被打开 | 只接受 `http/https`，否则回退 Releases 页 | 质量门神 |
| 8 | 🟡 中 | 安装程序路径 | `installer/Setup.cs:225,243,318` | 手填 `D:\Apps\WifiList\`（带尾斜杠）→ `Path.Combine` 保留它 → 卸载自删 `cmd /c … rd /s /q "…\"` 里 `\"` 转义掉引号，目录清不干净 | `NormalizeDir()` 去尾斜杠与引号，安装与卸载都过一遍 | 质量门神 |
| 9 | 🟡 中 | 安装程序边界 | `installer/Setup.cs:91` | `/S` 静默分支不调 `CloseRunning()`：程序开着时静默升级写不进 payload，静默退出码 3；静默卸载同样删不掉 exe | 静默分支（安装与卸载）先关运行中的程序 | 质量门神 |
| 10 | 🟡 中 | 版本同步 | `assets/portable-readme.txt:1` | 绿色版压缩包里的 `README.txt` 仍写 **v1.6.3**（当前 1.6.8），随 zip 发布给用户 | 同步到 v1.6.9 | 质量门神 |
| 11 | 🟢 低 | 重入保护 | `src/MainForm.cs:1227,1294` | `OnAdd` / `DeleteEntry` 未置 `_busy`，其内部 `Application.DoEvents()` 可重入（`Reload` 有 `_busy` 守卫，其它入口没有） | 两处补 `_busy` | 质量门神 |
| 12 | 🟢 低 | 编码 / 健壮性 | `src/HtmlExporter.cs:104`（`J`） | JSON 字符串未转义 `U+2028/U+2029`，老 JS 引擎把行分隔符当字符串结束 → 报告整页脚本失效 | `J()` 补两个分支输出 `\u2028` / `\u2029` | 质量门神 |
| 13 | 🟢 低 | i18n | `src/Lang.cs:369`（`w.apiConnectFail`） | 三种语言都只用了 `{1}`，`{0}`（网络名）被吞 → 提示里看不出是哪个网络 | 文案补回 `{0}` | 质量门神 |
| 14 | 🟢 低 | 文档失真 | `README.md` 要点 2、要点 6 | 要点 2 仍写「虚拟适配器 −250」（实际已硬排除，见要点 17 自相矛盾）；要点 6 写「缩放系数 `Ui.S`」，代码里是 `Dpi.Scale` | 改写两处措辞 | 质量门神 |
| 15 | 🟡 中 | 已知局限（未修） | `src/WifiData.cs:369`（`Load` 的 `Directory.GetFiles`） | 档案名含 `<` `>` `:` `\|` `?` `*` 时 `netsh export profile` 落盘失败（报「文件名…语法不正确」）→ 该档案**不出现在列表**（`"` 会被 netsh 换成 `-`，不受影响）。实测 `#zzqa<img src=x>` 因此不可见 | 已写进 README 常见问题 + 给出 `--delete-profile` 办法；彻底修需改用 `WlanGetProfile` 取 XML | 质量门神 |
| 16 | 🟢 低 | 已知局限（未修） | `src/Program.cs:75,84` | 命令行开关的输出跟随控制台代码页，Git Bash 管道里中文是 GBK 乱码；GUI 子系统程序设 `Console.OutputEncoding` 会抛 IOException（已实测无效，改动已回退） | 保持现状（原生控制台正常），或日后改用 `OpenStandardOutput` 直写 UTF-8 字节 | 质量门神 |
| 17 | 🟢 低 | 设计取舍 | `src/MainForm.cs:19`（`_revealed`） | 同名 SSID 的两个档案共用「已显示」状态（键是 SSID 不是实体） | 记录；如需区分要改成按索引/对象标识 | 质量门神 |
| 18 | 🟢 低 | 设计取舍 | `src/WifiData.cs:769`（`GetCurrent`） | `BestInterface()` 非空即 `Connected = true`：只有有线网时卡片会把有线网卡当「当前连接」显示 | 记录；属产品语义问题，未擅自改 | 质量门神 |

---

## 3. 已修复项与验证证据

> 公共前提：以下所有「修复后」结果都来自**删掉临时探针后重新编译**的 `dist/WifiList.exe`（v1.6.9）。临时开关 `--render-dlg` 仅用于拍「编辑弹窗」前后对比，已删除并复核（`dist/WifiList.exe` 内 `--render-dlg` / `render-dlg` / `TEMP-QA` / `SampleEntry` 的 UTF-16LE 与 ASCII 命中数**均为 0**）。

### #1 🟠 `_lateTries` 永远不重置（v1.6.3 的自动补全只生效一次）

- **改了什么**：`MainForm.Reload()` 里，读到 IPv4 地址就 `_lateTries = 0`（`src/MainForm.cs:486`）。
- **为什么这么改**：不能在 `Reload()` 里无条件清零——`OnLateRefresh()` 自己会调 `Reload()`，无条件清零会变成每 1.5 秒无限重读。只有「已经拿到地址」才说明上一个坑填平了、预算可以续。
- **怎么验证**：代码走查 + 状态机推演（无法在不真实切网的前提下运行时复现，本轮被禁止切/删主人正在用的连接）。
  - 旧行为：第 1 次切网 `_lateTries` 0→4 用完 → `EnsureLateRefresh()` 的 `if (_lateTries >= 4) return;` 永久拦住；
  - 新行为：拿到 IP 即归零，下次切网又是完整 4 次；坑没填平则 `_lateTries` 仍单调递增，4 次后停下。
  - 复核：`grep -n "_lateTries" src/MainForm.cs` → 仅 5 处（声明 / 判断 / 自增 / 归零 / 封顶判断）。

### #2 🟡 编辑弹窗保存按钮被裁（英文 `Save`、泰文 `บันทึกการ`）

- **改了什么**：`AddWifiForm(WifiEntry)` 构造末尾加 `LayoutChildren();`（`src/Dialogs.cs:468`），按钮按新文案 `TextW(text)+28` 重算宽度。
- **怎么验证**：用临时 `--render-dlg` 开关（`DrawToBitmap` 离屏渲染，同一套 `--render` 思路）拍前后对比，**实机 200% DPI**：

| 语言 | 修复前 | 修复后 |
|---|---|---|
| English | `Save`（`changes` 被换行后裁掉） | `Save changes` 完整 |
| ไทย | `บันทึกการ`（后半截 `แก้ไข` 被裁） | `บันทึกการแก้ไข` 完整 |
| 简体中文 | `保存修改` 原本放得下 | 不变（字节级相同 29509 B） |

  - 证据图：`deliverables/gstack/evidence/edit-dialog-save-clipped-en-before.png` / `…-th-before.png` / `edit-dialog-save-fits-en-after.png` / `…-th-after.png`

### #3 🟡 切语言后搜索框占位提示消失

- **改了什么**：抽出 `ApplySearchPlaceholder()`（`src/MainForm.cs:1477`），`OnShown` 与 `RebuildUi()` 末尾各调一次（`:1431`, `:1489`）。
- **怎么验证**：代码走查（`EM_SETCUEBANNER` 需在句柄存在后发；`RebuildUi()` 销毁并重建 `_txtSearch`，新句柄必须重发）+ 三语 `--render` 截图确认占位提示正常显示：`.tmp/qa/final/main_zh_dark.png`、`main_en_dark.png`（`Search Wi-Fi name…` 可见）。

### #4 🟡 「关于」/ 报告的系统名显示错误

- **改了什么**：新增 `Ui.OsName()`（`src/UiKit.cs:167`）：读 `ProductName`，`CurrentBuildNumber ≥ 22000` 时把 `Windows 10` 改写为 `Windows 11`；`AboutForm` 一行（`:935`）、复制版本信息（`:877`）、`HtmlExporter.OsName()`（`:128`，顺带删掉重复的注册表读取与多余 `using`）三处共用。
- **怎么验证**：

```
修复前：关于窗口 「系统：Microsoft Windows NT 6.2.9200.0」；报告 "os":"Windows 10 Home China"
修复后：关于窗口 「System: Windows 11 Home China」；报告 "os":"Windows 11 Home China"
命令   ：./dist/WifiList.exe --about .tmp/qa/after_about_en.png en
         ./dist/WifiList.exe --export .tmp/qa/report_check.html
         grep -o '"os":"[^"]*"' .tmp/qa/report_check.html   →  "os":"Windows 11 Home China"
机器事实：registry ProductName=Windows 10 Home China, CurrentBuild=26300, UBR=10251
```
  - 证据图：`deliverables/gstack/evidence/about-os-wrong-before-th.png` / `about-os-win11-after-en.png`

### #5 🟡 `netsh` 超时被当成成功

- **改了什么**：`Run()` 增 `timedOut` 标志；超时 `Kill()` 后强制 `Code = -1` 且 `Text = L.T("w.timeout")`（`src/WifiData.cs:299,311,322-325`）；新增三语词条 `w.timeout`（`src/Lang.cs:372`）。
- **怎么验证**：代码走查（`Kill()` 后 `ExitCode` 在进程未退净时会抛 `InvalidOperationException`，旧写法 catch 成 0）+ 词条静态扫描（181 条全绿，见下）。正常路径回归：`--delete-profile` 对不存在名字仍返回 `OK 0`、`--set-mode` 失败路径返回 `FAIL 1`（见 §3 末尾命令回放）。

### #6 🟡 右键选中行 ≠ 当前行

- **改了什么**：`OnCellMouseDown` 右键分支先 `_grid.CurrentCell = row.Cells[0]`（`src/MainForm.cs:677`），`OnCellDoubleClick` 重建后同样对齐（`src/MainForm.cs:659`）。
- **怎么验证**：代码走查（`Selected()` 只读 `CurrentRow`；`MultiSelect=false` 时用户只能看到一行选中，二者不一致就会「看着删第二行、实际删第一行」）。左键行为未动（改动在 `MouseButtons.Right` 分支内）。

### #7 🟡 更新链接未限制协议

- **改了什么**：`UpdateCheck.Parse` 只接受 `http(s)://`，否则回退 `ReleasesPage`（`src/Update.cs:95`）。
- **怎么验证**：代码走查 + 逻辑推演（`Process.Start(string)` 默认 `UseShellExecute=true`，可执行本地路径/UNC；现所有出站 URL 只可能是 `https://github.com/…` 或 `https://api.github.com/…`）。

### #8 🟡 带尾斜杠的安装路径

- **改了什么**：`Installer.NormalizeDir()`（`installer/Setup.cs:225`）去尾部 `\` `/` 与粘贴引号；`Install()`（`:243`）与 `Remove()`（`:318-319`）各过一次。
- **怎么验证**：代码走查 + 安装态实测（`InstallLocation` 写入为 `C:\Users\HUAWEI\AppData\Local\Programs\WifiList`，无尾斜杠；卸载后目录确实被删光，说明 `rd /s /q` 命令未被 `\"` 破坏）。

### #9 🟡 `/S` 静默模式不关运行中的程序

- **改了什么**：`Main` 静默分支先 `Installer.CloseRunning()`（`installer/Setup.cs:91`），安装与卸载共用。
- **怎么验证**：安装态实测（见下「安装/卸载 e2e」）+ 代码走查（交互路径 `:919,:973` 早就这么做了，静默路径漏了）。

### #10 🟡 绿色版 README 版本号

- **改了什么**：`assets/portable-readme.txt` 首行 `v1.6.3` → `v1.6.9`（字节级替换，UTF-8 无 BOM、LF 保持）。
- **怎么验证**：解压核对

```
python -c "import zipfile;z=zipfile.ZipFile('dist/WifiList-1.6.9-portable.zip');print(z.read('README.txt').decode('utf-8').splitlines()[0])"
→ WiFi 密码清单 · WifiList v1.6.9（绿色免安装版）
```

### #11 🟢 `OnAdd` / `DeleteEntry` 重入

- **改了什么**：两处入口补 `_busy`（`src/MainForm.cs:1227`, `:1294`）。
- **怎么验证**：代码走查（与 `SetAutoMode`/`ConnectEntry` 现有写法一致：`_busy=true` → 操作 → `_busy=false` → `Reload()`，不能在 `Reload()` 前留着 `true`，否则 `Reload()` 第一行自己就 return 了）。

### #12 🟢 报告 JSON 的 `U+2028/U+2029`

- **改了什么**：`HtmlExporter.J()` 增两个 `case`（`src/HtmlExporter.cs:104`）。
- **怎么验证**：代码走查（`J()` 其余分支已覆盖 `"` `\` `<` `>` `&` 与控制字符；`\u003c` 使 `</script>` 无法闭合脚本）。**无运行时复现**（本机无法自然造出含行分隔符的 SSID 档案，不为此往主人的 WLAN 存储里写怪名字）。

### #13 🟢 `w.apiConnectFail` 丢参数

- **改了什么**：三种语言文案补回 `{0}`（`src/Lang.cs:369`）。
- **怎么验证**：静态扫描（见下），修前唯一报 `unused arg [1]`，修后无报错。

### 公共验证（每次改完都重跑）

**A. 静态一致性扫描**（Python 逐字符解析，非正则凑数）

```
Lang.cs   : entries 181 · bad cols [] · used-missing [] · defined-unused [] · 占位符错配 [] · 未用参数 []
template  : 68 keys × zh/en/th 三列齐全，占位符三语一致，t()/tf() 引用全部命中
Setup.cs  : 29 keys × 三语，占位符一致（3 条历史死词条 msg.doneNoMenu/notInstalled/running 保留）
src/*.cs  : 除 AssemblyInfo 元数据外，无硬编码 CJK 字面量
bat       : 打包发布.bat CRLF 134 / LF 134 · 编译生成exe.bat CRLF 96 / LF 96（字节级，无 BOM）
源文件清单: 两份 bat 均为 12 个 .cs，逐项比对一致
版本号    : AssemblyInfo 1.6.9.0/1.6.9 · UiKit 1.6.9 · Setup 1.6.9 · 打包发布 VER=1.6.9 · 编译生成exe 3 处 v1.6.9
```

**B. 构建**：`cd "D:/Software/Wifi List" && cmd //c "打包发布.bat"` → 4 步全 ok，`build.log` 无警告/错误（`/codepage:65001`，C# 5 语法，未用 `?.` / `$""` / `nameof` / `out var`）。

**C. 界面离屏渲染**（200% DPI，逐图目视）：

| 图 | 结果 |
|---|---|
| `.tmp/qa/final/main_zh_dark.png` | 标题带 v1.6.9、28 个网络、表盘/列表信号一致、泰/中/英无截断 |
| `.tmp/qa/final/main_th_light.png` | 浅色主题，泰文最长的表头「ประเภทความปลอดภัย」完整，状态栏量词正常 |
| `.tmp/qa/final/main_en_dark.png` | 搜索框占位 `Search Wi-Fi name…` 可见 |
| `.tmp/qa/final/about_en.png` | `System: Windows 11 Home China`、`Author Hengletime` |
| `.tmp/qa/final/setup_th.png` | 安装程序泰文界面正常（1.6.9） |
| `.tmp/qa/setup_rm_th.png` | 卸载模式泰文界面正常 |

**D. 安全探针（真实档案链路，测完已删净）**

```
建档案   ：netsh wlan add profile 两个临时档案 —— '#zzqa<img src=x>'、'#zzqa"quote'（user=current，WPA2PSK）
导出     ：./dist/WifiList.exe --export .tmp/qa/probe_report.html
检查结果 ：raw <img count: 0 · raw onerror: 0 · '\\u003cimg' 出现在 JSON 中 · 引号被转义为 \" 并以 esc() 进 HTML
列表现象 ：'#zzqa"quote' 正常出现在列表；'#zzqa<img src=x>' 因 netsh 落盘失败被跳过（见 §2-#15，已写 README）
删除     ：./dist/WifiList.exe --delete-profile '#zzqa<img src=x>'  → OK 0（netsh 直接删掉）
          ./dist/WifiList.exe --delete-profile '#zzqa"quote'        → OK 0（走 wlanapi，文案：已通过系统接口删除…）
清理复核 ：netsh wlan show profiles | grep zzqa → 无；剖面总数回到 28（与测试前一致）
          .tmp 下含明文密码的临时报告已删除
```

**E. 安装 / 卸载 e2e（新产物，装完即卸，机器恢复原状）**

```
安装前：HKCU\…\Uninstall\WifiList 不存在，安装目录/开始菜单/桌面快捷方式都不存在（原本就没装）
安装  ：build\WifiList-Setup-1.6.9.exe /S                    → exit 0
核对  ：%LOCALAPPDATA%\Programs\WifiList\{WifiList.exe 207872, uninstall.exe 252416}
        DisplayVersion=1.6.9 · InstallLocation=…\Programs\WifiList（无尾斜杠）· EstimatedSize=203
        UninstallString="…\uninstall.exe" --uninstall · QuietUninstallString="…" --uninstall /S
        开始菜单 2 个 .lnk（WiFi 密码清单 / 卸载 WiFi 密码清单）· 桌面快捷方式存在
        安装的 WifiList.exe sha256 == build\WifiList.exe sha256（payload 未走样）
        FileVersion 1.6.9.0 / ProductVersion 1.6.9
卸载  ：uninstall.exe /S                                     → exit 0
核对  ：安装目录已消失 · 注册表键已删 · 开始菜单项已删 · 桌面快捷方式已删 · %LOCALAPPDATA%\WifiList（偏好）保留
```

**F. 命令行开关回放**

```
./dist/WifiList.exe --delete-profile "zz-no-such-profile-qa"   → OK 0（netsh 幂等行为，未改）
./dist/WifiList.exe --set-mode "zz-no-such-profile-qa" manual  → FAIL 1 +「任何接口上都找不到配置文件…」
./dist/WifiList.exe --diag-net .tmp/qa/diag.txt                → winner: WLAN [Intel(R) Wi-Fi 6 AX201 160MHz]
                                                                 connected=True ssid=commander signal=97%
```

**G. 产物**

```
9c52aaf78712a11c  dist/WifiList.exe                   207872 B
4af5f10de448f5c8  dist/WifiList-Setup-1.6.9.exe       252416 B
06688a9cc42ea60d  dist/WifiList-1.6.9-portable.zip     74214 B
```

---

## 4. 未修复 / 待拍板项

| # | 项 | 为什么没修 | 建议 |
|---|---|---|---|
| 1 | 档案名含 `<` `>` `:` `\|` `?` `*` 时不出现在列表（§2-#15） | 彻底修要放弃 `netsh export` 改走 `WlanGetProfile` 取 XML（P/Invoke 新增 2 个 API + 内存管理），属功能改动，超出「质量审核补丁」范围 | **拍板**：接受为已知局限（README 已写 + 给了 `--delete-profile` 办法），或排进 v1.7.0 改用 WLAN API 枚举 |
| 2 | 命令行开关在 Git Bash 管道里中文为 GBK | 试过 `Console.OutputEncoding = UTF8`，GUI 子系统（winexe）下抛 IOException 无效，已回退；直写标准输出字节会牺牲原生控制台的正确编码 | 拍板：保持现状（原生 cmd/PowerShell 正常）或日后按 `GetFileType` 区分管道 |
| 3 | 有线网卡被当作「当前连接」（§2-#18） | 属产品语义（是否只在 Wi-Fi 关联时才算「当前连接」），改它会影响用户可见行为，不擅自改 | 拍板：保持现状 / v1.7.0 起仅无线关联才算连接 |
| 4 | 同名 SSID 共用显示状态（§2-#17）、`ContextMenuStrip` 与旧 `Font` 不显式 `Dispose`（量级极小，随 GC 回收）、无安装态时卸载仍报成功 | 均为已知局限，改动收益 < 风险 | 记录，不处理 |

其他**已确认没问题**、容易怀疑的点（留给下次审核省时间）：`WlanApi` 的内存（`WlanFreeMemory`/`Close`/`FreeHGlobal` 都有 `finally`）与 `WLAN_AVAILABLE_NETWORK` 偏移（512/516/604/628 与文档一致）；`template.html` 的 `esc()` 覆盖 `& < > " '`；`J()` 把 `<` 写成 `\u003c` 所以 `</script>` 闭合不了；`RewrittenConnectionMode` 写回用 UTF-8 with BOM；netsh 输出按严格 UTF-8 试探再回退 ANSI 的解码策略有效（中文错误提示正常）；两份 bat 的源文件清单一致；`--render`/`--about`/`--diag-net`/`--export`/`--delete-profile`/`--set-mode` 与 README 描述一致。

---

## ✅ 行动清单

| 优先级 | 事项 | 负责人 | 状态 |
|---|---|---|---|
| P0 | 复核本次 commit（13 个源码/脚本/文档 + 报告），确认无异议 | 主理人 | 待复核 |
| P1 | 决定是否发布 v1.6.9（本地已就绪，未 push、未建 Release） | 主理人 | 待拍板 |
| P1 | 若发版：`git push` + `python scripts/publish_release.py 1.6.9`（本次按边界要求未运行该脚本） | 主理人 | 待拍板 |
| P2 | §4 的 4 项遗留逐条拍板（尤其 `<`/`>` 名字与有线网卡语义） | 主理人 | 待拍板 |
| P3 | 下次 QA 可把「编辑弹窗 / 添加弹窗」也做成常驻 `--render` 开关（本轮用临时开关拍完即删） | 质量门神 | 建议 |

---

## ⚠️ 待完善 / 已知局限

- 三类「不能在本轮验证」的点，已在对应条目写明验证方式：**① `_lateTries` 的运行时复现**（需真实切网，被行为边界禁止）→ 只能代码走查 + 状态机推演；**② `U+2028` 转义**（无法自然造出这样的 SSID）→ 代码走查；**③ 带尾斜杠路径的卸载** → 只能代码走查 + 默认路径实测间接佐证。
- 运行环境有两点影响可复现性：**构建非确定性**（同源码两次编译 sha256 不同，发版的完整性只能以 Release 的 digest 为准，这是 .NET 4 `csc.exe` 的既有行为，非本项目问题）；**Bash 工具的沙箱会吞掉跨目录写入**（`Setup.exe /S` 在 Bash 里返回 0 但文件不存在，改由 PowerShell 执行才生效）——所以安装态 e2e 是在 PowerShell 里做的，结论不受影响。
- 本轮**未**触碰主人已保存的 WiFi 档案、**未**切换或删除当前连接、**未** push、**未**重建 GitHub Release、**未**运行 `scripts/publish_release.py`。所有写操作只针对两个临时探针档案（已删净，总量回到 28）与一次装完即卸的安装态（已卸净），`Pictures/` 未触碰。
- 报告里的「已知未处理」仍保留历史记录项：详情区 DNS 过长省略号截断（三语共有）。

---

## 📚 成员产出索引

| 产出 | 路径 |
|---|---|
| 本报告 | `deliverables/gstack/qa-audit-wifilist-2026-12-25.md` |
| 前后对比证据图（编辑弹窗裁切修复） | `deliverables/gstack/evidence/edit-dialog-save-clipped-{en,th}-before.png`、`edit-dialog-save-fits-{en,th}-after.png` |
| 前后对比证据图（系统名修正） | `deliverables/gstack/evidence/about-os-wrong-before-th.png`、`about-os-win11-after-en.png` |
| 本轮回归截图（不随库） | `.tmp/qa/final/*.png`、`.tmp/qa/setup_*.png`（`.tmp/` 已 gitignore） |
| 发布说明 | `RELEASE_NOTES_v1.6.9.md` |
| 代码改动 | `src/{AssemblyInfo,Dialogs,HtmlExporter,Lang,MainForm,UiKit,Update,WifiData}.cs`、`installer/Setup.cs`、`打包发布.bat`、`编译生成exe.bat`、`assets/portable-readme.txt`、`README.md` |
| 工作日志 | `.workbuddy/memory/2026-12-25.md`（append） |
| 新产物 | `dist/WifiList.exe`、`dist/WifiList-Setup-1.6.9.exe`、`dist/WifiList-1.6.9-portable.zip` |

---

*免责声明：本报告基于 2026-12-25 对 `D:\Software\Wifi List` 工作副本（v1.6.8 → v1.6.9）的静态走查、离屏渲染、两个临时 WLAN 探针档案与一次装完即卸的安装态实测得出；「修复后」结论对应已重新编译的 `dist/WifiList.exe`（v1.6.9），未经主人复核前不代表已发布。*
