# WiFi 密码清单 v1.6.9

## 本次更新

**整体质量审核（QA）修复版**：把「改一个 bug 顺手带出来的问题」和「功能看着在跑、其实早就失效的开关」一次性修掉。界面布局与三语词表不变，改动集中在交互细节、状态机与安装程序。

### 修了什么

| # | 现象 | 根因 | 修法 |
|---|---|---|---|
| 1 | 「编辑 WiFi」弹窗的保存按钮：英文只显示 `Save`（`changes` 没了）、泰文只显示 `บันทึกการ`（后半截被裁） | 按钮宽度按 `保存 / Save / บันทึก` 算好之后才把文案换成更长的 `保存修改 / Save changes / บันทึกการแก้ไข`，没重排 | 编辑模式构造函数末尾补一次 `LayoutChildren()` |
| 2 | 切网后「当前连接」卡片的 IP / 网关 / DNS 不再自动补全（要手动刷新） | `_lateTries` 只增不减：一次会话里 4 次延迟重读用完就永久失效，v1.6.3 加的自动补全等于只对第一次切网有效 | 每次读到 IPv4 地址就把预算清零，坑还在就仍按 4 次封顶，不会死循环 |
| 3 | 切一次语言，搜索框的占位提示（`搜索 WiFi 名称…`）就没了 | 提示靠 `EM_SETCUEBANNER` 发给输入框句柄，切语言会重建控件，只有 `OnShown` 发过一次 | 拆出 `ApplySearchPlaceholder()`，重建 UI 后再发一次 |
| 4 | 「关于」里系统显示 `Microsoft Windows NT 6.2.9200.0`，报告里显示 `Windows 10 Home China`（这台其实是 Windows 11） | 无清单的 .NET 4 程序 `Environment.OSVersion` 报 6.2；注册表 `ProductName` 在 Windows 11 上也仍写着 Windows 10 | 统一用 `Ui.OsName()`：读注册表 `ProductName`，`CurrentBuildNumber ≥ 22000` 改写成 Windows 11；「关于」、复制版本信息、HTML 报告三处共用 |
| 5 | `netsh` 卡死 30 秒被 `Kill()` 之后，结果被当成成功（退出码回落到 0） | `Kill()` 后取 `ExitCode` 抛异常，catch 里写死 0 | 记下超时标志，超时一律 `Code = -1` 并给出说明文案（新增词条 `w.timeout`） |
| 6 | 右键点第二行 → 工具条「删除」删掉的是第一行 | 右键只改了 `Selected`，没同步 `CurrentCell`，而 `Selected()` 读的是 `CurrentRow` | 右键与双击后都把 `CurrentCell` 落到该行 |
| 7 | 更新检查拿到的 `html_url` 直接交给 `Process.Start` | JSON 来自网络，字段若是 `file://` 或 `\\host\share` 会被照开 | 只接受 `http(s)://`，否则回退到 Releases 页 |
| 8 | 安装路径手填成 `D:\Apps\WifiList\`（带尾斜杠）时，卸载自删命令里的 `\"` 会吃掉引号，目录清不干净 | `Path.Combine` 保留尾斜杠，拼进 `cmd /c ... rd /s /q "…\"` | `NormalizeDir()` 去掉尾部斜杠与粘贴带来的引号，安装与卸载都过一遍 |
| 9 | 程序正在运行时执行 `Setup.exe /S`，静默升级静默失败（退出码 3），`uninstall.exe /S` 也一样删不掉 exe | 只有交互路径会先 `CloseRunning()` | 静默分支（安装与卸载）先关闭正在运行的程序 |
| 10 | 绿色版压缩包里的 `README.txt` 还写着 v1.6.3 | 该文件没跟着版本号走 | 同步到 v1.6.9 |
| 11 | 删除 / 添加流程可被 `Application.DoEvents()` 重入 | 这两个入口没置 `_busy` | 补上重入保护 |
| 12 | 报告 JSON 不转义 `U+2028` / `U+2029` | `J()` 只处理了引号、尖括号与 `&` | 补两个分支，避免老引擎把行分隔符当成字符串结束 |
| 13 | 系统接口连接失败时提示里没有网络名 | 三种语言的 `w.apiConnectFail` 都只用了 `{1}`，`{0}` 被吞 | 文案补回 `{0}`（走 `WlanConnect` 的 `#` 名字才会命中这条） |

### 审核过但没改的

- 导出模板 HTML 的转义是完整的（`esc()` 覆盖 `& < > " '`，`J()` 把 `<` 写成 `\u003c`）：用 `#zzqa<img src=x>`、`#zzqa"quote` 两个临时档案实测，报告里没有任何原生标签，测完已删除。
- 详情区 DNS 值过长会省略号截断（三语共有，已知）。
- 同一 SSID 的多个档案共用「已显示 / 已隐藏」状态。
- 配置文件名字里含 `<` `>` `:` `|` `?` `*` 时 `netsh export` 无法落盘，该档案不会出现在列表里（已写进 README 常见问题，并给了 `--delete-profile` 的办法）。
- 命令行开关的输出跟随控制台代码页，在 Git Bash 管道里中文会显示为 GBK 乱码（GUI 子系统程序设 `Console.OutputEncoding` 无效，未强行改动）。

### 校验值

<!--SHA-->
