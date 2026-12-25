# 4.3.3

> [!note]- English
>
> ## Performance
>
> - Non-blocking startup: moved Pro license re-verification off the `onload` critical path with a 10s request timeout, and decoupled layout-ready initialization from full vault memo scanning so Obsidian opens without waiting on network or disk scans.
> - Zero startup subprocesses: PKMer OAuth and free users no longer spawn `REG.exe` / `ioreg` at startup to resolve a machine ID; desktop OAuth binds synchronously to the device key while legacy activation codes remain supported on demand.
> - Lazy binary vector index: switched local vector storage from full-load JSON (`vectors/index.json`) to an on-demand binary Int8-quantized index (`vectors/index.bin`), cutting disk size by ~17x, parse time by >100x, and startup vector load cost to zero with automatic one-time migration.

> [!tips]+ 中文
>
> ## 性能优化
>
> - 启动非阻塞化：将 Pro 授权在线复核移出插件 `onload` 阻塞链路并为认证请求增加 10 秒超时保护，同时解除 `onLayoutReady` 对全库扫描的串行等待，避免弱网或大库拖慢 Obsidian 启动时间。
> - 去除启动期设备标识子进程：PKMer OAuth 与免费用户启动时不再拉起 `REG.exe` / `ioreg` 外部子进程，桌面端 OAuth 改为同步读取本机设备标识，旧版激活码按需兼容不受影响。
> - Super 向量索引懒加载与二进制压缩：本地向量库由启动全量读取 JSON（`vectors/index.json`）升级为按需懒加载的紧凑 Int8 量化二进制格式（`vectors/index.bin`），磁盘体积压缩约 17 倍、解析提速超 100 倍、启动向量开销降至零，并支持旧索引自动一次性迁移。

# 4.3.2

> [!note]- English
>
> ## Fixes
>
> - Settings modal fix: fixed clicking "Open Settings" or feature shortcut cards doing nothing on Obsidian 1.16+ by dynamically subclassing Obsidian's `PopoutModal` behind `requireApiVersion('1.13.0')` so its internal `windowHost` initializes properly and follows the native "Open settings in new window" preference.

> [!tips]+ 中文
>
> ## 修复
>
> - 修复 Obsidian 1.16+ 无法打开设置：修复新版 Obsidian 中点击「打开设置」及功能快捷卡片无响应的问题，改为在 `requireApiVersion('1.13.0')` 门控下动态继承 Obsidian `PopoutModal` 基类以正确初始化内部 `windowHost`，同时遵循原生的「在新窗口中打开设置」开关。

# 4.3.1

> [!note]- English
>
> ## Changes
>
> - WebP image compression: pasted, dragged, selected, HTTP-imported, and WeChat-received static images (PNG/JPEG/BMP/TIFF) are automatically resized (max 2560px) and compressed to WebP before saving to the vault; SVG vectors and multi-frame animated GIF/WebP are preserved as is.
> - Image picker format support: added `image/webp` to the composer file picker accept list.

> [!tips]+ 中文
>
> ## 变更
>
> - 图片自动压缩转 WebP：编辑器选图、粘贴、拖拽、全局摘录、卡片内插图、本地 HTTP API 与微信收图在落盘前自动将静态位图（PNG / JPEG / BMP / TIFF）等比限制长边至 2560px 并压缩转为 WebP；SVG 矢量图与多帧动图（GIF / 动画 WebP）自动原样保留。
> - 补全图片选择器格式：编辑器选图窗口支持直接选择 `image/webp` 文件。

# 4.3.0

> [!note]- English
>
> ## Changes
>
> - Thino One access: active Thino One subscriptions now unlock Thino Pro features in Obsidian and Morz while subscribed, with periodic online verification; existing perpetual Thino Pro licenses remain independent and unaffected.
> - Encrypted note AI protection: notes encrypted individually or under account-level sync encryption are automatically blocked from being sent to cloud AI providers.
> - AI credit balance: added PKMer AI credit balance indicators, refresh controls, credit gate protection for drafts, and quick top-up links across Settings, Super Chat, and inline prompts.
> - Pricing links: updated subscription links in plugin settings and documentation to point to the Thino One page.

> [!tips]+ 中文
>
> ## 变更
>
> - Thino One 订阅：支持使用有效的 Thino One 订阅在 Obsidian 与 Morz 中解锁有效期内的本地 Thino Pro 权益并定期在线复核；原有独立买断的 Thino Pro 永久授权不受影响。
> - 加密笔记 AI 保护：单条加密笔记及账号开启端到端同步加密后，自动拦截云端 AI 请求，防止加密或私密内容外发。
> - AI 积分余额：在设置、Super 对话与行内入口新增 PKMer AI 积分余额显示、刷新与快捷充值入口；积分耗尽时保留草稿并提示前往 PKMer 个人中心充值。
> - 定价入口：插件设置与说明文档中的订阅链接统一指向 Thino One 定价页。

# 4.2.0

> [!note]- English
>
> ## Changes
>
> - End-to-end encryption: added cross-platform note encryption (`thino-enc:v1`) interoperable with Thino Desktop, Thino Mobile and Thino Web using the same master password. You can encrypt individual memos, toggle encryption in the composer, unlock and edit encrypted memos in place, or lock the current session anytime.
> - Sync encryption: added a one-way account-level Sync Encryption toggle in Sync settings. Enabling it first encrypts existing plaintext memos in the vault, then permanently locks the account so servers reject plaintext uploads, with clear recovery instructions in case the master password is lost.
> - Full local export: added offline full-data export in Settings with four formats — Markdown (`.md`), JSON (`.json`), HTML (`.html`) and a daily-notes ZIP archive (`.zip`). Unlocked encrypted memos are decrypted automatically during export.
> - Morz support: added the Thino for Morz packaging target and host integration so Thino can run inside Morz with PKMer sign-in and official Thino Web sync.

> [!tips]+ 中文
>
> ## 变更
>
> - 端到端加密：新增跨端统一的笔记加密方案（`thino-enc:v1`），与 Thino 桌面端、移动端及 Thino Web 共用同一主密码互通解密。支持单条笔记加解密、写作框发送即加密、卡片解锁后原地编辑重加密以及随时上锁当前会话。
> - 同步加密：在同步设置中新增账号级单向「同步加密」开关。开启前会自动加密当前库全部存量明文笔记，开启后永久锁定并由服务端拦截明文上传，同时提供密钥丢失后从已解锁端导出再重导入的恢复提示。
> - 完整本地导出：设置中新增纯本地完整数据导出，提供 Markdown（`.md`）、JSON（`.json`）、HTML（`.html`）与按天分文件的日记压缩包（`.zip`）四种格式；已解锁的加密笔记会自动导出为明文。
> - Morz 适配：新增 Thino for Morz 构建产物与宿主集成，支持在 Morz 中登录 PKMer 并使用官方 Thino Web 同步服务。

# 4.1.0

> [!note]- English
>
> ## Changes
>
> - Phone sidebar: Thino's sidebar now opens in Obsidian's own left drawer, with the sidebar button, a swipe or the command. A switch at the bottom moves between the Thino and the Obsidian side, so files and bookmarks stay one tap away, and All Thino in the sidebar takes you back to the list.
> - Phone header: the search box uses all the free width, and pages show their name there. In the 4.0 layout the search box is no longer repeated in the sidebar.
> - Loading: reading all notes at startup takes less time, about 10% less on desktop and 30% less in phone mode in our test with 10,000 notes.
>
> ## Fixes
>
> - Phone header: it no longer moves down while you scroll, open the sidebar or change pages.
> - Editing: with some hand-written entry formats, an edit could change the thino next to the one you edited. Thino now finds the exact entry.
> - Saving: text typed while the previous save is still running is no longer lost.
> - Flow view: when notes changed while you typed in a row, the text could end up in another thino. The row now keeps the focus and your text, and new rows appear in the list right after saving.
> - Escape: pressing it in Thino no longer jumps to a note in another tab.
> - Search: in Obsidian 1.12, global search opens again while the cursor is in the Thino editor.
> - Saved queries: one damaged entry no longer hides all the others.

> [!tips]+ 中文
>
> ## 变更
>
> - 手机侧栏：Thino 侧栏改为在 Obsidian 自带的左侧抽屉中打开，点侧栏按钮、滑动或用命令都可以。底部的切换按钮可在 Thino 与 Obsidian 两侧之间来回切换，文件列表、书签等仍然一点即达；侧栏中的“全部 Thino”可回到列表。
> - 手机顶栏：搜索框占满剩余宽度，各页面在顶栏显示名称。4.0 布局的侧栏中不再重复显示搜索框。
> - 加载：启动时读取全部笔记更快。以 1 万条笔记测试，桌面端用时减少约 10%，手机模式减少约 30%。
>
> ## 修复
>
> - 手机顶栏：滚动、打开侧栏或切换页面时不再向下移动。
> - 编辑：部分手写格式的条目在编辑时，可能改到相邻的另一条 Thino；现在会准确找到所编辑的条目。
> - 保存：上一次保存尚未完成时继续输入的文字不再丢失。
> - Flow 视图：在某一行输入时如有笔记变化，文字可能写进另一条 Thino；现在焦点和文字都会留在原来的行，新建的行保存后也会立即出现在列表中。
> - Esc：在 Thino 中按下后不再跳到其他标签页的笔记。
> - 搜索：在 Obsidian 1.12 中，光标位于 Thino 编辑器时可以正常打开全局搜索。
> - 检索式：一条损坏的记录不再导致其余检索式全部消失。

# 4.0.2

> [!note]- English
>
> ## Fixes
>
> - Onboarding: the options no longer cover the Next step button. The steps now scroll inside the card while the step buttons stay at the bottom, including in narrow or short panes, where the guide could not be scrolled before.
> - Onboarding: on phones with Obsidian's floating navigation bar, the bar no longer covers the Next step and Skip buttons, and the text fields show a visible box again.
>
> ## Changes
>
> - Onboarding: redesigned in the 4.0 style, with an oil-painting header and step progress, a profile preview with a painted cover, layout cards with miniature previews, and a status card for the daily notes plugin.

> [!tips]+ 中文
>
> ## 修复
>
> - 新手引导：选项不再遮挡“下一步”按钮。各步骤内容改为在卡片内滚动，步骤按钮固定在底部；在较窄或较矮的窗格中也是如此，此前这些情况下引导无法滚动。
> - 新手引导：在使用 Obsidian 悬浮导航栏的手机上，导航栏不再遮住“下一步”和“跳过”按钮，文本输入框也重新显示边框。
>
> ## 变更
>
> - 新手引导：改为 4.0 风格，包括油画头图与步骤进度、油画封面的个人资料预览、带缩略预览的布局卡片，以及日记插件状态卡片。

# 4.0.1

> [!note]- English
>
> ## New
>
> - Editor: drag the composer's bottom edge to make it taller or shorter (the top edge when the editor sits at the bottom). Text can still grow past that height before it scrolls, the size is remembered on each device, and double-clicking the edge resets it.
>
> ## Fixes
>
> - Search: in the 4.0 layout, the filter panel opened from the arrow in the sidebar search box now appears as a card under the search box, instead of as unstyled text along the right edge of the window.
> - Local storage: drafts, caches and view preferences are now kept per vault. In current Obsidian versions Thino did not pick up the vault ID, so vaults on the same device shared them.

> [!tips]+ 中文
>
> ## 新增
>
> - 编辑器：拖动输入框底边即可调整高度（编辑器位于底部时拖动顶边）。内容更多时仍会继续长高再滚动；高度按设备记住，双击边缘恢复默认。
>
> ## 修复
>
> - 搜索：4.0 布局中，侧栏搜索框右侧箭头打开的筛选面板现在显示为搜索框下方的卡片，不再以无样式文字出现在窗口最右侧。
> - 本地存储：草稿、缓存与视图偏好改为按库分别保存。此前在新版 Obsidian 中未能取得库的 ID，同一设备上的多个库会共用这些数据。

# 4.0.0

> [!note]- English
>
> ## New
>
> - Thino 4.0 workbench layout: introduced a clean two-column workbench layout inspired by Thino Desktop, featuring a collapsible left navigation rail (All Thino / TODO / Archive, collapsible More menu, Filters, independent scrolling Tags, and an expandable daylight/dusk oil-painting stats card with an inline heatmap toggle), a minimalist top bar with segmented view switching, a floating card composer, and a centered reading timeline. Automatically adapts 100% to Obsidian's active light/dark and community themes; existing vaults upgrade automatically on first load and can switch back to **Modern**, **Classic**, or **Focus** anytime from the sidebar footer or **Settings → Interface → Theme for Thino**.
> - Startup performance: eliminated 100% of CSS `:has()` selectors across the entire plugin stylesheet (668 → 0) and removed excessive GPU compositing layers; unified the background Web Worker with cached dataset projections and zero-copy `Int32Array` index transfers; eliminated Ctrl+R and tab-switch UI stalls via single-flight fetching, `vault.cachedRead` concurrency slicing, and O(1) hash sampling.
> - WYSIWYG card editing: cards in Obsidian editor mode now render directly with a read-only CodeMirror 6 Live Preview instance and hot-swap via `Compartment` into editable mode on double-click (zero layout jump, cursor lands at click point, Callouts stay styled while editing and support single-click editing, click outside auto-saves); a shared viewport window + pre-warmed LRU pool unmounts off-screen editors while keeping actively edited cards pinned. Pure WYSIWYG Live Preview is now unified on by default while preserving 100% of Obsidian and third-party editor plugins.
> - Share image rewrite: replaced the Shadow DOM + `MarkdownRenderer` capture flow with Obsidian's native read-only Live Preview editor for instant 0ms real-time preview, paired with a faster on-demand high-DPI PNG exporter and a quick `1× / 2× / 3×` export scale selector.
> - Visual refresh: redesigned the Settings overview page with offline daylight/dusk oil-painting hero art, live Pro & sync badges, and 8 quick-jump cards; rebuilt the Statistics dashboard (KPI Bento grid, smooth area trend charts, clickable Top 10 tag ranking); upgraded FSRS Daily Review & Random Review; redesigned the Modern sidebar status panel and desktop sticky-rail Changelog timeline.
>
> ## Changes
>
> - Focus layout: its styles now ship as a separate CSS snippet instead of inside the plugin. To keep using Focus, download `thino-focus.css` from the `themes` folder of the [Thino repository](https://github.com/Quorafind/Obsidian-Thino/tree/main/themes) and turn it on under **Settings → Appearance → CSS snippets**. Thino shows a notice with the link when Focus is selected without it.
> - Editor: removed the clipboard **Paste** button and its "Show clipboard paste button on focus" setting.

> [!tips]+ 中文
>
> ## 全新 4.0 里程碑
>
> - Thino 4.0 桌面端同款双栏工作台布局：全新引入与 Thino 桌面端一脉相承的双栏工作台——左侧可折叠导航栏（全部 Thino / 待办 / 归档、可折叠「更多」入口、筛选、独立滚动标签树、以及左下角可展开/收起的昼夜油画统计卡与内嵌热力图切换）、右侧极简顶栏（上下文标题、计数、分段式视图切换胶囊与同步状态）+ 居中悬浮圆角编辑器与日期分组卡片流。配色 100% 跟随 Obsidian 全局浅色/深色及任意社区主题变量；老用户升级后默认自动体验 4.0 布局，同时可在左栏底部或「设置 → 界面 → Thino 主题」随时一键切回 **Modern**、**Classic** 或 **Focus** 布局。
> - 架构与启动性能大跃迁：彻底清零全插件样式表中的全部 668 条 CSS `:has()` 选择器（归零至 0）并消除多余 GPU 合成层风暴；收口后台数据缓存 Web Worker 并采用零拷贝 `Int32Array` 索引回传；配合 Single-Flight 去重、`vault.cachedRead` 分片读取与 O(1) 哈希抽样，大幅消除 `Ctrl+R` 重载与标签页切换时的界面阻塞。
> - 统一 CM6 纯净所见即所得卡片与原地直接编辑：Obsidian 编辑器模式下卡片直接基于只读 CodeMirror 6 Live Preview 渲染，双击通过 `Compartment` 原地零闪烁热切换为编辑态（光标直落点击处、Callout 保持原生卡片样式且编辑态单击即编、点击外部自动保存），配合共享视口窗口与预热 LRU 实例池，超出视界自动卸载释放内存；全站默认统一开启纯净所见即所得，同时完整保留所有 Obsidian 及第三方编辑器插件。
> - 分享卡片引擎重写：彻底移除 Shadow DOM 与 `MarkdownRenderer` 后台截图，改用 Obsidian 原生只读 Live Preview 实现 0ms 实时所见即所得预览，并全新重写按需高速高清 PNG 导出引擎，导出栏新增 `1× / 2× / 3×` 清晰度快选。
> - 全站美学焕新：重构设置总览页（离线昼/夜双版油画头图、实时 Pro/同步状态与 8 项快捷入口）、统计页（KPI Bento 网格、平滑面积趋势图与热门标签 Top 10 排行）、FSRS 每日回顾与随机回顾、Modern 侧栏状态卡与桌面端左侧吸顶版本号更新日志时间轴。
>
> ## 调整
>
> - Focus 布局：样式改为独立的 CSS 代码片段，不再内置于插件。继续使用 Focus 请从 [Thino 仓库](https://github.com/Quorafind/Obsidian-Thino/tree/main/themes)的 `themes` 目录下载 `thino-focus.css`，并在「设置 → 外观 → CSS 代码片段」中启用；未启用片段时选择 Focus，Thino 会弹出带链接的提示。
> - 编辑器：移除剪贴板「粘贴」按钮及「聚焦时显示剪贴板粘贴按钮」设置。

# 3.3.2

> [!note]- English
>
> ## Fixes
>
> - Card dialog: clicking a MARK or block link in the card body switches directly to the linked thino (or opens the linked note), instead of doing nothing on desktop or restarting Obsidian on mobile.
> - Pro activation: temporary network errors when refreshing a PKMer token no longer drop your sign-in, login state is stored per device instead of overwriting other synced devices through `data.json`, and Pro notices now explain the specific cause with a retry option when offline.
> - Layout: responsive layout now follows the Thino pane's own width so Modern's three columns fall back cleanly to two columns in narrow splits without clipping the sidebar, and card width, borders, and controls follow Obsidian's theme tokens.

> [!tips]+ 中文
>
> ## 修复
>
> - 卡片阅读视图：点击卡片正文中的 MARK 或块引用链接会直接跳转到对应的 Thino（或打开对应笔记），不再在桌面端无响应或在移动端导致 Obsidian 崩溃重启。
> - 专业版激活：启动时若因网络波动导致 PKMer 令牌刷新失败，不再清除本机登录状态；登录与设备状态改为在各自设备本地保存，多设备同步 `data.json` 不再互相覆盖；Pro 提示统一说明具体原因，并在无法连接时提供「重新检查」按钮。
> - 布局与外观：响应式布局改为跟随 Thino 面板自身宽度，窄窗口或分屏下 Modern 三栏会自动回退为两栏，不再裁切侧边栏；卡片宽度、边框与按钮样式跟随 Obsidian 主题变量。

# 3.3.1

> [!note]- English
>
> ## Fixes
>
> - Share image: math formulas are laid out properly (fractions, sub- and superscripts, `cases` braces) instead of showing as plain text.
> - Bulk tag edit: every tag of the selected thinos can be removed (only the first tag of each thino was listed), removing `#tag` no longer touches `#tag/child` or `#tagged`, and a tag a thino already has is not added again.
> - With "Auto-reveal current file" on, switching to Thino no longer makes the file explorer jump to an unrelated note.
> - "Append date when task done" now also applies when you tick the checkbox of a task thino itself (in the list and in the calendar), and the date is removed when you untick it.
> - An empty gallery shows the "Return to home page" button again.
> - Marking several thinos in a row puts each MARK link on its own line.

> [!tips]+ 中文
>
> ## 修复
>
> - 分享图片：数学公式正常排版（分式、上下标、分段函数大括号），不再显示成纯文字。
> - 批量编辑标签：所选 Thino 的所有标签都能删除（之前每条只列出第一个标签）；删除 `#标签` 不会再误删 `#标签/子标签` 或 `#标签xx`；已有的标签不会重复添加。
> - 开启「自动定位当前文件」时，切换到 Thino 不会再让文件树跳到无关的笔记。
> - 「任务完成时添加完成日期」现在对 Thino 本身的任务勾选框同样生效（列表和日历中都是），取消勾选时会去掉日期。
> - 画廊为空时也会显示「返回首页」按钮。
> - 连续「引用」多条 Thino 时，每条引用链接单独占一行。

# 3.3.0

> [!note]- English
>
> ## New
>
> - Share image: new "Image export scale" setting (1×, 1.5×, 2×, 3×). 2× keeps the previous output; a lower scale renders faster.
> - Multi-file: new "File name format" for new thino files, e.g. `YYYYMMDDHHmmss`. `{id}` inserts the thino id and `/` creates sub folders.
>
> ## Fixes
>
> - Editing a multi-line thino no longer leaves a copy of its old text behind, and deleting several thinos of the same note at once no longer removes the wrong one.
> - "Copy link" on a multi-line thino puts the block id where Obsidian finds it, so the link and the embed work.
> - With "Insert after" set to a heading, a new thino goes to the end of that section instead of into the table of an earlier thino.
> - Daily notes kept in year folders (format such as `YYYY/MM-DD`) keep their year instead of showing the current one.
> - Multi-file: only notes in the configured folder and its sub folders are read, notes with an empty body show with their title, and editing a thino never changes its properties.
> - Tags in the properties of a multi-file note show in the tag list and filter correctly (with or without `#`); such notes no longer count as "No tags".
> - Share image on phones: the generated image no longer overlaps or gets cut off, the dialog stays clear of the status bar, and framed cards fit the screen.
> - Long math formulas scroll inside the card on narrow screens.
> - The "Top" button no longer covers the end-of-list text.
> - Focus layout on phones: the compose bar and toolbar stay clear of Obsidian's navigation bar, and Save always saves.
> - Random review starts at the first card after a refresh.
> - Ticking a sub-task keeps the list where it is.
> - Mobile: the bottom editor folds back into its button when the list scrolls.
> - Vim mode: Esc first leaves insert mode instead of closing the fullscreen editor.
> - The daily notes folder warning shows at most once per session and no longer appears for unrelated multi-file folders.
> - `obsidian thino add` turns `\n` and `\t` into line breaks and tabs.

> [!tips]+ 中文
>
> ## 新功能
>
> - 分享图片：新增「图片导出倍率」设置（1×、1.5×、2×、3×）。2× 与之前输出相同，调低生成更快。
> - 多文件：新增「文件名格式」，用于新建的 Thino 文件，例如 `YYYYMMDDHHmmss`。`{id}` 代表 Thino id，`/` 可创建子文件夹。
>
> ## 修复
>
> - 编辑多行 Thino 后不再残留一份旧内容；同一篇笔记里批量删除多条 Thino 时不再误删相邻的条目。
> - 对多行 Thino「复制链接」时，块 ID 写在 Obsidian 能识别的位置，链接和嵌入都能正常使用。
> - 「插入到…之后」设为标题时，新 Thino 追加到该小节末尾，不再插进前一条 Thino 的表格中间。
> - 日记按年份分文件夹（如格式 `YYYY/MM-DD`）时保留原来的年份，不再全部显示为今年。
> - 多文件：只读取设置的文件夹及其子文件夹；正文为空的笔记会显示其标题；编辑 Thino 不会改动属性。
> - 多文件笔记属性中的标签会出现在标签列表中并能正确筛选（带不带 `#` 都可以），这类笔记也不再被算作「无标签」。
> - 手机端分享图片：生成的图片不再错位或被裁切，对话框避让状态栏，带外框的卡片也能完整显示在屏幕内。
> - 窄屏上过长的数学公式可在卡片内横向滚动。
> - 「Top」按钮不再遮挡列表底部的提示文字。
> - 手机端 Focus 布局：输入条和工具栏不再被 Obsidian 导航栏遮挡，点击「保存」一定会保存。
> - 随机回顾刷新后从第一张卡片开始显示。
> - 勾选子任务后列表停留在原位置。
> - 移动端：滚动列表时底部编辑器会收回为浮动按钮。
> - Vim 模式：按 Esc 先退出插入模式，不再直接关闭全屏编辑器。
> - 日记文件夹的提示每次启动最多出现一次，与日记无关的多文件文件夹也不再触发提示。
> - `obsidian thino add` 会把 `\n`、`\t` 转成换行和制表符。

# 3.2.2

> [!note]- English
>
> ## Changes
>
> - The "Sync server" setting has been removed: Thino always syncs with Thino Web. If you had entered another server, Thino goes back to Thino Web with your existing Thino Web sign-in.

> [!tips]+ 中文
>
> ## 变更
>
> - 移除「同步服务器」设置：Thino 始终与 Thino Web 同步。如果之前填写过其他服务器，更新后会自动回到 Thino Web，并沿用原来的 Thino Web 登录。

# 3.2.1

> [!note]- English
>
> ## Fixes
>
> - Sync with Thino Web works again. 3.2.0 could mistake a server without the new sync engine for one that has it, and then stopped syncing; it now uses the new engine only when the server really supports it, and otherwise the previous sync. Changes made in the meantime were kept and are sent now.

> [!tips]+ 中文
>
> ## 修复
>
> - 修复 Thino Web 同步失效：3.2.0 可能把尚未支持新同步的服务器误判为已支持，导致同步停止；现在只有服务器确实支持时才使用新同步，否则继续使用原来的同步方式。期间的修改都已保留，会在更新后同步上去。

# 3.2.0

> [!note]- English
>
> ## New
>
> - New sync engine for Thino Web: only what changed is downloaded, uploads are sent in batches and are safe to retry, and while Obsidian is in the foreground edits made on Thino Web show up in about a second. It is used automatically once the server supports it; until then Thino keeps using the previous sync.
> - Changes made while offline are kept and sent in order when the connection is back, instead of being lost.
> - New "Sync server" setting for a self-hosted or local server (leave it empty to use Thino Web). A custom server must use `https://` (`http://` only for localhost) and needs its own sign-in.
>
> ## Fixes
>
> - A thino created and then deleted right away no longer comes back after the next sync.
>
> ## Security
>
> - Sign-in details are kept separately for each sync server and are never sent to a different server.

> [!tips]+ 中文
>
> ## 新功能
>
> - 全新的 Thino Web 同步：只下载有变化的内容，上传按批发送且重试不会重复；Obsidian 在前台时，Thino Web 上的修改约 1 秒内同步过来。服务器支持后自动启用，在此之前继续使用原来的同步方式。
> - 离线时的修改会保留下来，恢复网络后按顺序上传，不再丢失。
> - 新增「同步服务器」设置，用于自建或本地服务器（留空即使用 Thino Web）。自定义服务器必须使用 `https://`（仅本机可用 `http://`），并且需要单独登录。
>
> ## 修复
>
> - 新建后立刻删除的 Thino 不会在下次同步后重新出现。
>
> ## 安全
>
> - 登录信息按同步服务器分开保存，不会发送给其他服务器。

# 3.1.2

> [!note]- English
>
> ## Maintenance
>
> - Code cleanup for the Obsidian plugin review: fewer redundant type casts, Obsidian DOM helpers instead of raw `document.createElement`, and anchored popups (date picker, inline filter, composer suggestions) positioned through CSS instead of inline styles. No behavior changes are intended.
> - The release is now built only from committed source, so it can be verified against the tagged source.

> [!tips]+ 中文
>
> ## 维护
>
> - 按 Obsidian 插件审查要求整理代码：去掉多余的类型断言，改用 Obsidian 的 DOM 辅助方法替代 `document.createElement`，日期选择器、行内筛选、输入补全等弹出面板改为通过 CSS 定位而非内联样式。预期无行为变化。
> - 发布包现在只从已提交的源码构建，可与对应 tag 的源码逐字节核对。

# 3.1.1

> [!note]- English
>
> ## Fixes
>
> - Flow view: double-clicking a thino replaces it with the editor again, instead of showing the editor underneath the rendered text.
> - Tag list: a tag with a custom emoji shows only the emoji, no longer the `#` icon next to it.
> - Filter bar: the thino count no longer shows a stray "…" icon after the result count goes from 0 to more.

> [!tips]+ 中文
>
> ## 修复
>
> - Flow 视图：双击 thino 会重新直接用编辑器替换原文，不再在渲染内容下方多出一个编辑器。
> - 标签列表：设置了自定义 emoji 的标签只显示 emoji，不再同时显示 `#` 图标。
> - 筛选栏：结果数从 0 变为非 0 后，数量前不再多出一个"…"图标。

# 3.1.0

> [!note]- English
>
> ## Improvements
>
> - Thino is less than half its former size (`main.js` 2.2 MB → 981 KB) and loads faster. Most dialogs (thino card, image preview, saved filters, share image, bulk tag edit) are rebuilt on Obsidian's native UI.
> - Calendar rebuilt: week and day views are now per-day lists, `+N More` opens that day, and the agenda shows 30 days around the current date. Clicking the date in the toolbar now jumps to the chosen date.
> - `#tag` and `[[link]]` completion in the editor now uses Obsidian's suggestion list, shown below the input.
> - The table view was rewritten: search, three-state column sorting, type/path/status filters and CSV export (desktop).
> - The gallery lays cards out in CSS columns, filling each column top to bottom.
> - The onboarding tour is now a step-by-step dialog.
> - The legacy settings tabs are gone; Obsidian's plugin settings page shows the Thino entry page.
>
> ## Fixes
>
> - Share as image: the chosen background (color, gradient, pattern or image) now shows around the card; it used to be hidden behind opaque themes.
> - Moments view: double-clicking a thino opens the editor again.
> - The sidebar heatmap keeps its activity dots after switching months.
> - The "enlarge images when viewing" setting now takes effect.
> - The WeChat login QR code shows the image returned by the server and can be scanned again.
> - Auto-saving a shared image on mobile writes the file instead of failing.
> - The moments view switcher and the Thino Daily share button show their icons again.
> - A WeChat ACP agent whose process exits now returns an error instead of hanging.

> [!tips]+ 中文
>
> ## 改进
>
> - 插件体积减少一半以上（`main.js` 2.2 MB → 981 KB），加载更快。大部分对话框（Thino 卡片、图片预览、筛选器、分享图片、批量编辑标签）改用 Obsidian 原生界面重写。
> - 日历重写：周视图和日视图改为按天排列的列表，点 `+N More` 直接打开当天；议程视图显示当前日期前后 30 天。点工具栏上的日期现在可以跳转到所选日期。
> - 编辑器里的 `#标签` 和 `[[链接]]` 补全改用 Obsidian 的建议列表，显示在输入框下方。
> - 表格视图重写：搜索、三态列排序、类型/路径/状态筛选，以及 CSV 导出（桌面端）。
> - 画廊改用 CSS 分栏排版，卡片按列自上而下填充。
> - 新手引导改为分步对话框。
> - 移除旧版设置标签页；Obsidian 的插件设置页现在显示 Thino 入口页。
>
> ## 修复
>
> - 分享为图片：所选背景（纯色、渐变、图案或图片）现在会显示在卡片四周，不再被不透明的主题完全遮住。
> - Moments 视图：双击 thino 可以重新进入编辑。
> - 侧栏热力图翻月后，活动标记不再消失。
> - "查看时放大图片"设置现在会生效。
> - 微信登录二维码直接显示服务端返回的图片，可以正常扫码。
> - 移动端开启自动保存时，分享图片会真正写出文件，不再报错。
> - Moments 视图切换按钮和 Thino Daily 分享按钮的图标恢复显示。
> - 微信 ACP agent 进程退出后，对话会返回错误，不再一直卡住。

# 3.0.31

> [!note]- English
>
> ## Fixes
>
> - Pro users signed in through PKMer were treated as free users in some places: generating or testing an API token failed, and the local HTTP API (used by Thino Capture) rejected every request. These now work.
> - The PRO badge no longer lights up before the license check finishes.
> - Review, daily review and statistics pages now check the license consistently.

> [!tips]+ 中文
>
> ## 修复
>
> - 通过 PKMer 登录的 Pro 用户在部分功能中被判为免费用户：生成或测试 API token 失败，本地 HTTP API（Thino Capture 依赖）拒绝所有请求。现已修复。
> - 许可证校验完成前，PRO 徽章不再提前亮起。
> - 复习、每日回顾和统计页面的许可证检查保持一致。

# 3.0.30

> [!note]- English
>
> ## New
>
> - `thino` code blocks support `maxHeight` (default 480, `0` removes the limit) and `pager: more`, which appends the next batch instead of paging.
>
> ## Fixes
>
> - Devices running different Thino versions no longer make each other reload in a loop and keep reopening the changelog (#938).
> - Free users no longer lose the Journal save type after restarting Obsidian (#932).
> - The editor wraps long lines on mobile (#925), and the heatmap color scheme applies to every panel.
> - Plugins such as QuickAdd get the real Markdown view again; Thino only takes over while its own editor is active.
> - Editing a thino that has nested child content no longer appends duplicated text.

> [!tips]+ 中文
>
> ## 新增
>
> - `thino` 代码块支持 `maxHeight`（默认 480，设为 `0` 取消高度限制）和 `pager: more`（点击加载下一批，替代翻页）。
>
> ## 修复
>
> - 不同版本的设备之间不再互相触发插件反复重载、循环弹出更新日志（#938）。
> - 免费用户重启 Obsidian 后不再丢失 Journal 保存类型（#932）。
> - 移动端编辑器长行正常换行（#925），热力图配色在所有面板中生效。
> - QuickAdd 等插件重新能拿到真正的 Markdown 视图；只有 Thino 自己的编辑器激活时才会接管。
> - 编辑带有嵌套子内容的 thino 时，不再重复追加内容。

# 3.0.29

> [!note]- English
>
> ## Change
>
> Thino Web sync now uses the `thino.pkmer.cn` endpoint.

> [!tips]+ 中文
>
> ## 变更
>
> Thino Web 同步改用 `thino.pkmer.cn` 接口地址。

# 3.0.28

> [!note]- English
>
> ## Fixes
>
> - On Obsidian 1.13, Thino's plugin settings page shows the entry page again instead of inactive setting rows.
> - Clicking a Thino result in Obsidian's settings search opens Thino settings at the right tab and highlights the setting.

> [!tips]+ 中文
>
> ## 修复
>
> - 在 Obsidian 1.13 中，Thino 的插件设置页重新显示入口页，不再是一排无法操作的设置行。
> - 在 Obsidian 设置搜索中点击 Thino 的结果，会打开 Thino 设置的对应标签页并高亮该设置。

# 3.0.27

> [!note]- English
>
> ## Change
>
> Super AI replies now arrive in one piece, with a "Working…" indicator while the request runs, instead of streaming token by token.

> [!tips]+ 中文
>
> ## 变更
>
> Super AI 的回复改为一次性返回，请求期间显示"Working…"提示，不再逐字流式输出。

# 3.0.26

> [!note]- English
>
> ## Change
>
> Fixed the workflow that attests the build provenance of the release files. No functional changes for users.

> [!tips]+ 中文
>
> ## 变更
>
> 修复为发布文件生成构建来源证明（attestation）的工作流。对用户没有功能性变更。

# 3.0.25

> [!note]- English
>
> ## Change
>
> The standalone WeChat sidecar moved out of the plugin source. No functional changes for users.

> [!tips]+ 中文
>
> ## 变更
>
> 独立运行的微信 sidecar 从插件源码中移出。对用户没有功能性变更。

# 3.0.24

> [!note]- English
>
> ## Change
>
> Code-quality fixes from the Obsidian plugin review. No functional changes for users.

> [!tips]+ 中文
>
> ## 变更
>
> 根据 Obsidian 插件审核意见修复代码质量问题。对用户没有功能性变更。

# 3.0.23

> [!note]- English
>
> ## New
>
> Thino settings can be found through Obsidian's built-in settings search (Obsidian 1.13 and later).

> [!tips]+ 中文
>
> ## 新增
>
> 可以通过 Obsidian 自带的设置搜索找到 Thino 的设置项（需要 Obsidian 1.13 及以上）。

# 3.0.22

> [!note]- English
>
> ## Change
>
> Thino now requires Obsidian 1.12.2 or later. Further fixes from the Obsidian plugin review.

> [!tips]+ 中文
>
> ## 变更
>
> Thino 现在需要 Obsidian 1.12.2 及以上版本。另外继续修复了 Obsidian 插件审核提出的问题。

# 3.0.21

> [!note]- English
>
> ## Changes
>
> - Thino commands no longer ship with default hotkeys; assign your own under Settings → Hotkeys.
> - Locally stored UI state is now kept per vault. Existing values are migrated automatically.
> - Debug logging is off unless explicitly enabled.

> [!tips]+ 中文
>
> ## 变更
>
> - Thino 命令不再自带默认快捷键，可在"设置 → 快捷键"中自行设置。
> - 本地保存的界面状态改为按仓库区分，已有数据会自动迁移。
> - 调试日志默认关闭，需要手动开启。

# 3.0.20

> [!note]- English
>
> ## Change
>
> Build output now lands in `dist/` at the repository root so Obsidian's automated build verification can locate the built `main.js`. No functional changes for users.

> [!tips]+ 中文
>
> ## 变更
>
> 生产构建产物改为输出到仓库根目录的 `dist/`，使 Obsidian 自动构建验证能够找到构建出的 `main.js`。对用户没有功能性变更。

# 3.0.19

> [!note]- English
>
> ## Change
>
> Reproducible release builds for Obsidian plugin review: the source repository now pins the exact toolchain (Node 22 + pnpm 10 with a frozen lockfile), documents the full build-verification steps, and every release is mirrored as an identically-named tag in the source repository so the published `main.js` / `styles.css` can be reproduced byte-for-byte.
> No functional changes for users.

> [!tips]+ 中文
>
> ## 变更
>
> 为 Obsidian 插件审核提供可复现的发布构建：源码仓库现在固定了完整工具链（Node 22 + pnpm 10 + 冻结 lockfile），提供了完整的构建验证文档，且每次发布都会在源码仓库打上同名 tag，发布的 `main.js` / `styles.css` 可逐字节复现。
> 对用户没有功能性变更。

# 3.0.18

> [!note]- English
>
> ## Fix
>
> Resolved all errors flagged by the Obsidian plugin review scan: removed dynamic `<style>` element injection (share-image export now inlines CSS during serialization, and Shadow DOM styles use constructable stylesheets), removed the `document.write` sandbox technique, and cleaned up every unscoped `eslint-disable` directive.
> Fixed hundreds of review warnings: timers now use `window.setTimeout`/`window.setInterval` for popout-window compatibility, unhandled promises are explicitly voided, deleting files respects your "Deleted files" preference (`FileManager.trashFile`), and command names no longer repeat the plugin name.
>
> ## Change
>
> Temporarily removed the local (Transformers.js) embedding engine — it relied on downloading and executing a runtime script, which the plugin review does not allow. Semantic search now works through API embedding providers (e.g. OpenAI-compatible); if you previously used the local engine, the setting is migrated automatically. The feature may return in a future release in a compliant form.

> [!tips]+ 中文
>
> ## 修复
>
> 解决了 Obsidian 插件审核扫描标记的全部错误：移除动态创建 `<style>` 元素的行为（分享图片导出改为在序列化阶段内联 CSS，Shadow DOM 样式改用 constructable stylesheet）、移除 `document.write` 沙箱写入、清理所有未限定规则的 `eslint-disable` 注释。
> 修复数百条审核警告：计时器统一使用 `window.setTimeout`/`window.setInterval` 以兼容弹出窗口、未处理的 Promise 显式标记、删除文件遵循用户的"已删除文件"偏好设置（`FileManager.trashFile`）、命令名不再重复插件名。
>
> ## 变更
>
> 暂时移除本地（Transformers.js）向量嵌入引擎——该功能依赖运行时下载并执行脚本，不符合插件审核要求。语义检索现在仅通过 API 嵌入服务商（如 OpenAI 兼容接口）提供；此前使用本地引擎的用户设置会自动迁移。该功能未来可能以合规形式回归。

# 3.0.16

> [!note]- English
>
> ## Fix
>
> Added compatibility with the new PKMer OAuth Thino device registration flow.
> After OAuth login, Thino now reports the current device to PKMer and verifies that the device is active before enabling Pro features.
> Improved OAuth failure handling for device-limit, missing-product and missing-scope responses.

> [!tips]+ 中文
>
> ## 修复
>
> 兼容新版 PKMer OAuth 的 Thino 设备注册流程。
> OAuth 登录后会向 PKMer 上报当前设备，并在启用 Pro 功能前确认当前设备处于可用状态。
> 优化设备数量超限、未购买产品、scope 不足等 OAuth 错误提示。

# 3.0.15

> [!note]- English
>
> ## Feat
>
> Exposed the current thinos on the global app object. You can now read them anywhere (console / other plugins) via `window.app.getThinos()`.
> Supported options:
>   * `window.app.getThinos()` — all normal thinos in the store
>   * `window.app.getThinos({ filtered: true })` — thinos currently shown in the active view (respects the active query, filter and sort)
>   * `window.app.getThinos({ status: 'ARCHIVED' })` — archived thinos
>   * `window.app.getThinos({ status: 'ALL' })` — every thino regardless of status
>   * `window.app.getThinos({ comments: true })` — comment thinos
> Returns a shallow copy, so the store is never mutated. The accessor is registered on plugin load and removed on unload.

> [!tips]+ 中文
>
> ## 功能
>
> 将当前 thinos 暴露到全局 app 对象上。现在可以在任意位置（控制台 / 其他插件）通过 `window.app.getThinos()` 读取当前的 thinos。
> 支持的选项：
>   * `window.app.getThinos()` —— store 中所有正常状态的 thinos
>   * `window.app.getThinos({ filtered: true })` —— 当前视图中显示的 thinos（遵循当前查询、筛选与排序）
>   * `window.app.getThinos({ status: 'ARCHIVED' })` —— 已归档的 thinos
>   * `window.app.getThinos({ status: 'ALL' })` —— 不限状态的全部 thinos
>   * `window.app.getThinos({ comments: true })` —— 评论类 thinos
> 返回的是浅拷贝，不会影响 store。该接口在插件加载时注册，卸载时移除。

# 3.0.14

> [!note]- English
>
> ## Feat
>
> Added query mode for `thino` code blocks. You can now write YAML query fields inside a `thino` code block to render memo results directly in notes.
> Query mode is enabled automatically when any of the following fields appears: `view`, `keyword`, `query`, `search`, `table`, `cloud`, or `chart`.
> Added support for list, table, word cloud, and chart views.
> Supported query fields include:
>   * `view`: `list`, `table`, `cloud`, `chart`
>   * `keyword` / `query` / `search`: keyword search
>   * `tag`: tag filter with nested tag matching
>   * `source`: `DAILY`, `FILE`, `CANVAS`, `MULTI`, `JOURNAL`
>   * `path`: path substring matching
>   * `range`: `7d`, `30d`, `90d`, `thisWeek`, `thisMonth`, `thisYear`, `lastWeek`, `lastMonth`, `lastYear`
>   * `limit`: result limit
>   * `sort`: `desc` / `asc`
>   * `groupBy`: chart grouping by `day`, `week`, `month`, `tag`, or `source`
>   * `top`: word count or chart bar count for cloud/chart views
>   * `includeArchived` / `includeDeleted`: include archived or deleted memos
>   * `title`: custom block title
> Multiple query conditions are combined with AND logic.
> Word cloud items and `groupBy: tag` chart bars can be clicked to update the main view search.
>
> Example:
>
> ```thino
> query: project review
> ```
>
> ```thino
> view: table
> tag: reading
> range: 90d
> limit: 100
> ```
>
> ```thino
> view: chart
> groupBy: tag
> top: 15
> ```

> [!tips]+ 中文
>
> ## 功能
>
> 新增 `thino` 代码块查询模式。现在可以在笔记中通过 `thino` 代码块编写 YAML 查询字段，直接渲染对应的 Thino 结果。
> 当代码块中出现 `view`、`keyword`、`query`、`search`、`table`、`cloud` 或 `chart` 任一字段时，会自动进入查询模式。
> 新增列表、表格、词云和图表视图支持。
> 支持的查询字段包括：
>   * `view`：`list`、`table`、`cloud`、`chart`
>   * `keyword` / `query` / `search`：关键词检索
>   * `tag`：标签过滤，支持层级标签匹配
>   * `source`：`DAILY`、`FILE`、`CANVAS`、`MULTI`、`JOURNAL`
>   * `path`：路径包含匹配
>   * `range`：`7d`、`30d`、`90d`、`thisWeek`、`thisMonth`、`thisYear`、`lastWeek`、`lastMonth`、`lastYear`
>   * `limit`：结果数量上限
>   * `sort`：`desc` / `asc`
>   * `groupBy`：图表按 `day`、`week`、`month`、`tag` 或 `source` 分组
>   * `top`：词云词数或图表柱状数量
>   * `includeArchived` / `includeDeleted`：是否包含归档或回收站内容
>   * `title`：自定义代码块标题
> 多个查询条件会按 AND 逻辑叠加生效。
> 词云中的词，以及 `groupBy: tag` 图表中的标签柱，支持点击后联动主视图检索。
>
> 示例：
>
> ```thino
> query: 项目 复盘
> ```
>
> ```thino
> view: table
> tag: reading
> range: 90d
> limit: 100
> ```
>
> ```thino
> view: chart
> groupBy: tag
> top: 15
> ```

# 3.0.13

> [!note]- English
>
> ## Fix
> 
> - #916 Persistence for save type switching / JOURNAL-only writes
> - #874 / #786 frontmatter/properties tags participating in tag filtering and matched display
> - #917 More robust localized date parsing for Used days / date statistics
> - #896 Hierarchical list block links landing on the parent item
> - #927 Focus heatmap colors following the settings
> - #919 Long block-level math formulas scroll horizontally on narrow screens
> - #923 / #833 Mitigation for bottom obstruction of the Focus sidebar/editor on mobile
> - #893 Initialization wizard can scroll in small windows
> - #926 Mitigation for Focus filter overflow

> [!tips]+ 中文
>
> ## 修复
> 
> - #916 保存类型切换持久化 / JOURNAL-only 写入
> - #874 / #786 frontmatter/properties tags 参与标签筛选与匹配显示
> - #917 Used days / 日期统计对本地化日期解析更稳
> - #896 层级列表块链接落到父项
> - #927 Focus 热力图颜色跟随设置
> - #919 长块级数学公式窄屏可横向滚动
> - #923 / #833 移动端 Focus 侧栏/编辑器底部遮挡缓解
> - #893 初始化向导小窗口可滚动
> - #926 Focus 筛选器溢出缓解

# 3.0.7~3.0.12

> [!note]- English
>
> ## Fix
> 
> - fix: ios clipboard issue
> - fix: some css issues in focus interface 

> [!tips]+ 中文
>
> ## 修复
>
> - 修复：ios 剪贴板复制的问题
> - 修复：Focus 主题下的样式问题

# 3.0.6

> [!note]- English
>
> ## 功能
> 
> - Feat: support focus interface

> [!tips]+ 中文
>
> ## 功能
>
> - 功能：支持专注外观


# 3.0.2~3.0.5

> [!note]- English
>
> ## Fix
>
> - fix: fix issues related to mobile

> [!tips]+ 中文
>
> ## 修复
>
> - 修复：修复移动端上的阻塞问题

# 3.0.1

> [!note]- English
>
> ## Feat
>
> - feat(journal): add JOURNAL save mode — a new periodic notes storage format supporting daily/weekly/monthly/yearly granularity with independent folder, date format, and template settings; replaces external `obsidian-daily-notes-interface` with built-in implementation; JOURNAL mode is free (no Pro required); DAILY mode marked as Deprecated
> - feat(super): add AI-powered semantic search and Super sidebar with local embedding (ONNX/MiniLM), vector store, and optional OpenAI/Anthropic provider support
> - feat(super): PKMer AI Agent can now automatically delegate tasks to specialized models — image generation, text summarization, web page summarization, and quick classification — without manual model switching
> - feat(super): enhance AI chat with structured tool call rendering, reasoning/thinking blocks, and conversation history management
> - feat(super): add inline Super AI chat in ChatView and ThinoEditor with @mention suggestions
> - feat(super): support importing embedding model and WASM runtime files from a local folder (for offline or air-gapped setups)
> - feat(review): upgrade FSRS algorithm with full daily review system rebuild, IndexedDB → app.saveLocalStorage migration, configurable retention/interval/weights, auto-skip deleted thinos
> - feat(review): apply current query filter to Daily Review and Random Review Thino pools
> - feat(canvas): add Thino Canvas Organizer (Pro) — spatial canvas view for organizing thinos via drag-and-drop with bidirectional sync
> - feat(tag): add tag pinning, bulk rename, custom emoji/color icons, and right-click context menu
> - feat(sidebar): allow hiding/showing sidebar navigation entries with persistent preferences and overflow menu
> - feat(Thino): add "Send to file" action to organize selected Thinos into a vault file with list, callout, or plain format
> - feat(Thino): add secret content masking with password protection (Pro) — regex-based masking with blur or block styles
> - feat(query): add live preview panel to query create dialog
> - feat(editor): auto-detect clipboard content on editor focus and show "Paste" button for quick capture
> - feat(gallery): improve local image resolution and support displaying external HTTP images
> - feat(cli): add Obsidian CLI support with `thino:add`, `thinos`, and `thinos:search` commands
> - feat(search): rewrite SearchBar with time-range presets and Super semantic search integration
> - feat(Thino): add enhanced link card rendering for link-only Thinos
> - feat(group): persist day-mark group collapse/expand state across sessions
> - feat: introduce virtual list rendering for smoother scrolling on large lists
> - feat: add in-app Changelog view for quick release notes lookup
> - feat(list): add Thino selection feature for batch operations
>
> ## Performance
>
> - perf(render): reduce UI freezes during startup by marking store updates as non-urgent; fix state cascade causing double re-renders
> - perf(css): skip layout and paint for offscreen Thino items (~200ms reduction)
> - perf(taglist): fix tag list re-rendering on every Thino change
> - perf(list): optimize Thino list rendering and filtering; add quick-update methods for real-time operations
> - perf(filter): improve chart rendering and filter recomputation efficiency
>
> ## Fix
>
> - fix(sync): external file changes (e.g. Obsidian Sync) now correctly trigger thino list updates
> - fix(super): fix content duplication after tool calls; fix duplicate streaming from API proxies
> - fix(review): reset review state when filter changes; clear query on unmount
> - fix(daily): fix date card vertical centering when daily thinos list is empty
> - fix(settings): fix Capacitor Device access crash on desktop; fix device ID retrieval pattern
> - fix(tag,editor): color-btn style and cursor auto-scroll
> - fix(core): improve image regex and tag filtering logic
> - fix(filter): fix type filter matching for NOT_TAGGED, LINKED, IMAGED, CONNECTED; correct duration-range validity
> - fix(worker): fix outstanding key tracking in worker pool
> - fix(persist): return object directly for zustand v5 persist compatibility
> - fix(Thino): add per-file optimistic lock to prevent flicker on creation
> - fix(calendar): remove mobile platform restriction for calendar suggest
> - fix(chat): preserve scroll position when loading history
> - fix(scroll): restore scroll functionality in Thino list
> - fix(journal): fix "Custom" heading date format dropdown reverting immediately; use configured headingDateFormat for H2 parsing with regex fallback for format changes
> - fix(journal): fix time-only list items (e.g. `- 17:54` with content on next line) not extracting timestamp correctly
> - fix(journal): fix nested multi-line content losing blank lines; normalize line endings for cross-platform compatibility
> - fix(mobile): guard all top-level Node.js requires (`http`, `url`, `crypto`, `fs`, `path`, `child_process`, `readline`, `stream`, `electron`) with `Platform.isDesktop` to prevent startup crash on mobile; lazy-load WeChat module via dynamic `import()` since it depends entirely on Node.js runtime
>
> ## Refactor
>
> - refactor(settings): migrate settings page to sidebar-layout modal; extract Review and Super settings into modular tab components
> - refactor(settings): integrate PKMer OAuth verification flow into settings UI
> 
> ## Style
>
> - style(review): redesign daily review page with progress bar, card swipe animations, stacked card depth effect
> - style(super): simplify PKMer AI model selector; truncate long tool call previews with ellipsis
> - style(chat): add chat view styles for inline Super conversations
> - style(search): redesign search bar with filter chips and dropdown panels
> - style(tag): add pinned tag indicator, emoji badge, and color dot styles
> - style(sidebar): add hidden-entry overflow toggle and "more" icon styles
> - style(editor): simplify clipboard paste button label
> - style(global): add button-group layout and count-text faint color styles
>

> [!tips]+ 中文
>
> ## 新增
>
> - 新增（Journal）：新增 JOURNAL 保存模式 — 全新的周期笔记存储格式，支持日/周/月/年粒度，可独立配置文件夹、日期格式和模板；内置 periodic notes 接口实现，替代外部依赖；JOURNAL 模式免费使用（无需 Pro）；DAILY 模式标记为已弃用
> - 新增（Super）：AI 语义搜索与 Super 侧边栏，支持本地嵌入（ONNX/MiniLM）、向量存储，以及可选的 OpenAI/Anthropic 提供商
> - 新增（Super）：PKMer AI Agent 现在可以自动调用专用模型完成子任务 —— 生成图片、摘要文本、总结网页、快速分类
> - 新增（Super）：AI 对话增强，支持结构化工具调用渲染、推理/思考块和对话历史管理
> - 新增（Super）：在 ChatView 和 ThinoEditor 中新增内联 Super AI 对话，支持 @提及建议
> - 新增（Super）：为中文用户新增 PKMer AI 提供商
> - 新增（Super）：支持从本地文件夹导入嵌入模型和 WASM 运行时文件（适用于离线或内网环境）
> - 新增（复习）：升级 FSRS 算法，全面重构每日复习系统，IndexedDB → app.saveLocalStorage 迁移，可配置保留率/间隔/权重，自动跳过已删除 thino
> - 新增（复习）：每日复习和随机复习现在会应用当前查询筛选条件
> - 新增（画布）：Thino 画布整理器（Pro）— 支持将 Thino 拖放到画布上进行空间整理，双向同步
> - 新增（标签）：支持标签置顶、批量重命名、自定义 Emoji/颜色图标，右键菜单管理标签
> - 新增（侧边栏）：支持隐藏/显示侧边栏导航项，偏好持久化，新增溢出菜单
> - 新增（Thino）：新增「发送到文件」操作，可将选中 Thino 整理到库中文件，支持列表、Callout 或纯文本格式
> - 新增（Thino）：新增加密内容遮蔽与密码保护（Pro）— 支持基于正则的内容遮蔽，可选模糊或替换字符样式
> - 新增（查询）：查询创建对话框新增实时预览面板
> - 新增（编辑器）：聚焦编辑器时自动检测剪贴板内容，显示「粘贴」按钮，支持一键创建
> - 新增（图库）：改进本地图片解析，支持展示外部 HTTP 图片
> - 新增（CLI）：支持 Obsidian CLI，提供 `thino:add`、`thinos` 和 `thinos:search` 命令
> - 新增（搜索）：重构搜索栏，支持时间范围预设与 Super 语义搜索集成
> - 新增（Thino）：为纯链接 Thino 添加增强型链接卡片渲染
> - 新增（分组）：日期分组的折叠/展开状态现在会跨会话持久化
> - 新增：引入虚拟列表渲染与优化组件，在长列表下滚动更顺滑
> - 新增：内置「更新日志」页面，便于快速查看版本说明
> - 新增（列表）：添加 Thino 选择功能，支持批量操作
>
> ## 性能
>
> - 性能（渲染）：将大批量 Thino 加载标记为低优先级更新，减少启动时的界面卡顿；修复状态级联导致的重复渲染
> - 性能（CSS）：屏幕外的 Thino 元素自动跳过布局和绘制（减少约 200ms）
> - 性能（标签列表）：修复标签列表在每次 Thino 变化时都重渲染的问题
> - 性能（列表）：优化 Thino 列表渲染与筛选，添加实时操作快速更新方法
> - 性能：优化图表渲染与筛选重算效率
>
> ## 修复
>
> - 修复（同步）：外部文件变更（如 Obsidian 同步）现在能正确触发 Thino 列表更新
> - 修复（Super）：修复工具调用后模型重复输出内容；修复 API 代理重发导致的重复显示
> - 修复（复习）：切换筛选条件时重置复习状态；卸载时清除查询
> - 修复（每日）：修复每日 Thino 列表为空时日期卡片垂直居中的问题
> - 修复（设置）：修复桌面端 Capacitor Device 访问崩溃；修复设备 ID 获取模式
> - 修复（标签/编辑器）：标签颜色选择器按钮样式和光标自动滚动
> - 修复（核心）：改进图片正则与标签过滤逻辑
> - 修复（筛选）：修复 NOT_TAGGED、LINKED、IMAGED、CONNECTED 类型过滤；校正时长区间校验
> - 修复（Worker）：修复 Worker 池中 outstanding key 追踪问题
> - 修复（持久化）：直接返回对象以兼容 zustand v5 persist
> - 修复（Thino）：添加文件级乐观锁，防止创建时闪烁
> - 修复（日历）：移除日历建议的移动端平台限制
> - 修复（聊天）：加载历史记录时保持滚动位置
> - 修复（滚动）：恢复 Thino 列表的滚动功能
> - 修复（Journal）：修复标题日期格式下拉框选择「自定义」后立即回退的问题；H2 标题解析使用配置的 headingDateFormat，并支持正则回退以兼容格式变更
> - 修复（Journal）：修复时间独占一行（如 `- 17:54`，内容在下一行缩进）时时间戳未被正确提取的问题
> - 修复（Journal）：修复多行嵌套内容丢失空行的问题；规范化换行符以兼容跨平台
> - 修复（移动端）：为所有顶层 Node.js 模块引用（`http`、`url`、`crypto`、`fs`、`path`、`child_process`、`readline`、`stream`、`electron`）添加 `Platform.isDesktop` 守卫，防止移动端启动崩溃；WeChat 模块改为动态 `import()` 延迟加载
>
> ## 重构
>
> - 重构（设置）：设置页迁移为侧边栏布局弹窗；将复习和 Super 设置提取为模块化标签组件
> - 重构（设置）：将 PKMer OAuth 验证流程集成到设置界面
>
> ## 样式
>
> - 样式（复习）：重新设计每日复习页面，新增进度条、卡片滑动动画、堆叠卡片纵深效果
> - 样式（Super）：简化 PKMer AI 模型选择器；工具调用预览文本过长时用省略号截断
> - 样式（聊天）：新增内联 Super 对话的聊天视图样式
> - 样式（搜索）：重新设计搜索栏，支持筛选标签与下拉面板
> - 样式（标签）：新增置顶标签指示器、Emoji 徽章和颜色圆点样式
> - 样式（侧边栏）：新增隐藏项溢出切换和「更多」图标样式
> - 样式（编辑器）：剪贴板粘贴按钮文案简化
> - 样式（全局）：新增按钮组布局和淡色计数文字样式
>

---

> [!warning]+ English
> Other releases info are not listed here, you can view them on the [release page](https://github.com/Quorafind/Obsidian-Thino/blob/main/CHANGELOG_ARCHIVE.md).

> [!note]- 中文
> 其他版本信息未在此列出，您可以在[发布页面](https://github.com/Quorafind/Obsidian-Thino/blob/main/CHANGELOG_ARCHIVE.md)查看。
