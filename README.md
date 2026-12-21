<p align="center">
  <img src="assets/scopeview-logo.png" width="168" height="168" alt="域见 ScopeView icon">
</p>

<h1 align="center">域见 ScopeView</h1>

<p align="center">
  更新 LSP 模块要逐个下载，逛仓库找新模块也得反复点开，还看不清哪些模块同时作用于某个应用？我来帮你。
  <br>
  Updating LSP modules one by one, opening repo entries to find new modules, and unsure which modules target the same app? I'm here to help.
  <br>
  一眼看清哪些 LSPosed 模块作用于某个应用，不用再逐个点开查找。
  <br>
  See at a glance which LSPosed modules target an app, without opening them one by one.
  <br>
  集中查看模块更新，支持单个更新和批量更新。
  <br>
  Check module updates in one place and update them individually or in a batch.
  <br>
  域见是独立的 Root 配套工具，无需激活 LSPosed 模块也可使用原有功能。
  <br>
  ScopeView is a standalone Root companion utility; its existing features work without activating the LSPosed module.
</p>

<p align="center">
  <a href="https://github.com/Xposed-Modules-Repo/io.github.zhongjitianqianguai.scopeview/stargazers"><img src="https://img.shields.io/github/stars/Xposed-Modules-Repo/io.github.zhongjitianqianguai.scopeview?style=for-the-badge&amp;logo=github&amp;label=Star" alt="GitHub Stars"></a>
  <a href="https://t.me/ScopeView_Offical"><img src="https://img.shields.io/badge/Telegram-Official_Group-26A5E4?style=for-the-badge&amp;logo=telegram&amp;logoColor=white" alt="Telegram Official Group"></a>
  <a href="https://t.me/zhongjitianqianguai3"><img src="https://img.shields.io/badge/Telegram-Release_Channel-26A5E4?style=for-the-badge&amp;logo=telegram&amp;logoColor=white" alt="Telegram Release Channel"></a>
</p>

<p align="center">
  你的 Star ⭐ 是我持续更新的最大动力。
  <br>
  Your Star ⭐ is my biggest motivation to keep updating ScopeView.
</p>

<p align="center">
  <a href="https://github.com/Xposed-Modules-Repo/io.github.zhongjitianqianguai.scopeview/releases">公开下载 / Downloads</a> · <a href="https://github.com/Xposed-Modules-Repo/io.github.zhongjitianqianguai.scopeview">官方索引 / Official index</a>
</p>

## 主要功能 / Features

- **发现模块**。按全部、未看和收藏浏览仓库，按日期筛选或按 Stars 排序。支持搜索、通道选择、隐藏已安装或已收藏的模块、一键看完和从「已忽略」恢复模块。<br>
  **Discover modules.** Browse All, Unseen and Saved, filter by date or sort by Stars. Search, switch channels, hide installed or saved modules, mark all as seen and restore modules from Ignored.
- **按需查看详情**：在卡片展开当前通道下载，另开详情查看 README、发布说明和历史版本；固定版本与下载入口便于跳过长文，APK 附件可在应用内下载、校验并通过 Root 或系统安装器安装。<br>
  **Details on demand:** Expand current-channel downloads in a card, or open details for the README, release notes and history. A fixed version and download shortcut bypasses long text; download and verify APK attachments in the app, then install with Root or the system installer.
- **按应用查看模块**：「本地」查看设备上的作用域配置。「仓库」按应用包名合并仓库声明和已安装 APK 的推荐，标明来源，默认显示有匹配模块的应用。<br>
  **Modules by app:** Local shows the scope settings on your device. Repo matches app package names against repository declarations and recommendations from installed APKs, labels each source and shows apps with matches by default.
- **查看模块更新**：跟随管理器的来源和通道检查已安装模块。手动下拉执行完整检查，已核实的单项更新可提前操作。<br>
  **Check module updates:** Check installed modules using the Manager’s source and channel. Pull down for a full check and act on individual updates as they are confirmed.
- **通知快捷入口**：默认开启，点击通知打开域见；授权 Root 和通知权限后，划掉后台仍保留入口，设置中可关闭并保存选择。<br>
  **Notification shortcut:** Enabled by default; tap to open ScopeView. With Root and notification permission granted, it remains after removing the app from Recents; turn it off in Settings with your choice saved.
- **优先显示更新**：有更新的模块始终排在前面，各组内保留你选择的排序规则。<br>
  **Updates first:** Modules with available updates always appear first, with your chosen sort order preserved within each group.
- **单个、多选或全部更新**：支持更新单个模块；「一键更新」在无选择时更新全部，有选择时只更新选中模块；Beta、Nightly 和多 APK 项目由你逐项选择或跳过，没有 APK 的更新需你确认跳过。<br>
  **Individual, selected or all updates:** Update one module, or use one button for all available updates without a selection and only selected modules with a selection; choose or skip each Beta, Nightly, or multi-APK item, and explicitly skip updates with no APK.
- **并行下载、有序安装**：单独点击多个模块时，最多三个下载并行，安装仍逐个执行；同一模块不重复排队，域见自身最后更新。<br>
  **Parallel downloads, ordered installs:** Start up to three individual downloads in parallel while installation stays sequential; avoid duplicate requests for the same module and update ScopeView itself last.
- **取消剩余任务**：等待当前更新完成，再停止后续更新。<br>
  **Cancel remaining updates:** Let the current update finish, then stop the remaining items.
- **搜索与排序**：按名称、包名和说明搜索，发现还可搜索作者。各列表分别保存排序。仓库作用域详情可单独选择已启用、已安装或未安装优先，再按组内规则排序。<br>
  **Search and sort:** Search names, package names and descriptions, plus authors in Discover. Each list saves its own sort order. In repository scope details, you can prioritize enabled, installed or uninstalled modules and sort within each group.
- **多语言界面**：默认跟随系统语言，也可手动选择简体中文、英文或俄语。<br>
  **Multiple languages:** Follow the system language by default or choose Simplified Chinese, English or Russian manually.
- **跳转管理器**：从模块详情打开 LSPosed 管理器中的对应模块。<br>
  **Open in Manager:** Open the corresponding module in LSPosed Manager from its details.

- **模块日志与诊断**。模块更新日志支持 Markdown。导出诊断日志时会对包名等信息脱敏，保留主题、模块状态和慢操作记录。分享前请检查内容。<br>
  **Module notes and diagnostics.** Read Markdown release notes. Exported diagnostics mask package names and include theme settings, module status and slow operations. Review the file before sharing.
- **安装包清理**：默认后台自动清理已安装或旧版本的缓存包与无任务使用的下载残余，扳手中可独立关闭或手动清理；保留待安装、较新版本、失败重试和自身更新核对所需文件。<br>
  **APK cleanup:** Automatically clear installed or older cached APKs and inactive download remnants by default; disable this separately or clean manually in Settings. Pending installs, newer versions, retry files and self-update verification files are retained.
- **忽略更新与卸载**：在模块卡片的「更多」中忽略此版本或始终忽略更新，可在设置恢复。忽略项从更新数量、批量更新和提醒中排除。符合条件的模块可确认后通过 Root 为当前 Android 用户卸载，其他模块沿用系统卸载入口，结果按实际安装状态核对。<br>
  **Ignore updates and uninstall:** From a module's More menu, ignore one version or all updates. Restore either in Settings. Ignored updates are excluded from counts, batch updates and reminders. Eligible modules can be uninstalled with Root for the current Android user after confirmation. Other modules use the system uninstaller, and ScopeView checks the result.

- **后台更新与提醒**：默认每四小时计划处理模块、作用域和发现列表，有更新时通知；进入应用先显示可操作的缓存。「进入应用时检查模块更新」单独控制，前台目录检查有十分钟冷却；返回前台的本地作用域读取独立静默进行。支持手动下拉刷新，不自动下载或安装；系统可能延后后台任务。<br>
  **Background refresh and reminders:** Schedule module, scope and Discover refreshes every four hours and notify about updates. Show actionable cached lists first. Foreground update checks have a separate switch and a ten-minute cooldown; local scope reads on return remain quiet and independent. Pull to refresh manually. No automatic downloads or installation; Android may delay background jobs.
- **配置备份**：在扳手中导出和导入用户设置、外观、标签位置、排序、收藏、忽略更新和自定义来源，包含有效默认值；不复制 Root、作用域、安装任务、APK 或目录缓存。<br>
  **Configuration backup:** Export and import user settings, appearance, tab position, sort order, bookmarks, ignored modules and custom sources, including effective defaults. Root state, scopes, installation tasks, APKs and catalog caches are excluded.
- **后台恢复**：可控制开机恢复与进程退出后的后台恢复，授权 Root 后提供一次性开机后备，不自动弹出界面；系统限制及主动强行停止仍按 Android 行为处理。<br>
  **Background recovery:** Control boot restoration and recovery after process exit, with a one-shot Root boot fallback when authorized and no automatic screen launch; Android restrictions and user force-stop remain respected.
- **M3E / MIUIX 外观**：选择基础风格、深浅模式、动态取色及自定义配色。液态玻璃、页面炫彩、底栏炫彩可单独开关。首页标签可显隐、拖动排序、自选启动页，栏体高度与底部距离分别设置。<br>
  **M3E / MIUIX appearance:** Choose a base style, light or dark mode, dynamic colors and a custom palette. Toggle liquid glass, colorful pages and colorful navigation independently. Show, hide or reorder tabs, choose a startup page, and adjust bar height and bottom spacing separately.

## 使用要求 / Requirements

- Android 13 或更高版本。<br>
  Android 13 or later.
- 使用 LSPosed，并允许域见读取已安装应用列表。<br>
  Use LSPosed and allow ScopeView to access the installed app list.
- 读取作用域、读取 LSPosed 本机仓库缓存及直接安装更新需要 Root 授权；更新目录也会从官方公开源刷新。<br>
  Root authorization is required to read scopes and LSPosed's local repository cache and to install updates directly; the catalog also refreshes from the public official source.

## 作用域 / Scope

作用域仅声明域见自身（`io.github.zhongjitianqianguai.scopeview`），无需勾选其他应用。<br>
The scope declaration only lists ScopeView itself (`io.github.zhongjitianqianguai.scopeview`); no other apps need to be selected.

Xposed 入口仅在域见主进程加载时写一条框架日志，不拦截应用行为；读取配置和更新模块仍通过 Root 完成，无需激活该模块。<br>
The Xposed entry only writes a framework log when ScopeView's main process loads and does not intercept app behavior; configuration reads and module updates still use Root and do not require module activation.

## 开始使用 / Getting started

1. 打开域见，尚未授权时每次启动主动尝试一次 Root 申请，也可使用明确的授权按钮手动重试。授权后读取本机作用域；应用列表受限时，可用 Root 补充当前用户的模块识别。<br>
   Open ScopeView for one proactive Root request per launch while permission is missing, or retry with the explicit grant button. After authorization, read local scopes; Root can supplement module discovery for the current user when the ordinary app list is restricted.
2. 在「作用域」选择「本地」查看已有配置，或选择「仓库」搜索目标应用，查看作者明确声明适用的模块。<br>
   In Scopes, use Local for existing settings or Repo to find modules explicitly declared for an installed app.
3. 进入应用先显示缓存；在列表下拉刷新模块、作用域和仓库目录。后台自动刷新默认开启，可在扳手中关闭。<br>
   Open cached lists first. Pull down on a list to refresh modules, scopes or the repository catalog. Background refresh is enabled by default and can be disabled in Settings.
4. 切换到模块更新列表，更新单个模块，或长按进入多选后使用「一键更新」；没有选择时该按钮更新全部。<br>
   Switch to Updates to update one module, or long-press to select modules and use the shared update button; without a selection it updates all.
5. 更新检查沿用管理器的来源和通道，兼容 Vector 的“仅正式版 / 包含预发布版”；联网失败时保留可用缓存。<br>
   Update checks follow the Manager’s source and channel, including Vector’s stable-only and prerelease-inclusive modes, and retain usable cached results when requests fail.

6. 打开「发现」，按日期筛选，在卡片内展开下载。点击卡片标题查看介绍和历史版本，或在「已忽略」中恢复模块。<br>
   Open Discover to filter by date and expand downloads on a card. Tap its title for the README and release history, or restore a module from Ignored.

## 使用说明 / Usage notes

域见只读显示作用域，不修改 LSPosed 配置。<br>
ScopeView displays scopes without modifying the LSPosed configuration.

已读取的关联会保存在域见本地；在管理器中取消勾选后，仍显示为“对此应用已停用”，并与模块总开关状态分开。未曾读取且已删除的关联无法还原，未安装或未识别模块仍隐藏。<br>
Associations already read are saved locally in ScopeView. After deselection in the Manager, they remain visible as disabled for that app, separately from the module switch. Deleted associations never read cannot be recovered; uninstalled or unrecognized modules remain hidden.

后台检查只发出提醒，下载和安装必须由你主动发起；Beta、Nightly 和多 APK 版本需要你选择，稳定版单 APK 可加入更新队列。<br>
Background checks only send reminders; downloads and installation require your explicit action; choose Beta, Nightly and multi-APK releases, while a stable release with one APK can enter the update queue automatically.

安装前会核验包名与版本，并保留 Android 的签名和兼容性检查。<br>
Package names and versions are verified before installation, while Android retains its signature and compatibility checks.

Root 安装失败时，可将已验证的 APK 交给系统安装器。<br>
If Root installation fails, the verified APK can be handed to the system installer.

签名冲突可在明确确认数据丢失风险后卸载再安装；不自动卸载模块，已知多用户或系统包限制会在删除前提示。<br>
For signature conflicts, confirm the data-loss risk before uninstalling and reinstalling. Modules are not uninstalled automatically, and known other-user or system-package restrictions are reported before removal.

作用域记录保留 Android 用户 ID，应用名称和已安装状态按当前用户显示。<br>
Scope records retain Android user IDs, while app names and installation status are resolved for the current user.

Android 的同包 APK 由多个用户共享，因此更新模块也会更新其他已安装该模块的用户所使用的程序代码。<br>
Android shares package code across users, so updating a module also updates the code used by other users who have that package installed.
