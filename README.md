<p align="center">
  <img src="assets/scopeview-logo.png" width="168" height="168" alt="域见 ScopeView icon">
</p>

<h1 align="center">域见 ScopeView</h1>

<p align="center">
  按应用查看 LSPosed 作用域，发现适用的模块，集中检查和安装更新。
  <br>
  See which LSPosed modules target each app, discover new modules and install updates in one place.
  <br>
  域见是独立的 Root 工具，只读取 LSPosed 配置，无需在管理器中激活域见模块。
  <br>
  ScopeView is a standalone Root utility that reads LSPosed settings without changing them. You don’t need to activate ScopeView in the manager.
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

### 作用域 → 仓库：给已安装的应用找模块 / Scopes → Repo

在「作用域」切换到「仓库」，搜索应用名或包名，点开应用就能看到声明支持它的模块，**包括你还没安装的模块**。<br>
Open **Scopes → Repo**, search for an installed app by name or package name, and tap it to see which modules declare support, **including ones you haven’t installed**.

- **怎么看结果**：域见用应用包名精确匹配仓库声明和已安装模块 APK 的推荐作用域。两处都匹配的模块只列一次。详情会标明来源和本地启用状态。<br>
  **Read the results.** ScopeView matches the exact package name against repository declarations and recommended scopes in installed module APKs. Each module appears once, with its sources and local activation status.
- **找不到应用时**：默认只显示有匹配模块的应用。在排序面板开启「显示没有模块声明支持的应用」，域见会记住你的选择。模块未声明作用域或信息尚未获取时也可能查不到。<br>
  **Can’t find an app?** By default, only apps with matches appear. Turn on “Show apps with no declared module support” in the sort panel. ScopeView remembers your choice. Modules may be missing if they haven’t declared a scope or their scope data hasn’t loaded yet.

### 作用域 → 本地：查看实际启用情况 / Scopes → Local

切换到「本地」查看设备上的 LSPosed 配置。模块总开关和对单个应用的勾选状态分开显示。仓库中列出的模块不一定已在本机启用。<br>
Switch to **Local** to check your device’s LSPosed configuration. The module’s main switch and its selection for each app are shown separately. A match in Repo doesn’t mean the module is enabled locally.

### 作用域筛选与操作 / Scope filters and actions

- **筛选与操作**：「本地」和「仓库」可分别筛选系统应用和用户应用。在详情页可打开应用，或确认后强制停止、重新启动目标应用。<br>
  **Filter and manage apps.** Filter system and user apps separately in Local and Repo. Open an app from its details page, or confirm before force-stopping or restarting it.
- **跳转管理器**：从模块详情打开 LSPosed 管理器中的对应模块。<br>
  **Open in Manager:** Open the corresponding module in LSPosed Manager from its details.
- **搜索与排序**：按名称、包名和说明搜索，发现还可搜索作者。各列表分别保存排序。仓库作用域详情可单独选择已启用、已安装或未安装优先，再按组内规则排序。<br>
  **Search and sort:** Search names, package names and descriptions, plus authors in Discover. Each list saves its own sort order. In repository scope details, you can prioritize enabled, installed or uninstalled modules and sort within each group.

### 模块更新 / Updates

- **边查边更新**：沿用管理器的来源和通道。下拉完整检查时可查看已读取的目录页数和已处理的模块数。查到新版就能操作，无需等全部查完。<br>
  **Update while checking.** ScopeView follows your manager’s source and channel. Pull down for a full check and track pages read and modules checked. Start an update as soon as it appears.
- **更新优先**：有更新的模块排在前面，各组内沿用你选择的排序。<br>
  **Updates first.** Modules with updates appear first. Each group keeps your preferred sort order.
- **单个、多选或全部更新**：点击卡片查看仓库收录模块的介绍和历史版本。长按可更新的模块进入多选。「一键更新」只处理选中项，未选择时更新全部可更新项。<br>
  **Update one, several or all.** Tap a listed module’s card for its description and version history. Long-press an updatable module to select several. The batch button updates your selection, or all available updates if nothing is selected.
- **选择 APK**：可用正则表达式匹配文件名，模块专用规则优先于全局规则。稳定版有多个 APK 时，只有唯一匹配才自动选中。规则留空可让指定模块始终手选。Beta 和 Nightly 仍需确认。<br>
  **Choose an APK.** Match filenames with regular expressions. Module rules override the global rule. For stable releases with multiple APKs, automatic selection requires exactly one match. Save a blank module rule to always choose manually. Beta and Nightly still require confirmation.
- **并行下载、有序安装**：单独点击多个模块时，最多三个下载并行，安装仍逐个执行；同一模块不重复排队，域见自身最后更新。<br>
  **Parallel downloads, ordered installs:** Start up to three individual downloads in parallel while installation stays sequential; avoid duplicate requests for the same module and update ScopeView itself last.
- **取消剩余任务**：等待当前更新完成，再停止后续更新。<br>
  **Cancel remaining updates:** Let the current update finish, then stop the remaining items.
- **忽略更新与卸载**：在模块卡片的「更多」中忽略此版本或始终忽略更新，可在设置恢复。忽略项从更新数量、批量更新和提醒中排除。符合条件的模块可确认后通过 Root 为当前 Android 用户卸载，其他模块沿用系统卸载入口，结果按实际安装状态核对。<br>
  **Ignore updates and uninstall:** From a module's More menu, ignore one version or all updates. Restore either in Settings. Ignored updates are excluded from counts, batch updates and reminders. Eligible modules can be uninstalled with Root for the current Android user after confirmation. Other modules use the system uninstaller, and ScopeView checks the result.

### 发现与阅读 / Discover and read

- **浏览仓库**：按名称、包名、简介或作者搜索，可按 Stars 排序、切换发布通道、按月份筛选，或隐藏已安装和已收藏的模块。忽略的模块可在「已忽略」恢复，即使已从仓库下架。<br>
  **Browse the catalog.** Search by name, package, description or author. Sort by stars, switch release channels, filter by month or hide installed and saved modules. Restore ignored modules from the Ignored list even after delisting.
- **管理未看记录**：「未看」显示当前筛选下的数量。**「一键看完」会标记整个目录的未看项，包括筛选范围外的模块。**<br>
  **Track unseen modules.** The unseen count reflects your filters. **Mark all as seen applies to the entire catalog, including filtered-out modules.**
- **按需查看详情**：在卡片展开当前通道下载，另开详情查看 README、发布说明和历史版本；固定版本与下载入口便于跳过长文，APK 附件可在应用内下载、校验并通过 Root 或系统安装器安装。<br>
  **Details on demand:** Expand current-channel downloads in a card, or open details for the README, release notes and history. A fixed version and download shortcut bypasses long text; download and verify APK attachments in the app, then install with Root or the system installer.
- **按需翻译**：默认关闭。在设置中开启后，可翻译简介、版本摘要、README 和更新日志，随时切回原文。目标语言可跟随界面或单独指定。<br>
  **Optional translation.** Turn on translation in Settings to translate descriptions, version summaries, READMEs and changelogs. Use the app language or choose another target language. Switch back to the original at any time.

### 外观与导航 / Appearance and navigation

- **两套外观**：在 Material 3 Expressive (M3E) 和 MIUIX 之间切换，保留阅读位置。可选深浅模式、动态取色或自定义配色，分别开关液态玻璃、页面炫彩和导航炫彩。旧版 COUI 设置和备份会迁移到 M3E。<br>
  **Two themes.** Switch between Material 3 Expressive (M3E) and MIUIX without losing your place. Choose light or dark mode, dynamic colors or a custom palette. Control liquid glass, page colors and navigation effects separately. Older COUI preferences and backups migrate to M3E.
- **自定义更新卡片**：调整版本、简介和操作区的顺序与间距，实时预览并分享布局。打开布局文件先预览，点「应用」才生效，无需安装 APK。<br>
  **Customize update cards.** Reorder the version, description and actions, adjust spacing and preview changes live and share layouts. Opening a layout file shows a preview. Tap Apply to use it. No APK is required.
- **首页导航**：显示、隐藏或拖动排序各标签，自选启动页。导航栏可放在顶部、底部或悬浮在底部。隐藏「设置」标签后，仍可从右上角扳手进入设置。<br>
  **Home navigation.** Show, hide or drag tabs to reorder them and choose a startup page. Place navigation at the top, at the bottom or in a floating bottom bar. If you hide Settings, use the wrench in the upper right.
- **多语言界面**：默认跟随系统语言，也可手动选择简体中文、英文或俄语。<br>
  **Multiple languages:** Follow the system language by default or choose Simplified Chinese, English or Russian manually.

### 后台与维护 / Background tasks and maintenance

- **通知快捷入口**：默认开启，点击通知打开域见；授权 Root 和通知权限后，划掉后台仍保留入口，设置中可关闭并保存选择。<br>
  **Notification shortcut:** Enabled by default; tap to open ScopeView. With Root and notification permission granted, it remains after removing the app from Recents; turn it off in Settings with your choice saved.
- **后台更新与提醒**：默认每四小时计划处理模块、作用域和发现列表，有更新时通知；进入应用先显示可操作的缓存。「进入应用时检查模块更新」单独控制，前台目录检查有十分钟冷却；返回前台的本地作用域读取独立静默进行。支持手动下拉刷新，不自动下载或安装；系统可能延后后台任务。<br>
  **Background refresh and reminders:** Schedule module, scope and Discover refreshes every four hours and notify about updates. Show actionable cached lists first. Foreground update checks have a separate switch and a ten-minute cooldown; local scope reads on return remain quiet and independent. Pull to refresh manually. No automatic downloads or installation; Android may delay background jobs.
- **配置备份**：在设置中导出和导入用户设置、外观、标签位置、排序、收藏、发现页忽略列表、忽略更新和自定义来源，包含有效默认值；不复制 Root、作用域、安装任务、APK 或目录缓存。<br>
  **Configuration backup:** Export and import user settings, appearance, tab position, sort order, bookmarks, ignored Discover entries, ignored updates and custom sources, including effective defaults. Root state, scopes, installation tasks, APKs and catalog caches are excluded.
- **后台恢复**：可控制开机恢复与进程退出后的后台恢复，授权 Root 后提供一次性开机后备，不自动弹出界面；系统限制及主动强行停止仍按 Android 行为处理。<br>
  **Background recovery:** Control boot restoration and recovery after process exit, with a one-shot Root boot fallback when authorized and no automatic screen launch; Android restrictions and user force-stop remain respected.
- **模块日志与诊断**。模块更新日志支持 Markdown。导出诊断日志时会对包名等信息脱敏，保留主题、模块状态和慢操作记录。分享前请检查内容。<br>
  **Module notes and diagnostics.** Read Markdown release notes. Exported diagnostics mask package names and include theme settings, module status and slow operations. Review the file before sharing.
- **安装包清理**：默认后台自动清理已安装或旧版本的缓存包与无任务使用的下载残余，设置中可独立关闭或手动清理；保留待安装、较新版本、失败重试和自身更新核对所需文件。<br>
  **APK cleanup:** Automatically clear installed or older cached APKs and inactive download remnants by default; disable this separately or clean manually in Settings. Pending installs, newer versions, retry files and self-update verification files are retained.

## 使用要求 / Requirements

- Android 13 或更高版本。<br>
  Android 13 or later.
- 使用 LSPosed，并允许域见读取已安装应用列表。<br>
  Use LSPosed and allow ScopeView to access the installed app list.
- 读取作用域、读取 LSPosed 本机仓库缓存及直接安装更新需要 Root 授权；更新目录也会从官方公开源刷新。<br>
  Root authorization is required to read scopes and LSPosed's local repository cache and to install updates directly; the catalog also refreshes from the public official source.

## 域见自身的作用域 / ScopeView’s own scope

作用域仅声明域见自身（`io.github.zhongjitianqianguai.scopeview`），无需勾选其他应用。<br>
The scope declaration only lists ScopeView itself (`io.github.zhongjitianqianguai.scopeview`); no other apps need to be selected.

Xposed 入口仅在域见主进程加载时写一条框架日志，不拦截应用行为；读取配置和更新模块仍通过 Root 完成，无需激活该模块。<br>
The Xposed entry only writes a framework log when ScopeView's main process loads and does not intercept app behavior; configuration reads and module updates still use Root and do not require module activation.

## 开始使用 / Getting started

1. 打开域见，尚未授权时每次启动主动尝试一次 Root 申请，也可使用明确的授权按钮手动重试。授权后读取本机作用域；应用列表受限时，可用 Root 补充当前用户的模块识别。<br>
   Open ScopeView for one proactive Root request per launch while permission is missing, or retry with the explicit grant button. After authorization, read local scopes; Root can supplement module discovery for the current user when the ordinary app list is restricted.
2. 在「作用域 → 本地」查看已配置的模块，或在「作用域 → 仓库」按应用查找可选模块。首次使用时，如果提示缺少应用列表或仓库目录，下拉刷新即可。<br>
   Open Scopes → Local to check configured modules, or Scopes → Repo to find modules for an app. Pull down to refresh if the app list or catalog is missing.
3. 进入应用先显示缓存；在列表下拉刷新模块、作用域和仓库目录。后台自动刷新默认开启，可在设置中关闭。<br>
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

后台检查只发出提醒。下载和安装由你主动发起，可在按钮上查看下载进度，随后查看校验和安装状态。<br>
Background checks only send reminders. You start downloads and installations. The button shows download progress, followed by verification and installation status.

安装前核验 APK 包名和版本，更新时还会检查签名是否与已安装版本兼容。<br>
ScopeView verifies the package name and version before installation. For updates, it also checks signing compatibility with the installed version.

Root 安装失败时，可将已验证的 APK 交给系统安装器。<br>
If Root installation fails, the verified APK can be handed to the system installer.

签名冲突可在明确确认数据丢失风险后卸载再安装；不自动卸载模块，已知多用户或系统包限制会在删除前提示。<br>
For signature conflicts, confirm the data-loss risk before uninstalling and reinstalling. Modules are not uninstalled automatically, and known other-user or system-package restrictions are reported before removal.

作用域记录保留 Android 用户 ID，应用名称和已安装状态按当前用户显示。<br>
Scope records retain Android user IDs, while app names and installation status are resolved for the current user.

Android 的同包 APK 由多个用户共享，因此更新模块也会更新其他已安装该模块的用户所使用的程序代码。<br>
Android shares package code across users, so updating a module also updates the code used by other users who have that package installed.

## 支持作者<br>Support the author

如果你愿意赞赏，可以用微信扫描下方的码。<br>
To support the project, scan the code below with WeChat.

<a href="./assets/wechat-appreciation.jpg"><img src="./assets/wechat-appreciation.jpg" alt="微信赞赏码 / WeChat appreciation code" width="420"></a>
