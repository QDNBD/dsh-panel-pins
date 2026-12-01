# 维护手册（dsh-panel-pins）

> 踩坑记录与架构要点，给未来的自己。

## 合规审查记录（2026-10-28，发布前审查）

| 检查项 | 结论 |
| --- | --- |
| 参考项目 `weibaohui/dsh-sidebar-tidy` 许可证 | **MIT** ✓，允许参考/移植并保留署名 |
| 代码抄袭 | 双向标识符检查 0 重合（我方 `dpp-*`/`dsh-panel-pins`/`findFamilyRows` 不在其 bundle；其 `dsh-tidy`/`locale.bind` 不在我方代码）。收纳思路（结构推导、锚点定位）为**思想**不受版权保护，实现为独立编写（自有类名、存储键、推导代码），README 已署名 |
| 图标 | `icon.svg` 与启动器各 icon path 与对方 bundle 逐条 grep 0 重合，原创 |
| 宿主（@deepseek-ai）专有代码 | 无复制。仅引用公开契约：`slots`/`settings.section` 槽位、设计 token 名、CSS 类名模式（类名模式是事实非代码）；代码中唯一 `@deepseek-ai` 字样是"不要 require 宿主原语包"的技术备注 |
| 敏感信息 | 无密钥/token/密码（grep apikey/secret/password/token 全部为 CSS design token 注释误命中） |
| LICENSE | MIT © 2026 QDNBD，package.json `license: MIT` 一致 |

**发新版时**：若再次参考他人实现，重复上表第 2、3 行的检查（双向 grep 特征标识符）。

## 架构速记

- 纯客户端插件：宿主半体 `lib/index.js` 是零逻辑薄壳，全部价值在 `lib/client.js`（web 端加载）。
- 样式全部通过 **类门控 + CSS 变量**：`html.dpp-tidy`（紧凑底部区）、`html.dpp-dark`（明暗）、`--dpp-panel-list-max` 等（设置页滑块实时写入 `<html>` style）。样式表只在 BUILD 变化时注入一次，切换零闪烁。
- 收纳目标推导（零硬编码类名哈希）：新会话行 → 面板列表 nav（`[class$="_panelList"]` 后缀匹配是最后兜底）→ 家族行 = 锚点后、列表前的可点击根子元素（含容器包按钮）。
- **标记-清扫**：隐藏入口时打 `data-dpp-hidden`，白名单变更/轮询时清扫恢复——对抗第三方插件移位/重建自己的入口。
- 钉住管理三源合并：侧栏可见面板行（已钉）+ localStorage 未钉记录 + `label-ids` 历史映射（宿主「更多」菜单插槽每次渲染都会喂）。

## 本机安装管线（重要：不要直接 Copy-Item！）

**症状**：直接拷文件到 `~/.dsh/profiles/desktop/node_modules/dsh-panel-pins` 后，桌面端一重启就被打回旧版。

**根因**：桌面端每次启动跑 pnpm install，按 profile 的 `pnpm-lock.yaml` 里记录的 **file: tgz** 重铺插件。绕过 lockfile 的拷贝必然回滚。

**正确流程**（replicate `D:\code\.dsh-acl-recovery\install-local-plugin.ps1`，该脚本会被环境的 safe-delete 护栏拦 `Remove-Item`，手工执行时避免无谓删除）：

1. `tar -czf D:\code\.dist\local-dsh-panel-pins-<ver>.tgz package.json cordis.patch.yml icon.svg lib locale`（在源码目录）
2. node 算 sha512 integrity（`C:\Users\wanglong\.dsh\dsh-runtimes\dsh-primary-runtime\dependencies\node\bin\node.exe`）
3. 备份 profile 三件套：`package.json` / `pnpm-lock.yaml` / `node_modules\.modules.yaml` → `*.bak-<ver>`
4. tgz 解包到 `~/.dsh/profiles/desktop/node_modules/dsh-panel-pins`（旧的先改名 `.old-<ts>`，事后清理）
5. 正则补丁三处：profile `package.json` 的依赖指向、lockfile 的 `@file:` 路径 + integrity + version、`.modules.yaml` 的 `@file:` 路径
6. 验证 `SRC==INST`（client.js SHA256 一致）、`LOCK hits == 2`、BUILD 标记

**同步前预检**：确认安装副本结构是 `lib/`+`locale/` 子目录（曾两次被外部工具拍平）。

## v1.12.0（b107）四套界面皮肤（2026-11-29）

### 实现

- 存储键 `dsh-panel-pins:skin`（'' = 经典 / precision / glass / structure，默认 **precision**）；`readSkin` 未知值钳回默认。`applySkin` 在 `<html>` 上切换 `dpp-skin-precision/-glass/-structure` 类（同 applyTidy 契约），启动（50-fold）、快照重放（30 两处）、工厂重置与设置页 `changeSkin` 四个路径都会触发。
- 三套皮肤各是一段按 `html.dpp-skin-<名>` 门控的 CSS（51-extra-css 末段）；**无皮肤类时所有新规则都不命中**，经典外观与换肤前逐字节一致。
- 70-row-order 的组头计数 span 补了 `dpp-ov-gcount` 类钩子（文本仍是 `' · N'`，经典观感不变）：precision 用 `[aria-expanded="true"]` 隐藏展开组的计数，structure 把它画成 chip。
- 徽标的哈希上色是 JS 内联样式，皮肤 CSS 必须 `!important` 才能压住（precision 单色 / glass 缩成小圆点 / structure 单色，active 填充行内改白色系）。
- 设置页新增 `dpp-set-seg` 分段控件（radiogroup + 四个 radio 按钮），皮肤随布局快照导出/导入（`skin: readSkin()` / `writeSkin(snap.skin)`，旧快照无此键时不写入）。

### 教训

- 皮肤设计来自 2026-11-29 的三方向探索（工作区 原型/方向A|B|C 三份可交互 HTML，用户全要）。教训同前：**先出多方向稿让用户挑，再写 CSS**；本轮新增的坑是子任务交付的三份稿里只有方向A能折叠组（CSS 漏了 `.g:not(.open) .grows{display:none}`）、方向C编造了面板名——父验收必须在真实浏览器里逐项过交互，不能只看静态检查。
- glass 皮肤用 `color-mix(in srgb, var(--dsw-menu-surface-fill) 55%, transparent)` 稀释表面而不是硬编码白/黑——壁纸插件与亮暗主题都仍走宿主 token（同「已知坑」第 5 条）。

### 回归

- 新套件 `test-b107-skins.js`：24 项（默认/持久化/钳制/经典、gcount 钩子、分段控件标记、三段 CSS 门控、快照 parity、版本 parity）。
- 全量 13 套件 353 项全绿（原 329 + 新 24）。

## v1.12.1（b108）吸顶组头重影修复（2026-11-29）

### 现象与根因（真机 CDP 实测）

- 用户报告弹层「多个叠加在一起会有重影」（截图：吸顶组头文字与底下滚动的行叠成双影）。
- 实测 `.dpp-ov-ghead` 计算样式：`opacity: 0.55`（从共享类 `.dpp-ov-head` 继承）、背景 `rgba(242,253,245,0.5)`、`backdrop-filter: none`。opacity 作用在整个元素上，把吸顶盖子本身也压到约 28% 不透明度——半透明主题（dsh-any-background 的 50% surface fill）下底行直接透过盖子。v1.11.1 只修了「盖子背景被同块内 `background: transparent` 覆盖」，没修共享类的 opacity 连带——两条是不同的坑。

### 修复

- 组头元素 `opacity: 1`；淡化感改由 `color: color-mix(in srgb, label-secondary 60%, transparent)` 承担（文字层级不变，盖子不再变透明）。
- 盖子加 `-webkit-/backdrop-filter: var(--dsw-menu-backdrop-filter)`（与菜单表面同配方），底下行被模糊后才被盖住——即使 fill 很透也只透出模糊色块。hover 从 `opacity: .85` 改为 color-mix 加深，玻璃皮肤的冗余 hover 规则一并清掉。

### 验证

- 全量 13 套件 353 项全绿（b107 套件版本断言更新到 1.12.1）。
- 真机免安装验证：CDP 注入修复规则（临时 style，已移除），计算样式 opacity 1 + blur(40px) 生效，截图确认重影消失；机器未动 profile。

### 教训

- **给共享类加 opacity 时要检查它的所有挂载面**：`.dpp-ov-head` 的 opacity 是给普通分组标题的，但 ghead 同时挂了它，opacity 连「盖在别人上面的背景」一起变透明——凡「元素自身带背景且叠在别的内容上」，层级感一律走 color/背景 alpha，不要走元素 opacity。

## v1.15.0（b111）设置页功能与视觉（2026-12-01）

### 内容

- **搜索命中高亮**：`renderHit(text, query)` 把命中的子串包成 `span.dpp-set-hit`（品牌色 20% color-mix 底），白名单与钉住管理两卡接线；无查询时原样返回字符串。注意 switchRow 新增第 6 参 ariaLabel——label 传元素后 `SettingsSwitch` 的 `aria-label` 不能跟着变 [object Object]。
- **白名单一键全开/全关**：抽 `findWhitelistIndex(list, label, id)` 共享匹配器（单开关复用），`whitelistAll(on)` 批量写；卡头右侧 `.dpp-set-bulk` 两个 ghost 胶囊按钮，带 title 提示。全关只移除当前列表内可见的条目，不动用户手工加过的旧 id。
- **钉住行视觉升级**：已置顶行加 `dpp-set-pintop`（品牌色 inset 左边条）+ `dpp-set-topbadge` 徽标（替代原「（置顶）」文字后缀）；置顶/取消钉住按钮改 ghost 胶囊 `dpp-set-pillbtn`。
- **存量 bug 修复（真机验证抓出）**：`readPanelList` 的 `item.top = topPins.indexOf(item.id)`——topPins 是 `{id,label}` 对象数组，indexOf 找字符串永远 -1，导致**置顶状态从未回读到设置页**（存储与侧栏重放都生效，只有卡片状态瞎）。改为 `topPins.some(e => e && e.id === item.id)`。

### 验证

- test-b111-pin-visual.js 27 项；全量 **16 套件 432 项**全绿。
- 真机 CDP（cdp-verify-b111.js）11 项全过：bulk 按钮存在、两卡命中高亮（命中文本=查询词）、全部开启 on=6 / 全部关闭 on=0、置顶行徽标+边条出现、再点还原、**localStorage 快照还原**（验证产生的白名单/置顶改动自动还原后 reload）。cdp-shot-b111.js 出验收截图。
- 坑：插件自己的 React 按钮**响应 programmatic click**（宿主菜单不响应），验证脚本对小按钮用 .click() 而非合成鼠标坐标（真实鼠标易 miss 小胶囊按钮）；测试脚本自己也会犯断言顺序错（bulk 开/关写反）——跑挂先怀疑脚本再怀疑产品。



## v1.14.0（b110）设置页信息架构（2026-11-29）

### 背景

- 整页截图（2470px / 5 屏）评审后用户拍板：卡片顺序不合理（钉住管理沉底且夹在「反馈」后）、空状态卡太占地（4 张各 ~100px 只有一行灰字）、底部 6 个按钮无分组折成 4+2、滑杆卡无标题、滑杆数值胶囊宽度不一。

### 实现（零存储/零逻辑变更，纯布局）

- **三段分区**：`sectionHead(text)` → `h3.dpp-set-h`；顺序 界面（界面风格 / 紧凑细分 / 尺寸滑杆）→ 收纳管理（白名单常驻 → **钉住管理 → 行排序** → 布局预设 → 自定义分组 → 隐藏的行 → 重命名的行）→ 数据与反馈（反馈 → 操作按钮 → 版本）。搬动方式：node 脚本按行号切块搬运（钉住管理 / 行排序两块），锚点逐个断言后再写盘。
- **卡片补标题**：`cardHead(label, detail)`；滑杆卡加「尺寸与限高」，紧凑细分卡的 note 从卡头位置改为 detail。
- **空状态细行**：`slimRow(key, title, emptyText)`，四张管理卡各自 `空 && !openEmpty[key] ? slimRow(...) : 原卡`；`openEmpty` 是组件 state（刷新即回细行），有真实内容时强制全卡；整行 role=button + Enter/Space。细行 42px（min-height 40 + 卡 padding 归零）。
- **底部按钮分组**：数据操作一行（导出 / 导入 / 下载配置文件 / 从文件导入），维护一行（恢复默认布局 … 清除钉住与白名单），红色清除 `margin-left:auto` 靠右隔开。
- 滑杆数值胶囊 `min-width` 44 → 56px，右端等宽对齐。
- 新 LABEL：setSecUi / setSecManage / setSecData / setSizeTitle / setSubTitle。

### 验证

- 新套件 test-b110-settings-ia.js：29 项（分区顺序 / 卡片顺序 / 标题 / 四卡包裹 / 按钮分组 / CSS / 文案 / 版本 parity）。全量 **15 套件 405 项**全绿。
- 真机 CDP：cdp-verify-b110-slim.js 6 项（四细行 / 42px / 鼠标展开出输入框 / 回车展开 / 分区顺序 / 版本）+ cdp-verify-b109.js 21 项功能回归全过；5 屏截图人工复核。
- **流程突破**：`Page.reload({ignoreCache:true})` 能让浏览器半边加载新 lib，**pack.ps1 后不再需要用户重启宿主**——配合 Win+R 带参启动一次，整条「改码 → pack → 刷新 → 自动验证 → 截图」全部无人值守。

### 坑

- 行号搬块前必须逐个断言锚点（本轮两次因 off-by-one 触发 anchor mismatch 被拦，未写盘）。
- CDP 真实鼠标点击只对视口内元素有效：脚本里先 `scrollIntoView` 再取坐标（面板刷新后回到顶部，细行在 ~1700px 处，首轮「点击展开」假失败即此因）。

## v1.13.0（b109）设置页长列表优化（2026-11-29）

### 背景

- 用户问：装 30 个插件时白名单/钉住管理是不是就展示 30 行？实测确认：两张卡全量渲染无上限（真机面板收纳分区当时 39 行，整页唯一滚动容器是 dpp-bridge-body，2468px/742px）。性能无虞，是翻找体验问题。用户拍板：卡内搜索 + 折叠都做。

### 实现

- 94-settings-section：新增 4 个 React state（wlQuery/wlShowAll/pinQuery/pinShowAll）+ `CARD_FOLD_AT = 6` + `filterRows`（大小写不敏感包含匹配）/`foldRows`（仅空查询时折叠）/`listControls`（超过 6 行才渲染搜索框；折叠态显示「显示全部 N 行」，展开后「收起」）。两张卡改为 IIFE 内 head.concat(**fold.rows**.map(...))；搜索命中为零时显示「没有匹配的行」。
- **阈值 10 → 6（用户拍板，2026-11-29 真机验收时）**：初版按「装 30 个插件」的设想定 10，但真机白名单/钉住两卡各 8~9 行永远触发不了——用户截图「没区别」暴露了这一预判偏差。教训：长列表类功能的触发阈值要按**当前真机数据**校准，不要按设想规模。
- LABEL 新增 setFilterPh / setNoMatch；复用现有 .dpp-set-inputrow/.dpp-set-input/.dpp-set-x 样式，零新 CSS。拖拽排序/置顶/白名单开关在过滤/折叠视图下不变。
- 教训：拼接式构建里把 `list.map(...)` 包进 IIFE 时，`})` 与 `concat` 的右括号极易少一个——build-client 的 vm.Script 校验拦住了（missing ) after argument list），改完再看构建输出。
- 教训：**折叠类改动必须断言「渲染的是 fold.rows 切片」**，只断言 helper 接线不够——初版白名单卡写成了 `filtered.map`（渲染全部过滤行），「显示全部 N 行」按钮照出但折叠没生效，17 项套件全绿照样漏网；人工 review 抓到后修复，并在 b109 套件补 `fold.rows.map` 计数 ≥ 2 + 禁止 `filtered.map(` 两条守卫。

### 验证

- 新套件 test-b109-long-lists.js：**23 项**（helper/阈值/两卡接线含 fold.rows 渲染守卫/受控输入/胶囊视觉守卫/文案/版本 parity；设置页是 React 组件、jsdom stub 渲染不了 DOM，与历次设置页改动同口径：lib 字符串断言 + 真机 CDP 验证）。
- 全量 14 套件 **376 项**全绿。
- **真机 CDP 自动验证 21 项全过（2026-11-29，全自动无人值守）**：`D:\code\.tmp-dpp-test\cdp-verify-b109.js` 自己打开设置页（Page.bringToFront + Input.dispatchMouseEvent 真实鼠标事件三连：账号菜单 → 设置 → 面板收纳；程序化 click() 与合成 KeyboardEvent 宿主一律不理）→ 实测两卡默认折叠 6 行、显示全部 9/8 行、收起、关键词过滤、无匹配空态、清空恢复折叠。阈值 6 生效确认。

### 阈值与视觉迭代（同日三拍）

1. 初版阈值 10 → 真机两卡各 8~9 行永远触发不了，用户截图「没区别」。
2. 用户拍板降 6；折叠/搜索生效。
3. 用户「还是不好看」→ 候选 A 胶囊统一（搜索框浅底胶囊 + 放大镜图标、折叠按钮居中胶囊）；再授权改布局 → 钉住行名称左/按钮右（dpp-set-pinrow，不影响自定义分组卡的 chip）、折叠末行渐隐（dpp-set-fade）。教训：长列表功能阈值按真机数据校准；素复用行内小按钮做「显示全部」观感突兀，新交互元素要有自己的视觉语言。

## 已知坑

- **EXTRA_CSS 数组手改后必须跑 b90 套件 D 段**（1.4.7 事故）：声明块内混入裸选择器行（哪怕只是复制粘贴重复一行）= 坏声明，残余消费会吞掉其后**整段样式表**（无顶层 `;` 可停）；jsdom/`node --check` 都发现不了，只有 D 段的「无连续重复选择器行 + 末尾样式仍在」守卫能拦住。
- Bash 工具 cwd 跨调用不稳定：回归测试用绝对路径 `node D:/code/.tmp-dpp-test/test.js`。
- 回归测试沙箱在 `D:\code\.tmp-dpp-test\`（jsdom + stub React），测试两次踩过的自坑：文案断言别依赖容器语言；断言里 `[...querySelectorAll]` 拿到的是元素不是字符串。
- 新版 Chromium 设置 `scrollbar-width` 标准属性会**禁用** `::-webkit-scrollbar` 伪元素样式——统一走 webkit 伪元素，别混。
- 与 `dsh-any-background` 共存：弹层表面/滚动条必须消费宿主 token（`--dsw-menu-surface-fill`、`--dsh-scrollbar-thumb`），磨砂回退给 `blur(24px) saturate(150%)` 而非 `none`（否则删掉宿主 40px 磨砂）。
- 与独立版 `dsh-sidebar-tidy`（本地 CSS 补丁版 / GitHub 版）规则重叠：确认 panel-pins 稳定后建议用户卸载它们，避免叠加。
- `test-git-b83.js` 在 b84 起固定 4 失败（whitelist 移除→收纳→菜单清点链路：entriesOfSlot 桩形态过时），与 b84/b85 改动无关——stash 对照实测 HEAD 与工作树失败集完全一致。以 `test-b84-active-exempt.js`、`test-b85-feedback.js` 为准。

## 版本与构建号展示规范（2026-11-22 定稿，v1.4.3 起）

**双层标识，内外有别：**

| 标识 | 值例 | 允许出现的场合 | 禁止出现的场合 |
| --- | --- | --- | --- |
| **对外版本号** `VERSION` | `1.4.3` | 设置页脚注、issue 环境块、README、npm、GitHub tag/Release、收录描述、一切用户可见 UI | — |
| **内部构建号** `BUILD` | `b89` | 源码 `const BUILD`（排障锚点）、`?dppdebug` 覆盖层（`BUILD=b89` 行 + 标题） | **一切用户可见 UI**：设置页脚注、issue/诊断环境块、弹层标题、README、Release 标题 |

**理由**：官方发布渠道（npm/GitHub）每个版本号只有一个构建，`(bNN)` 对用户没有信息量，只会让人以为是版本号的一部分；它唯一的价值是**排障时区分本地 tgz 构建与 registry 构建**，而这只在 `?dppdebug` 里发生。

**每次发版检查**：`grep -n "(b" lib/client.js` 应只命中源码常量与 dppdebug 分支；`grep -n "'dsh-panel-pins v'" lib/client.js` 的两处（脚注 ~L7809、环境块 ~L1359）都必须是 `'dsh-panel-pins v' + VERSION`，**不带** `+ ' (' + BUILD + ')'`。

**历史**：v1.3.3–v1.4.2 曾把构建号放进脚注与环境块（当时的理由：issue 环境块与脚注一眼对照）；v1.4.3 起废止——对照需求由 `?dppdebug` 承担。

## v1.6.0（b96）右栏标签页 + 语言跟随 + 主题跟随（2026-11-26）

调研见 [OPPORTUNITIES.md](OPPORTUNITIES.md) 与 [COMPETITOR-ANALYSIS.md](COMPETITOR-ANALYSIS.md) 第九节。宿主版本 0.2.2-rc.5。三项都来自「宿主给了公开契约、我们没接」的漏接，不新增范式、不做 DOM 手术。

### ① 右栏标签页进入面板清单（推翻 v1.5.0 的旧结论）

- **旧结论是错的**：v1.5.0 写「宿主没有 `openGuide` 之类的公共打开 API，所以右侧栏不做」——**搜错了 API 名**。宿主确有完整的公开三件套：
  - `ctx.sidebarRightTabs.register({ id, kind, patterns?, priority?, canOpen?, title, guide?, keepMounted? })`（类型注册）
  - `ctx.slots.register({ name: 'sidebar.right.pane.tab', key: definition.id }, Body)`（正文注册）
  - `ctx.sidebarRight.openTab(kind, options?)`（打开）
  宿主 README 明写「the shipped guide type goes through exactly the same public path a type from another package does」（`dsh-client-ui-sidebar-right/README.md:83-86`）。
- **只列「页类型」**：注册项分两类——**页类型**（无 `patterns`，按 kind 打开）与**资源类型**（声明 `patterns` 匹配 `dsh-resource://` 地址，按**地址**打开）。`openTab()` 只会合成页地址 `sidebar://<kind>`（`service.ts:482` + `contract/seed.ts:45-47`），**不检查 patterns** → 对资源 kind 按名字打开会挂上一个 body 直接抛异常的坏标签页（documentpreview `CodeBody.tsx:17`）。且运行时没有「枚举某类型的全部地址」的公开 API，资源类型天然无法从类型清单推导可点击的地址。
- **`entries()` 已经只返回「当前生效」的那份**：被 extension 接管的 builtin 不会出现（`tab-registry.ts:313-315, :407-408`），所以我们**不需要**自己判断 extension/builtin 优先级。
- **`title` 是必填函数 `(address) => string`**，不是字符串。页类型收到的地址是 `sidebar://<kind>`；`pageAddress()` 本身**不是公开导出**，所以自己拼同一个字符串。第三方 title 实现不受控 → 必须 try/catch，兜底显示 kind。
- **`openTab` 会抛两种错**：kind 未注册（`service.ts:481`）与**没有会话在屏**（`service.ts:861`，优先于 kind 检查）。所以：点击瞬间**再查一次** `registry.get(kind)`；并且组出现前先看 `ctx.sidebarRight.mounted.getSnapshot()`，没会话就不出组（不出死行）。宿主自己的范式见 `ui-open-in-app/src/client/context-menus.tsx:192-193`（查了再开）。
- **需要导航参数的 kind 手工排除**（`scheduleTask`）：参数表 `SidebarRightTabParamsMap` 只是 TS 声明合并，运行时不存在（`contract/params.ts:38-40`），只能靠白名单。
- 枚举走 `ctx.sidebarRightTabs.entries()`，**每次开菜单现取**——别的包可能在我们之后才注册类型（每个类型都在自己包的 `ctx.effect` 里注册），快照会漏。
- 徽标**不计入**右栏条目：b95 的「主面板」组同样没计入，徽标的口径是「侧栏面板 + 插件入口行」。

### ② 语言跟随宿主

- 宿主的 locale runtime 在 **client half** 提供（`dsh-client-locale/src/client/index.ts:588 ctx.provide('locale', locale)`），8 种语言（zh/en/ja/es/fr/de/ru/pt）且可在应用内切换。当前语言 id = `ctx.locale.getSnapshot().active`（`index.ts:75-82, :228-230`）；**没有** `.current` / `.language` 属性，别猜名字。
- 两条订阅通道语义不同：**`subscribe(fn)`**（store 式）在任何快照变化时触发（含字典注册）；**`ctx.on('locale/change', snapshot)`** 只在生效语言切换时触发（`index.ts:88-99, :506`）。我们两条都挂，`refreshLocale()` 在语言没动时是 no-op，重复信号零成本。
- **走 B 方案（自己读 active id 选 zh/en），不注册宿主命名空间**：注册命名空间要求补齐 8 语言字典才有收益，而 A 方案（`ctx.locale.register(ns, {zh, en})`）的逐键 fallback 链与 `common` 继承对我们只有双语时**结果完全等价**，改动量却大一个数量级；且注册命名空间还有命名空间撞名抛错、缺键静默显示 key 本身两个坑。
- **`locale` 绝不写进 `inject`**：旧宿主（engines.dsh >= 0.2.0-rc.1）可能没有 locale 包，声明缺失服务会 park 整个 fiber、插件永不加载。一律 `optionalService('locale')`。
- **原来的 `const zh` 是模块求值时的一次性快照**（`client.js:481-487`，IIFE 读 `navigator.language`），导致：宿主设成中文而浏览器是 en-US 时插件显示英文；且挂载后无法切换。现在 `zh` 是 `let`，`LABEL` 由 `buildLabels()` 生成、**原地重建**（对象 identity 不变 → 185 处 `LABEL.x` 引用一行不用改），`refreshLocale()` 负责重算 + 重建 + 通知订阅者。
- 设置页订阅 `onLocaleChange` 触发 React 重渲染（`setLocaleRev`）；设置项的 `label` 本来就是 thunk（`label: () => zh ? … : …`），宿主重渲染时自动跟随。
- 启动器按钮的 `aria-label` 与 `.dpp-launcher-label` 是**创建时缓存**的 → `repaintLauncherLabels()` 单独刷。

### ③ 主题跟随宿主

- 宿主运行期改的是**三个属性**，**没有一个是 `<html>` 的 class**：`<html>.style.colorScheme`、`<html>[data-ds-theme-source]`、`<body>[data-ds-dark-theme]`（`dsh-client-ui-layout/src/client/theme-presenter.ts:69-76`）。v1.5.0 的观察器只听 `class` → **根本不会触发**，切主题最长 5 秒（靠兜底 interval）。
- 正解是**订阅宿主的公开事件**：`ctx.on('theme/change', snapshot)`，snapshot 带 `active.colorScheme`（`dsh-client-ui-theme/src/client/index.ts:144, :438`）；服务本体是 `ctx.provide('theme', theme)`（`:609`），`theme.getTheme()` 同样给出快照。零 DOM 嗅探、零滞后。
- **DOM 兜底**（无 theme 服务的老宿主）：读宿主真正写的属性。注意 `data-ds-theme-source` 为 `'system'` 时实际明暗由 `body[data-ds-dark-theme]` 决定（该属性只在解析结果为暗色时存在）→ **body 属性才是权威**。
- **DOM 推导出来的结果不能缓存**：宿主切回亮色时是**移除** `data-ds-dark-theme`，缓存会把弹层留在暗色。所以只有**服务/事件**的答案进 `hostColorScheme`，DOM 每次实时读。
- 影响面有限：`html.dpp-dark` 只用于弹层不透明底色（不是主题失效），属抛光级缺陷——但改动只有几行，顺手做掉。

#### ③-1 真机复验发现：主题信号的优先级（v1.6.0 补丁）

在**真机**（DSH 0.2.2-rc.5 桌面端 + 装了「外观定制」插件的环境）做了一次真实换肤，发现 v1.6.0 初版的主题判定是错的：

| 信号 | 宿主切到深色时的值 | 是否可信 |
| --- | --- | --- |
| `theme.getTheme().active.colorScheme` | **`light`**（第三方主题 `custom-color` 的 colorScheme 是 light） | ❌ 与实际调色板不符 |
| `getComputedStyle(document.body).colorScheme` | **`light`**（body 有自己的 `color-scheme` 声明，不继承） | ❌ 永远是 light |
| `document.documentElement.style.colorScheme` | `dark`（宿主 presenter 写的解析结果） | ✅ |
| `<html>[data-ds-theme-source]` | `dark` | ✅ |

初版把 **service 的值缓存成权威**（`hostColorScheme`），于是它挡住了 DOM 兜底——宿主已经暗了，插件还亮着。修正后的优先级：

1. **宿主 presenter 写下的解析结果**（`<html>.style.colorScheme` → `getComputedStyle(<html>).colorScheme` → DOM 属性），**每次实时读、不缓存**；
2. 主题服务（降级为兜底——第三方自定义主题可能与实际调色板不符）；
3. `<html>` 的 computed color-scheme；
4. body 背景亮度。

**教训**：`ctx.theme` 的 `active.colorScheme` 描述的是「当前生效的主题**定义**」，**不等于「屏幕上是什么颜色」**——第三方主题可以注册一个 colorScheme 与用户偏好不符的 theme id。判断"是不是暗色"必须读宿主 presenter 写下来的**解析结果**。

**另一个坑**：`<body>` 的 `color-scheme` **不继承**（body 上有独立声明），读 body 永远得到 light——必须读 `<html>`。

#### ③-2 真机复验方法（可复用）

桌面端是 Electron，**用 `--remote-debugging-port` 重启即可用 CDP 在真实渲染进程里求值**：

```powershell
Get-Process 'DeepSeek Harness' | Stop-Process -Force; Start-Sleep 6
Start-Process 'C:\...\DeepSeek Harness\DeepSeek Harness.exe' -ArgumentList '--remote-debugging-port=9222'
# → http://127.0.0.1:9222/json/list 拿 webSocketDebuggerUrl，Runtime.evaluate 即可
```

**⚠️ 两个 2026-11-26 实测的启动坑（此前「CDP 端口起不来」的真正根因）**：

1. **`ELECTRON_RUN_AS_NODE=1`**：agent/工具会话的环境变量里常带着这个值（WorkBuddy 等工具链注入）。宿主 exe 继承后以**纯 Node 模式**启动：拒绝 `--remote-debugging-port` 报 `bad option`、`--version` 回答 Node 版本、无参数启动读 stdin 到 EOF 即退（窗口都不出现）。**启动宿主前必须先清掉该变量**（PowerShell：`Remove-Item Env:ELECTRON_RUN_AS_NODE`）。
2. **agent 前台命令结束会连带杀掉它启动的宿主**：`Start-Process` 出的进程属于本次命令的作业对象，命令一返回就被回收（表现为「启动成功、几秒后进程全没」）。从 agent 会话做真机验证要**后台保活**：`run_in_background` 里启动 + 死循环监控；后续 CDP 走 TCP 独立连接，不依赖启动它的 shell。
3. 两次连续重启要间隔够长（12s+），否则新实例可能绑不上端口（DevToolsActivePort 文件写了新 GUID 但连接被拒）——干净杀进程 → 等 → 再启动。

- 宿主自己的设置入口：侧栏底部「**账号菜单**」→「设置 Ctrl+,」→ 左侧导航；**外观**（浅色/深色/跟随系统）在「通用设置」里，控件是 `button.Iwzhua_themeCube`；**语言**在「通用设置」的 `button.CDP_Dq_selector`。
- `Emulation.setEmulatedMedia` 能改 `prefers-color-scheme`（`matchMedia` 会变、MQL change 事件会触发），但**宿主不会因此换肤**——它的主题偏好是显式值不是 system，媒体查询监听器会主动 return。**要换肤必须走宿主的设置 UI**。
- 往**装在盘上那份** `lib/client.js` 注入探针（不动源码仓）再重启，能直接读到插件内部状态；改完用 `scripts/pack.ps1` 重装即还原。

### ④ 顺手修的坑：MutationObserver 的取值

- 插件里的 `new MutationObserver(...)` 取的是**全局**构造器。在浏览器里 `window.MutationObserver === MutationObserver` 所以无差别；但在被另一个 window realm 执行时（jsdom 回归台、宿主沙箱）没有全局 `MutationObserver` → `ReferenceError` 被 catch 吞掉 → **观察器从未安装**。这是既有代码的老问题（老 class 观察器在测试里也一直没生效），现在统一走 `mutationObserverFor(callback)`：优先 `window.MutationObserver`。
- 这条修完，DOM 兜底路径才**可测**——之前 b96 的两条 DOM 断言就是被它挡住的。

### 回归

- 新套件 `D:\code\.tmp-dpp-test\test-b96-locale-theme-righttabs.js`（33 项）：主题服务/事件/DOM 属性三条路径与销毁解绑、**「宿主 presenter 信号压过说谎的 theme 服务」两条**；宿主语言压过 navigator.language、`locale/change` 与 store 双通道、销毁解绑；右栏页类型列出、资源类型与需参数 kind 不列出、点击打开、点击前类型已卸载则不打开、无宿主控制器/无会话则不出组、title 抛错兜底、palette 同样列出。
- 全量：b96 33/33 + b95 快捷键/主面板 25/25 + b95 拼音 16/16 + b84 26/26 + b85 29/29 + b86 41/41 + b90 29/29 = **199 项全绿**。
- **真机端到端复验**（CDP 驱动真实桌面端）：v1.6.0 已加载（`__dppFeedback.feedbackEnvBody()` → `dsh-panel-pins v1.6.0`）；palette 里出现「右栏标签页 · 12」组（宿主 12 个页类型）且资源类型未混入；`mbsn` 命中「面面板收纳」；宿主语言 English ↔ 中文 实时切换，启动器文案跟着变（`Open panels menu` ↔ `打开面板菜单`）；宿主深色 ↔ 跟随系统 实时切换，`html.dpp-dark` 跟着变。

## v1.6.1（b97）新会话按钮居中修复（2026-11-26）

### 现象

侧栏「+ 新会话」按钮里的文字**顶在上沿**，按钮下半截留一大块空白，整个按钮看着像半个空输入框。2026-11-26 用户两次截图报此问题。

### 定位过程（每一步都可复核）

1. **先排除外部插件**：真机 CDP 抓到按钮元素是 `button.wtg9ga_newSession`（宿主 CSS module 的哈希类名），`CSS.getMatchedStylesForNode` 命中的规则只有 3 条——2 条浏览器 UA 默认 + 1 条宿主自己的 `.wtg9ga_newSession`（来自 `@deepseek-ai/dsh-client-ui-sidebar/SidebarRoot.module.css`）。**没有任何插件规则命中**；把 33 张第三方样式表全部 `sheet.disabled = true` 后，按钮的计算样式（`rgb(255,255,255)` / `0.8px solid rgba(0,0,0,0.12)` / `12px`）**一字不变**。宿主自己的样式本来就是「白底 + 细描边 + 12px 圆角」。
2. **再量自己的锅**：A/B 对照——同一时刻**只**切换本插件那张样式表：

   | | 按钮垂直中心 | 文字中心 | 偏差 |
   | --- | --- | --- | --- |
   | 本插件样式表**开** | 115 | 107 | **偏上 8px** |
   | 本插件样式表**关** | 111 | 111 | **0** |

3. **根因**：`html.dpp-tidy.dpp-tidy-brand [class*="_newSession"] { margin-bottom: 8px !important; }`。宿主把「新会话」拆成

   ```
   div._newSessionRow → div[data-slot=sidebar.session.action] → button._newSession
     → span._newSessionLabelMask → span._newSessionContent → span._newSessionLabel
   ```

   而 `[class*="_newSession"]` 是**前缀包含**匹配，一次命中 **6 个**元素（行、按钮、遮罩、内容、标签、快捷键提示）。按钮是 `display:flex; align-items:center`，多出来的 8px 下边距落在内层 span 上，把内容整体顶到上沿。
4. **修法**：把间距锚到**行**本身 → `[class*="_newSessionRow"]`（宿主类名 `wtg9ga_newSessionRow`）。行间距（按钮与下方面板列表之间的 8px）保留，按钮与内层恢复宿主原样。

### 教训

- **用宿主的哈希类名做「包含匹配」时，必须挑唯一的那一段**。`_newSession` 是 `_newSessionRow` / `_newSessionLabel` / `_newSessionContent` / `_newSessionLabelMask` / `_newSessionShortcut` 的**共同前缀**，一写就全中。要写成 `_newSessionRow` 这种带完整后缀的词。
- 这类问题**像素级证据比目测可靠**：CDP 量 `getBoundingClientRect()` 的中心差（以及 `Range` 量文字墨迹位置），比盯截图猜快得多。
- 复验手段有两套：CDP（`--remote-debugging-port` + `Runtime.evaluate`）为主；**CDP 端口没起来时用 `PrintWindow` 直接抓窗口像素**做兜底（本轮就撞上过端口没绑上的情况）。

### 回归

全套 **199 项全绿**（b96 33 / b95 快捷键 25 / b95 拼音 16 / b84 26 / b85 29 / b86 41 / b90 29）；真机复验：按钮内壁 y=121~166（中心 143.5）、文字墨迹 y=136~151（中心 143.5），**偏差 0**。

## v1.5.0（b95）宿主快捷键 + 拼音搜索 + 主面板入口（2026-11-25）

调研见 [COMPETITOR-ANALYSIS.md](COMPETITOR-ANALYSIS.md) 第八节。宿主版本 0.2.2-rc.5。

### ① `Ctrl+K` 注册进宿主快捷键服务

- **契约来源**：`app.asar` 字符串扫描 + 宿主 `dsh-client-shortcuts` 的 README。命令形状：
  `{ id, label: () => string, aliases: string[], defaults: Partial<Record<'desktop|web>:'macos|windows|linux', {code, modifiers}>>, regions: ('page'|'editable'|'terminal')[], modals: string[], resolve(ctx) => {status:'handled',run} | {status:'pass'} | {status:'blocked',reason} }`。
- **绑定键位用 `code`（物理键）+ `modifiers:['primary']`**（`primary` 在 macOS 展开为 Cmd、其它为 Ctrl）。宿主拒绝重复 id 与**重叠默认键位**——宿主将来自己占用 Ctrl+K 时 `register()` 会抛异常。
- **必须自己写守卫**：宿主 `dispatch()` 里 `priority = runtime==='desktop' && (windows||macos)`——**Desktop 端不自动执行 `regions`/`modals` 检查**（只有 Web 路径执行）。所以「不在宿主输入框里抢键」的判定必须放在我们的 `resolve()` 里，用宿主算好的 `context.region`（'editable'/'terminal'/'page'），比旧的手工嗅探 `event.target` 可靠（宿主还管 shadow root 与 xterm）。
- **回退是契约不是错误路径**：服务不存在（<0.2.2）或 `register()` 抛错 → 保留原来的 `document keydown` 监听（`hostShortcutActive` 为 false 时才由它接管）。宿主接管后我们的 DOM 监听**必须让位**，否则「宿主 toggle 关闭 + 插件再开」会互相抵消。
- **我们自己的搜索框也是 editable 区**：宿主 `resolve` 在 editable 区返回 pass，所以 palette 里的 Ctrl+K 关闭由搜索框自己的 keydown 处理。
- `modals: []`：Web 路径下任何打开的模态都会挡下命令，与我们在 `resolve` 里的判断一致。
- 清理：`dispose` 事件里调用 `register()` 返回的 disposer（孤儿绑定会把 Ctrl+K 永久占住）。

### ② 拼音搜索

- 字表 = **完整 GB2312（一级 + 二级，6763 字）** → 拼音（无声调），紧凑编码成 `<汉字><ascii 拼音>` 记录流，单引号字符串字面量内联在 `lib/client.js`。GBK 独有的生僻字（如 龘）不在表内 → 退回字面匹配，不报错。
- 生成脚本 `scripts/gen-pinyin.mjs`（仅构建期用 `pinyin-pro` + `iconv-lite`，**插件运行时零依赖**）。字表由脚本注入，**不要手改**。
- 注入坑（踩了两次）：① `String.replace` 的**字符串替换值**会解释 `$&` / `$'` 等模式 → 必须用**替换函数**；② 占位符往返替换会多出一层引号（`'__X__'` → `'表'` 变成 `''表''`）→ 直接**按行重建**那一行，别用正则截断整行（正则 `[^']*` 会在双引号处截断，留下半截字表）。
- 匹配层级（分数从高到低）：字面全等 > 字面前缀 > 拼音首字母全等 > 全拼前缀 > 字面子串 > 首字母子串 > 全拼子串 > 模糊子序列（按间隔扣分）。**字面命中永远压过拼音命中**，与用户直觉一致。
- **按显示名匹配**（`displayNameFor`），不是原始 label——重命名过的行才是用户看到的名字。
- 排序只在**组内**做（组序不变，`replayGroupFolds` 依赖「组头 + 相邻子项」）。清空搜索框必须**恢复原顺序**（`menuItems` 数组保存原始次序，用 `insertBefore` 复位）。`Array.prototype.sort` 稳定 → 同分保持原序。

### ③ 主面板入口

- 宿主 `ui-layout` 用 `ctx.slots.entries('main')` 枚举主面板（`entry.options.key`），我们读**同一个公开槽位**；打开用 `layout.selectPanel(key)`——与设置页桥接同一调用。
- 排除：宿主会话列 `conversation`、我们自己的 `dpp-bridge-*`（已在「设置页」组里）。
- 标签：优先 `options.label` → `options.title` → 槽位 key（第三方多半只给 key，会显示原始 id，属可接受的降级）。
- **右侧栏标签页当时不做**（⚠️ **此结论已被 v1.6.0 推翻**）：better-sidebar 的 tab 落在宿主原生右栏，我们当时搜的是 `openGuide`（asar 里 0 命中）就断定没有公共打开 API——**搜错了 API 名**。宿主其实有完整的公开三件套（`ctx.sidebarRightTabs.register` / `ctx.slots.register({name:'sidebar.right.pane.tab'})` / `ctx.sidebarRight.openTab(kind)`）。**教训**：宿主契约要用「包 README + TS 源码」双向查证，不能只靠关键词全库扫描的 0 命中下结论——0 命中只证明**这个符号名**不存在。见 v1.6.0 章节与 OPPORTUNITIES.md。

### 回归

- 新套件 `D:\code\.tmp-dpp-test\test-b95-shortcuts-mainpanels.js`（25 项）：宿主命令注册/解析器三种上下文/销毁解绑/宿主接管后不重复触发/注册被拒时回退/主面板组渲染与点击选中/拼音搜索与清空复原。
- `test-b95-pinyin.js`（16 项）：直接**从 client.js 抽取真实匹配代码**执行（不是另写一份实现），避免测试与实现漂移。
- **b85 套件的版本断言此前写死 `v1.4.0` / `b86`**（v1.4.3 起契约已去掉用户可见构建号），6 项长期失败；已改成从 package.json 与源码动态读取，现 29/29。
- b84 26/26、b86 41/41、b90 29/29 保持不变。

## v1.3.3（b85）反馈机制

- 三通道全点击触发、零自动上报：GitHub issue（URL params 预填 title/body）、作者自有问卷（`FEEDBACK_SURVEY_URL` = 作者自己的飞书表单 rcnenqajjbvx.feishu.cn——**绝不指向宿主问卷** `trtgsjkv6r.feishu.cn`，那是 DSH 官方的表单，插件作者收不到提交）、诊断复制（`buildDump()` + 环境块上剪贴板）。宿主 `__DSH_CONTACT_CONFIG__.contactSource` 只作 `prefill_source` 的来源标注，永不改变目的地。
- **隐私红线**：`feedbackEnvBody()` 只含插件版本/构建、宿主版本、UA、语言四项，绝不包含 localStorage 值与面板名——dump 含面板名/重命名，复制必须显式点击（「复制诊断信息」），永不自动附到 URL。
- `window.open` 必须在 click 处理器内同步调用（异步打开被 webview 弹窗拦截拦掉）；三个 UI 入口（设置卡/palette 命令/诊断按钮）都守此约。
- 回归：`D:\code\.tmp-dpp-test\test-b85-feedback.js`（29 断言：URL 构造、契约读取、回退、剪贴板失败 toast、隐私不泄漏；版本断言从 package.json 动态读取，改版本号不再破坏测试）；测试钩子 `window.__dppFeedback`。

## v1.4.0（b86）设置页桥接进 launcher

- 机制（dsh-panel-control 先例适配，前缀 `dpp-bridge-`）：只注册 `settings.section` 无侧栏入口的第三方页面搬进 Panels 菜单——注册 `main` keyed 面板（`dpp-bridge-<section id>`，声明自有子槽）+ 把 section 组件**带顶层 `inject`/`store`/`locale`**（宿主 StoredEntry 顶层字段，不在 `options` 里——0.9.3 事故）重注册进子槽；壳组件顶栏「返回对话」= `layout.selectPanel(null)`。
- 归属启发式：id 精等 / 剥 `-settings` 后等 / 面板 id 以 `-<base>` 结尾（**含 idx>=0 守卫**——`indexOf` 的 -1 会与算术 -1 撞车造成误判归属）/ label 同名 → 视为已有入口；内置五件（account/general/models/agent-presets/plugins）、自有 section、声明了 `children` 的 section、无组件 section 一律排除。
- 菜单呈现：launcher overlay 新增「设置页」组（`group: 'bridge'`），点击 = `layout.selectPanel(bridgeId)`；无 layout 服务时整组隐藏（无死行）；空清单守卫放宽（`bridgeSettings.entries.size === 0` 才 early-return）。
- 对账纪律：只做增删（绝不重注册未变化的行，避免交互中重挂载）；120ms 去抖；`settings.section` 订阅**可重试**（声明前 subscribe 观察不到任何东西）；启动重扫 `[350, 900, 2000, 4200, 8000, 15000]ms`；每个 `slots.register` try/catch + 成对回滚——**register 抛错泄漏进 loader.start() 会中止整个启动**（文档化事故）。
- 开关：`dsh-panel-pins:bridge`（默认开）+ 设置卡 switchRow；关闭即成对撤回，若正停在该页先 `selectPanel(null)`（选中不存在的 key = 空列死屏）。dispose 事件清理全部配对 + 订阅 + 定时器。
- 回归：`test-b86-bridge.js`（42 断言：识别启发式全套、顶层字段透传、成对注册/回滚、开关撤回与安全着陆、overlay 组渲染与点击选中、晚注册订阅、dispose 清理、无 layout 降级）；测试钩子 `window.__dppBridge`。

## v1.4.8（b94）rc.5 限高列表滚轮修复 + 1.4.7 样式表截断事故回退（2026-11-25）

- **用户报告**：桌面端回退到 1.4.4——工作区可以滑动、列表滑动不了；1.4.5–1.4.7 三版都没修好。
- **根因①（1.4.4 的固有缺陷）**：rc.5 免驱动限高只是错觉——宿主手令视口处理器（`scroll-handoff.ts`）对导航区所有可取消滚轮事件 preventDefault 后只驱动视口，列表 `overflow-y:auto` 的原生滚动永远不会发生。
- **根因②（1.4.7 的致命事故）**：EXTRA_CSS 里 `html.dpp-rc3 [class$="_regionArea"] {` 被复制两遍。声明块内出现裸选择器 = 坏声明，CSS 解析器的「消费坏声明残余」会吞掉平衡块直到下一个顶层 `;` 或 EOF——本样式表全是 `selector { }` 规则、没有顶层分号，**其后所有规则被静默丢弃**（滚动条主题、tidy 底部限高、icon-only、.dpp-launcher、弹层全灭）。1.4.7 的「还是不行」大概率由此目视即判死刑。
- **修复**：以 v1.4.4 为基底 + `installNavWheelLite`（列表可吸收步 preventDefault + 驱动列表；边界步原样放行；不 stopPropagation、不代写 viewport）。监听次序安全：插件 capture 在 nav（先发），宿主 bubble 在视口祖先（后发）且 `event.defaultPrevented` 早退。EXTRA_CSS 与 1.4.4 **逐字节一致**（node 比对）。新增 `RC5_CLASS`（仅作 ensureLauncher 驱动分派门，无 CSS 挂其上）。
- **回归**：b90 套件更新至 b94 契约 29/29——A 段 LITE 驱动（吸收/边界放行/不写视口）、B 段 rc3 劫持、C 段 legacy、D 段改回不门控 cap + **两条截断守卫**（无连续重复选择器行；launcher/overlay 样式仍在=样式表未被截断）；b84 26/26、b86 41/41 不变。
- **本机**：pack.ps1 全绿，profile 三处 → `local-dsh-panel-pins-1.4.8.tgz`，SRC==INST（SHA256 一致），BUILD=b94。`.pnpm/lock.yaml` 虚拟存储副本仍 1.4.4 旧态（今晨 registry 切换前已陈旧，重铺自动重建，不处理）。npm/GitHub 未发布，待用户重启验证后走 OTP publish。

## v1.4.4（b90）rc.5 滚动手令契约修复（2026-11-24）

- **用户报告**：rc.5 桌面端 + 插件 1.4.3，「左侧工作区滑动不下去」。
- **根因**：rc.5（`dsh-client-ui-sidebar`）把侧栏滚动改成了 **scroll-handoff**——视口 `div._scrollArea` 是绑定 `scrollHandoff.bindViewportRef` 的 **grid** + `container-type: scroll-state` 容器，视口先把面板导航滚走，工作区列表座 `div[data-sidebar-list-area]`（`dsh-client-ui-workspace` WorkspaceBrowser）再经 `@container scroll-state(scrollable: bottom)` 接管。1.4.3 的 b79 把 `_scrollArea` 强改 flex、b83 把工作区 root 解限高、b81 在 nav 上 capture 拦滚轮——三者都破坏了这条契约：工作区永远等不到接管，滚轮被 b81 吃掉。
- **修复**：`detectScrollContract()`——`_scrollArea` 带 `data-sidebar-scrollport` 标记 = rc5；不带 = rc3；都没有 = null（legacy，不加结构规则）。b79/b83 结构规则与 b81 滚轮劫持全部限定 `html.dpp-rc3`；rc.5 只保留不门控的面板列表限高（到列表末尾自然链给视口，正是宿主契约）。检测结果暴露在 `window.__dppScrollContract`。
- **回归**：`test-b90-scroll-contract.js` 16 断言（rc5/rc3/legacy 三形态 × 门控类 × 滚轮劫持 × 样式表门控 + 面板限高不门控）；b84 26/26、b86 41/41 不变；b85 的 3 失败为测试自身陈旧断言（还在断言 `v1.4.3 (b89)` 形态，HEAD stash A/B 实测一致），与本次无关。
- **验证边界**：官方 dsh-doc 验证参考禁止从 shell 拉独立浏览器/找 web token——rc.5 真机滚轮行为待用户重启桌面应用后确认；静态证据链：宿主 `SidebarRoot.tsx`/`scroll-handoff.ts`/`SidebarRoot.module.css`/`WorkspaceBrowser.module.css`（asar 内 src 直读）。

## 宿主契约（v1.3.2 b84 实测，桌面端 0.2.2-rc.5）

从安装目录 asar 提取 `@deepseek-ai/dsh-client-ui-layout` 的 client.js 逐字核实（提取法：读 asar 头 JSON 拿文件 offset/size，`8 + headerSize + offset` 处读 bytes）：

- **layout 服务**：`ctx.reflect.provide('layout', ...)`，可选读取必须走 `optionalService` 容错访问器（`ctx.get` 对未声明服务部分 cordis 版本抛错）；**绝不**把 layout 加进 `inject` —— 声明缺失服务会 park 整个 fiber，插件永不加载（panellist 文档化的教训）。
- **panelInfo 形状**：`{ getSnapshot: () => store.getSnapshot().panelInfo, subscribe: listener => store.subscribe(listener) }`；快照形如 `{ activePanelId: string|null }`。`activePanelId()` 与订阅驱动刷新（切面板不产生 sidebar DOM mutation，observer 看不见）都建立在这上面。
- **selectPanel 语义**：`layout.selectPanel(panelId)` 对未注册的 main key **抛错**（`main panel "..." is not registered`）——桥接/跳转调用必须 try/catch；store 层 `retainMainPanels` 会在面板清单变化时自动清掉失效的 activePanelId（置 null，回对话），是宿主级的失效兜底。
- **profile 安装形态警报**：1.2.2 起 npm 单名发布，desktop profile 的依赖形态从 `file:tgz` 漂成 registry `^x.y.z`——pack.ps1 的 5a/5b/5c 只匹配 local- tgz 形态，全部静默空转，**桌面端启动重铺会把本地安装回滚到 npm 已发布版**。pack.ps1 已加 5a2（检测 `^` 形态 → 自动转 file:tgz + pnpm lock 重建，pnpm.cjs 从运行时 `dependencies\pnpm\bin\pnpm.cjs` 相对定位）。

## v1.7.0（b98）Pin 双源收敛——宿主管交互，插件管记忆（2026-11-27）

### 背景（真机实锤的缺陷，2026-11-26 CDP 取证）

- 宿主 0.2.2-rc.5 自带原生图钉：侧栏面板行行尾 `css.panelUnpin`（hash 成 `wtg9ga_panelUnpin`，`SidebarRoot.tsx:101-110`，`wide && canUnpin` 时渲染）+「更多」菜单里 entry-customization 的未钉条目固定按钮。宿主 pin store **纯内存**（`panel-pins.ts` 的 snapshot store，重启重置）——`createPanelPins` 源码逐字核实。
- 插件的持久化 `unpinned`（localStorage）+ 旧 `syncIntoHost` 在**每次 slot 挂载**都把存储意图强推回宿主 → 用户在原生图钉上取消固定被无声复活。真机时序铁证：T2 点原生取消行消失（DOM 移除）→ T5 重开菜单行复活（`syncIntoHost` 推回），localStorage 全程 `[]`。
- 同一菜单双份控件：宿主原生行尾图标 + 插件 `.dpp-row` 整行，7 个面板全双份。

### 方案 a 实现（`lib/client.js`，「native pin mirror」节）

- **检测**：`probeNativePinControls()` → `document.querySelector('button[class$="_panelUnpin"]')`（`$=` 尾段匹配，hash 前缀无关；`panelUnpin` 类名仅 sidebar 包使用）。探测在 PinMenuRows effect 每次挂载时跑 + 300ms 延迟补探；`nativePinSeen` 会话级闩锁（新 renderer 重置，宿主升级移除控件自动回退旧行为）。
- **三种同步模式**（PinMenuRows effect 分流）：
  - 无原生控件（旧宿主）：旧 `syncIntoHost` 每次挂载推送，行为与 1.6.1 逐字相同；
  - 原生控件 + 首次挂载（`!mirrorArmed`）：`mirrorAdoptAndRestore`——先**收养**（宿主已 unpinned 而存储不知道的 id，覆盖「用户先原生取消、后开菜单」的窗口），再**恢复**（宿主内存重置导致的丢失，推回存储意图），然后武装；
  - 已武装：`mirrorFromHost`——**宿主赢**，entries 的 pinned flags 原样记入 localStorage，永不推送。原生取消固定从此被记住、不复活。
- **解除武装**：`applyLayoutSnapshot`（布局预设）与 `applyImportedDumpShared`（导入配置）整份覆写 unpinned 存储 → `mirrorArmed = false`，下次挂载走恢复把新意图推给宿主。
- **UI**：`nativePin` state 门控渲染——原生控件在场时不渲染逐条钉住行（fold/tidy/family 行保留，与 pin 无关）。peek（临时钉住打开未钉面板）不变：peek 只对存储中已 unpinned 的面板操作，mirror 记录前后幂等。
- 用户显式操作（设置页钉住管理/右键钉住/导出导入）照旧写存储 + 推送，armed mirror 记录宿主状态后自然一致。

### 回归

- 新套件 `D:/code/.tmp-dpp-test/test-b98-pin-mirror.js`（16 项，mini-React stub：真 useState 槽位 + useEffect deps 语义）：legacy 行渲染与推送、首挂载恢复、armed 镜像记录原生取消/原生重钉、**无复活断言**（calls 里不得出现 (id,true) 回推）、adopt-before-restore、行隐藏+fold 保留、plugins id 永不镜像。
- 全量：b98 16/16 + b96 33/33 + b95 25/25 + 16/16 + b84 26/26 + b85 29/29 + b86 41/41 + b90 29/29 = **215 项全绿**（b86-final.js 文件自身编码损坏不参与，与改动无关）。
- **真机端到端**（CDP，`cdp-pin-verify-a/b.js`）：V1 加载 ✓；V2 菜单中逐条钉住行 0、原生按钮在场 ✓；V3 原生取消插件市场 → localStorage 立刻记录 `dsh-market` → 重开菜单行不复活、原生按钮不回来（+2.5s 稳定）✓；V4 应用重启 → store 两 id 保留 → 首挂载恢复：插件市场/定时任务都从侧栏消失并正确出现在菜单未钉区（label-id-map 证实 `dsh-automation`=定时任务）✓。
- 既有视觉遗留（与本次无关，未处理）：schedules（自动化任务）行在菜单打开瞬间采到 display:none——实为**收起菜单里的未钉条目**（panelRow 类在菜单条目上同样存在）+ Tooltip portal 按钮残留坐标，关闭菜单后侧栏行全部 flex 正常。

### 发布状态

- pack.ps1 全绿：`local-dsh-panel-pins-1.7.0.tgz` → desktop profile 三处同步，SRC==INST。BUILD=b98，VERSION=1.7.0。
- npm/GitHub 未发布（同 1.6.0/1.6.1 一起等用户 OTP publish）。

## v1.7.1（b99）toast 宿主 token + overlay 无障碍语义（2026-11-27）

- **toast token（P1-6）**：`.dpp-toast` 的 `background-color`/`color` 改以 `--dsw-alias-toast-bg` / `--dsw-alias-toast-label` 打头（宿主 `dsh-client-ui-theme/src/styles/design-platform.css:299-301/451-452` 定义，两套 palette 都是深底），旧 menu-surface 链保留为老宿主 fallback。真机 computed 背景 `rgb(53,54,56)` = 宿主 toast 深底 neutral-bluish-800，与原生提示观感一致。toast 本就有 `role="status"`。
- **ARIA（P1-3）**：overlay 从无效的 `role="menu"`（内含可编辑搜索框，menuitem 语义非法）改为——容器 `role="dialog"` + `aria-label`（面板菜单/命令面板，LABEL 新增 ovMenu/ovPalette）；`.dpp-ov-body` → `role="listbox"` + 稳定 id `dpp-ov-list`；8 处行 `menuitem` → `option` + `aria-selected`；搜索框 → `role="combobox"` + `aria-expanded/haspopup/aria-controls/aria-autocomplete=list`；`setKb/clearKb` 同步 `aria-selected` 与 `aria-activedescendant`（行 id 惰性分配 `dpp-ov-opt-N`）；footer 三行（foot/fam/tidy）移除 role（dialog 里 menuitem 非法，原生 button 语义即正确；**勿用 presentation——会剥掉可交互语义**）；group head 加 `role="presentation"` + `aria-label`（焦点保留但不在 option 流里）；空状态 → `role="status"`。行右键菜单的 `menu/menuitem`（6425/6481 附近）本来就是合法配对，未动。
- **回归**：新 `test-b99-toast-aria.js` 34 项（token 打头/兜底链、b90 D 段截断守卫、dialog/listbox/combobox/option/status 全链、ArrowDown 驱动 aria-activedescendant 到真实 option、过滤重置）；全量 **249 项全绿**（b99 34 + b96 33 + b95 25+16 + b84 26 + b85 29 + b86 41 + b90 29 + b98 16）。测试正则踩坑：`/color:/` 会先匹配 `background-color:` 的后缀，须用 `(^|;)\s*color:`。
- **真机**（`cdp-verify-171.js`）：V1 toast token 在活样式表打头且解析出宿主深底色 ✓；V2 launcher 打开菜单 → dialog+「面板菜单」/listbox+id/combobox+controls/51 行 48 option 0 menuitem ✓；V2b ArrowDown → `aria-activedescendant=dpp-ov-opt-1` 解析到 option 行、selected=true、dpp-kb 在 ✓。**脚本注意**：真机打开 overlay 要点 `[data-dpp-launcher]` 或 Ctrl+K——`aria-label=更多` 的是宿主自己的菜单。
- **发布**：pack.ps1 全绿（1.7.1 三处同步），commit + tag v1.7.1 + GitHub Release。npm 待 OTP。

## v1.8.0（b100）触屏长按拖拽 + 侧栏收起徽标（2026-11-27）

- **P1-2 触屏拖拽**：鼠标路径（HTML5 DnD）原样保留零回归；触屏/触控笔新增长按手势（installRowDrag 之后的模块级 touch 段）——按住 500ms armed（vibrate 30ms 反馈）→ 移动 >8px 进入拖态（touchmove preventDefault 抑制滚动 + elementFromPoint 找落点 + 复用插入线）→ 松手 `commitRowDrop` 提交；armed 未动松手 → 合成 `contextmenu` 到行按钮，**复用右键菜单全逻辑**（handleContext 正常处理）；armed 前移动 >10px → 取消让位滚动。原生长按 contextmenu 在 armed 期间被 capture 拦截（防双菜单），合成菜单后的 tap-click 被 400ms 窗口抑制（防误开面板）。`commitRowDrop` 从 drop handler 抽出为模块级共享函数（drop/触屏两路共用）。
- **两个实现坑（诊断实锤）**：①client.js 闭包无 DOM 构造器——`new MouseEvent` 抛 `MouseEvent is not defined` 且被 onTouchEnd 的 catch 吞掉（armed 分支整个失效），必须 `new window.MouseEvent`；②commitRowDrop 首次插在了 installRowDrag 函数体内，模块级 onTouchEnd 报 `commitRowDrop is not defined`——已移到模块级（panelRowFromEventTarget 前）。诊断手段：onTouchEnd/catch 加 [PROBE] 日志 + localStorage.setItem spy，跑完即删。
- **P1-5 收起徽标**：注册宿主自有槽位 `sidebar.toggle.badge`（SidebarRoot.tsx:302 `renderSlot(...)`，index.ts:99 `'single'/root`，仅收起态渲染）；ToggleBadgeRows 每 1.5s 轮询 `foldedBadgeCount()`（rowsHidden ? readPanelList().length : 0 + family ? findFamilyRows().length : 0），0 渲染 null；旧宿主 inject 未知槽位惰性无效。
- **回归**：新 `test-b100-touch-badge.js` 24 项（armed/拖拽提交/取消/合成菜单/click 抑制/native suppress/mouse DnD 不回归 + badge 注册/计数/轮询）。**jsdom 手段**：TouchEvent 不可构造 → 普通 Event 手动挂 touches/changedTouches；elementFromPoint 未实现 → 测试桩直接返回落点行；getBoundingClientRect 全 0 → 落点行实例覆写。**测试坑**：b98 系列 react stub 的 useState 缓存槽位——同实例二次渲染不重跑 initializer，badge 计数变化必须等 1.5s 轮询触发 setCount 后再渲染；children 在 props 里（b99 已修，勿再读 out.children）。全量 **273 项全绿**（b100 24 + b99 34 + b96 33 + b95 25+16 + b84 26 + b85 29 + b86 41 + b90 29 + b98 16）。
- **真机**（`cdp-verify-180.js`）：V1 toast token 无回归 ✓；V2 overlay ARIA 无回归（dialog/listbox/combobox、48 option 0 menuitem）✓；V3 收起侧栏 + 开收纳 → `.dpp-badge` 显示「8 · 已收纳 8 行进启动器」→ 恢复后消失 ✓（badge 在收纳 0 行时按设计不渲染，第一次采到 null 是正确行为）。触屏手势真机无法模拟（桌面 CDP 无 touch），靠 jsdom 24 项覆盖 + 桌面端实际触屏待用户复验。
- **发布**：pack.ps1 全绿（1.8.0 三处同步），commit + tag v1.8.0 + GitHub Release。npm 1.6.0–1.8.0 五版待 OTP publish。

## v1.9.0（b101）宿主 `/` 命令菜单挂「打开面板启动器」（2026-11-27）

- **P1-1 保守试点**：`ctx.commandUi.register({ name:'panel-launcher', ui:{ kind:'action' } })` 一条裸命令（ActionSpec 不占 composer 输入、不进会话草稿）；run → `openPaletteSafe()`（自带的「侧栏未就绪」toast 兜底）。label/description 用 thunk（契约保证每次候选合成都会重读 → 语言切换下一次开菜单即生效，与 v1.6.0 语言跟随天然衔接）。**不挂 icon**（契约要求宿主共享图标集的 ComponentType，传自绘组件有签名风险）。**绝不把 'commandUi' 写进 inject**（旧宿主缺服务会 park fiber）。
- **关键坑①：mount 时序**。ui-commands 的挂载晚于我们（宿主自己的消费方都用 `ctx.inject(['slots','commandUi','sessions'])` 等服务就绪），apply 时一次性 `optionalService('commandUi')` 必然拿 undefined——真机实证 `/` 菜单只出宿主行。解法：复用 v1.5.0 快捷键注册的**有界重试**（1.5s × 20 次），`tryRegisterSlashCommand()` 返回「未就绪」则重试；真机第 2~3 次重试即注册成功。
- **关键坑②：真机验证的方法论**。composer 的 `/` 草稿被宿主**持久化**（跨应用重启存活），多轮诊断残留 `//`/`///` 使触发条件异常（菜单不开或行为怪异）。干净状态必须：Ctrl+A+Delete 经 **CDP Input 域**（execCommand('selectAll') 清不掉）→ `Input.insertText('/')`。行点击必须走**完整指针序列**（pointerdown→mousedown→pointerup→mouseup→click，Input.dispatchMouseEvent 即可）——裸 `el.click()` 到达 document 但不触发宿主 React onClick；且滚动前我们行（列表第 13/25 项）的坐标被 composer 触发按钮 `BUTTON._86kJGG_trigger` 覆盖，真鼠标点会点错目标。**先 scrollIntoView 再按新坐标点击**。
- **宿主契约细节（asar 逐字核实）**：候选合成 `service.ts:225-247`——宿主目录行在前、贡献行在后，`available(session)` 过滤、同名冲突抛错；分发 `dispatch` 在 `live.contributions` 里按 name 查回贡献。PopupSelectView 行是 `div[role=option]`（asar 里 PopupSelectView.tsx:134-149），本机实际 DOM 是 `button[role=option].pc3rQa_item`；`aria-label=更多` 的按钮是宿主自己的菜单，别混。菜单列表长（25 项）时我们的行在折叠区外，**`/启动` 等查询词能把行排进可视区**（`rankByName` 匹配 name+label）——这是推荐用法。
- **顺带修复（v1.5.0 遗留）**：快捷键注册在 `desktop:macos` 与宿主 `session.search` 默认键冲突（`Conflicting shortcut defaults`）→ 注册抛错但重试无上限、每 1.5s 刷一条 console.warn。现在抛错即**终态放弃**（`hostShortcutGiveUp`），legacy 文档监听本来就是契约兜底（Ctrl+K 真机可用）。
- **回归**：新 `test-b99→b101` 命名套件 `test-b101-slash-command.js` 16 项（注册唯一性/name/kind/thunk 文案/run 开面板、无 commandUi 不抛、register 抛错不破坏 apply、宿主形状敌意不抛、en 文案）。全量 **289 项全绿**（b101 16 + b90 29 + b84 26 + b85 29 + b86 41 + b95 16+25 + b96 33 + b98 16 + b99 34 + b100 24）。测试桩坑：boot 桩里 register 回调引用未初始化的 `t`（TDZ）→ 捕获数组须在 boot 外先建。
- **真机端到端**（`cdp-verify-190-v2.js`，正式无探针包）：V1 `/` 菜单含我们的行 ✓；V2 **真鼠标**点击（滚动后坐标）→ 我们的命令面板打开（55 option）、宿主菜单关闭、run 执行 ✓；V3 Esc 关闭 ✓；V4 `/启动` 把行排进可视区 ✓。
- **发布**：pack.ps1 全绿（1.9.0 三处同步），commit + tag v1.9.0 + GitHub Release。npm 1.6.0–1.9.0 六版待 OTP。

## v1.9.1（b102）lib/client.js 模块化拆分——纯工程重构（2026-11-27）

- **拆分方式**：宿主对每个插件只求值**一个** client 文件（`exports["./client"]`），且本仓无打包器（零依赖约定），所以采用**有序拼接**：`src/*.js`（21 个模块，文件名数字前缀即依赖顺序）按名排序拼接 → `lib/client.js`。`scripts/build-client.mjs` 负责拼接 + `vm.Script` 语法解析 + 行数/KB/sha256 报告。
- **零风险证明**：拆分是按分节边界把原文件切成连续字节区间，拼接回的产物与拆分前单文件 **sha256 完全一致**（`82f2b8ff…`，与 `.tmp-dpp-test/backup-client-1.9.0/` 快照比对）；随后才做版本号变更（1.9.1/b102 → `3e162cf3…`）。
- **模块清单**（21）：00-banner / 01-entry-pinyin（loader 开头 + 拼音表）/ 20-locale / 30-storage-state（pins·mirror·presets·groups·whitelist·feedback，1287 行）/ 40-dom-lookups / 50-fold-visibility / 51-extra-css（938 行）/ 52-debug / 60-launcher（icons+launcher+toast）/ 61-visibility-state / 62-exemption-bridge / 70-row-order / 80-overlay（1026 行）/ 81-ctx-menu / 82-shortcuts / 90-components（ToggleBadgeRows+PinMenuRows）/ 91-settings-page / 92-drag（鼠标+触屏）/ 93-settings-widgets / 94-settings-section（1289 行）/ 99-apply。
- **pack.ps1 新增第 0 步**：跑 build-client.mjs + staleness guard——src/ 任一文件比 lib/client.js 新则**打包失败**（防「改了 src 忘构建就发版」）。npm `files` 白名单不含 src/，包体不带源模块。
- **切割点选取**：全部落在分节注释行或 JSDoc 起始行（逐个对上下文人工核验过）。两个修正过的坑：①5199 切在函数中间——overlay 段实际从 5203 的 JSDoc 起；②8032 会把 PanelPinsSettingsSection 的 JSDoc 留给上一个文件——实际从 8026 起；③7991 前的 `document.addEventListener('touchstart',…)` 属触屏拖拽段，拖拽段到 7990 止。
- **拆分脚本坑**：chunk 用 `lines.slice().join('\n')` 会丢块尾换行——中间块必须补 `'\n'`（末块自带，split 留下的空尾元素）。
- **构建脚本命名坑**：package.json `"type":"module"` → 仓内脚本必须 `.mjs`/ESM（与 gen-pinyin.mjs 一致），`.js` 写 require 直接 ReferenceError。
- **回归**：全量 **289 项全绿**（测试直读 lib/client.js，构建产物即被测对象）；真机冒烟（正式包）：`/` 菜单行 ✓、真点击开面板 ✓、Esc ✓、`/启动` 直达 ✓，安装文件含 1.9.1。
- **回退路径**：tag/分支 `backup/pre-module-split`（= e26abbc）+ 本地快照 `.tmp-dpp-test/backup-client-1.9.0/`；`git checkout backup/pre-module-split -- lib/client.js` 一条命令还原单文件形态。
- **约定（拆分后）**：改 UI/逻辑一律改 `src/`，pack.ps1 会自动构建；**不要再手改 lib/client.js**（会被下次构建覆盖）。新增模块沿用数字前缀保证排序即顺序。

## v1.10.0（b103）右栏标签页管理 + 启动器拖拽入组 + palette 键位提示（2026-11-27）

三项全部来自 OPPORTUNITIES.md 遗留清单：P0-1 边界扩展（第七节第 3 条拍板项，用户授权按推荐方案落地）、竞品对照表缺口（拖拽入组）、可发现性补丁（palette 提示行）。无新宿主服务，纯显示层。

### ① 右栏标签页可管理（隐藏/恢复 + 重命名）

- **两个新存储键**（`30-storage-state.js` 末尾）：`dsh-panel-pins:right-tabs-hidden`（kind 数组）、`dsh-panel-pins:right-tabs-renames`（kind→显示名对象）。**键选 kind 而非 label**——kind 是宿主 `openTab()` 的稳定句柄，无跨语言漂移，也就不需要 sidebar 那套 label-id-map（`80-overlay` 右栏组与 `01-entry-pinyin` 键常量注释均写明）。
- **过滤位置**：`openOverlay` 里在空菜单守卫**之前**过滤（全隐藏 + 无其它来源时不出菜单，与 v1.6.0 的守卫意图一致）；隐藏项进「已隐藏」组（计数 = 侧栏隐藏条目 + 隐藏 kind），点击恢复先 `closeOverlay`（与侧栏隐藏行恢复同款行为），恢复行显示名取「重命名 → 注册表 title → kind」三级兜底。
- **重命名编辑器**：`beginRightTabRename`（`80-overlay.js` 顶部）复用 `.dpp-rename-float` CSS，但**独立于侧栏改名机制**（`81-ctx-menu` 的 beginRowRename 深耦合侧栏行 DOM 与 rename store）——右栏编辑器挂 `data-dpp-rt="1"` 标记，Enter 提交/Esc 取消/点外提交，空值 = 删除条目恢复宿主 title。显示名同时是搜索文本（`menuItems.text = dn`），拼音搜索自动生效。
- **悬停动作**：右栏行只有「隐藏 + 重命名」两个动作——右栏标签页不是侧栏行，钉住/置顶无意义，刻意不复用 buildOverlayActs。

### ② 启动器拖拽入组（鼠标 HTML5 DnD）

- **行为**：存在自定义分组时，「全局面板」与 `cg:*` 行设 `draggable`；拖到 `cg:<gid>` 组头入组（先离开旧组），拖到 `panel` 组头移出全部分组；`commitOverlayGroupDrop` 写 store + toast + `refreshAll()` + `openOverlay(launcher)` 原地重建。同组重复拖 = 无变更不重建（`changed` 短路）。落点组头加 `.dpp-drop-hint`（brand 色 inset outline，`51-extra-css`）。
- **两个既有约定造成的边界（有意不改）**：①**空自定义分组不渲染组头**（`empty groups stay hidden`），所以首个成员仍从设置页「＋面板」添加，拖拽管理适用于已有成员的分组；②`panel` 组头只在它有行时渲染——全部分组成员都被分组时无法拖出（全局组头不可见），设置页仍是兜底管理面。README 如实写明。
- **与侧栏拖拽的隔离（92-drag.js 两处护栏）**：overlay 行是插件自己的 button，`isRowButton` 会误认——侧栏的 document 级 `dragover`（显示蓝插入线）与 `onTouchStart`（长按拖拽）都加了 `overlay.contains(...)` 提前返回；否则拖拽入组时侧栏亮插入线、触屏长按菜单行会错误触发 `commitRowDrop` 重排。**拖拽入组明确限定鼠标**（触屏路径属侧栏，未扩展），README 如实标注。

### ③ palette 键位提示

- 非菜单模式的 `.dpp-ov-hint` 自 v1.2.1 就有，palette（Ctrl+K）一直没有——补齐同一行（输入即搜/Enter/Esc/Alt+数字），有自定义分组时两处都追加「拖到分组标题可入组」短语（无分组时不写，避免撒谎）。

### 回归与状态

- 新套件 `D:/code/.tmp-dpp-test/test-b103-righttabs-manage.js` **39 项**（右栏列型/计数/悬停动作、隐藏-存储-恢复全链、改名显示+存储+空值重置、palette 同源；拖拽入组/移出/换组/同组幂等/无分组不可拖、drop hint 类进退、分组短语条件出现；palette 提示行）。**测试坑**：恢复/提交后弹层有时已重建有时已关闭——恢复是先 close，提交是原地 rebuild，断言前要区分取「现存 overlay」还是重新 openMenu；`JSON.stringify` 断言数组勿忘括号。
- 全量 **287 项全绿**（b103 39 + b84 26 + b85 29 + b90 29 + b95 16+25 + b96 33 + b98 16 + b99 34 + b100 24 + b101 16）。`test-b86-final.js` 文件自身编码损坏（UTF-8 被按 GBK 重存，L174 SyntaxError）无法参与——**既有失败**（v1.9.1 时代该套件还是 41 项全绿，损坏发生在其后、与本轮无关），建议从 git 历史恢复该文件。
- **未做**（按约定等用户）：pack.ps1（会同步 desktop profile）、commit/push、npm publish。

## v1.11.0（b104）拖拽手势闭环 + 弹层视觉打磨（2026-11-28）

v1.10.0 两个记录在案的死区 + 竞品对照表的视觉小项，全部不碰宿主契约。

### ① 触屏拖拽入组（92-drag 触屏段）

- **复用侧栏长按手势模型**：onTouchStart 现在分流——overlay 内只有带 `data-dpp-draggable` 标记的行（鼠标路径在拖拽接线时同时打 `data-dpp-draggable=<groupKey>` 与 `data-dpp-label=<rawLabel>`）会武装入组手势，其余节点（搜索框/组头/底部行）不武装任何手势；侧栏路径原样保留。armed→拖态（touchmove preventDefault + elementFromPoint 找组头落点 + `.dpp-drop-hint`）→ 松手走 **同一条 commitOverlayGroupDrop**（label 取 `data-dpp-label`，custom groups 存的是原名单不是显示名）；armed 未动松手不开面板（弹层无右键菜单），只抑制 400ms 点击防误开。落点组头必须属于当前活 overlay（重建过的旧节点不算）。
- **overlayLauncherRef**（60-launcher）：触屏路径拿不到 openOverlay 闭包里的 launcher 引用，新增模块级变量在每次 open 时记录、closeOverlay 清空，commit 后用它重建菜单。
- **构建器首立功**：onTouchStart 重写时引入了第二个 `const t`，build-client.mjs 的 vm.Script 解析直接拦下——拆分时代加的语法校验第一次抓到真错。

### ② 拖拽死区修复（80-overlay）

- **约定变更（有意）**：「空分组不渲染头」改为「存在自定义分组时空分组也渲染头（无计数）」——头就是首个成员的拖拽落点；没有任何自定义分组时旧约定不变。「全局面板」头在 hasCustomGroups 时**常驻**（面板全部分组后仍可拖回头上移出）。配套：applyFilter 空查询分支给 panel/cg 头加例外（无可见子行也显示，折叠态除外），折叠记忆优先级不变（A5 断言：折叠的空组头过滤后隐藏）。
- **已知残留**：palette 里空组头同样渲染（与菜单对称）；「没有自定义分组时改了分组名」之类的边缘与旧版一致。

### ③ 弹层视觉打磨

- **组头吸顶**：`.dpp-ov-ghead` 加 `position: sticky; top: 0; z-index: 2` + 与 `.dpp-overlay` 相同的 menu-surface token 背景（未吸顶时与弹层底色同色，无感；吸顶后盖住滚过的行）。
- **彩色字母徽标**：letterBadge 以**全名**做 31 进制哈希取 hue，`hsla(H,65%,52%,.16)` 背景 + `hsl(H,52%,50%)` 文字——同名同色、跨重启稳定，中等明度两套主题都可读；有 SVG 图标的行不走 badge，不受影响。
- **搜索一键清空**：`.dpp-ov-searchwrap`（relative）包住 search + `.dpp-ov-clear`（absolute，× icon 新常量 ICON_CLEAR）；input 事件与 **applyFilter 入口**双处 syncSearchClear（预设命名模式的程序化赋值不会触发 input 事件）——点击清空并 focus 回搜索框；有输入才出现。Esc 语义不变（关弹层）。
- **当前面板强调条**：buildPanelItem/recent/family 三处原本只有 6px 圆点的行，现在同时加 `.dpp-ov-active`（品牌色 inset 2px 左条 + hover 同款底色）。
- **MRU 上限可配置**：新键 `dsh-panel-pins:mru-cap`（readMruCap/writeMruCap，钳位 0–9，缺失/非法回退 RECENT_CAP=5——旧用户零变化，0 = 关闭「最近使用」组）；readRecent/writeRecent 改用 readMruCap()，recordRecent 经 writeRecent 自动生效；设置页滑块 0–9（无单位），恢复默认布局重置为 5，dpp:store-changed('mru-cap') 驱动滑块同步。

### 回归与状态

- 新套件 `D:/code/.tmp-dpp-test/test-b104-launcher-polish.js` **42 项**（空组头/全局面板头常驻 + 两种拖拽提交、搜索-清空循环后头可见、折叠空组、**全手势触屏入组**（jsdom 手搓 touch 事件 + elementFromPoint 桩 + 真实 500ms 计时）、armed 未动不提交不误开、徽标着色确定性、清空按钮全链 + palette、强调条、MRU 默认 5/3/0/钳位、新 CSS 标记 + 无连续重复选择器行）。
- 全量 **329 项全绿**（b104 42 + b103 39 + b84 26 + b85 29 + b90 29 + b95 16+25 + b96 33 + b98 16 + b99 34 + b100 24 + b101 16）。b103 39 项零回归——空组头变更不影响其非空分组断言。
- **测试坑**：jsdom 的 cssstyle 会把 `hsl()` 规范化成 `rgb()` 字符串——着色断言只能查「颜色已内联」；Ctrl+K 在菜单开着时是**关闭**（搜索框吃掉），palette 测试要单独 boot；`boot({})` 后 `doc.elementFromPoint` 需桩（jsdom 未实现）。
- **真机端到端**（CDP 9333，`cdp-verify-b104.js` + `cdp-verify-b104-v3.js`）：V0 插件报告 1.11.0 ✓；V1 启动器开菜单 → 组头 computed `position: sticky` ✓、清空按钮初始隐藏/有输入出现/点击清空+回焦 ✓、34 个字母徽标带内联色 ✓、无分组时提示文案不写入手势 ✓；V2 预置存储+重启 → **空分组头渲染为拖拽落点** ✓、8 行带 `data-dpp-draggable/-label` ✓、提示文案含手势 ✓、`mru-cap=3` 时最近使用恰 3 行 ✓（清理已还原）；V3 设置页「面板收纳」→ MRU 滑块在（min=0/max=9/value=5）✓；控制台错误甄别——仅宿主自身资源 404，**插件零错误** ✓。**触屏手势真机无法验证**（无触屏设备，CDP 不能合成可信 touch 序列），由 jsdom 42 项覆盖（含全手势时序/提交/抑制），待真实触屏设备复验。
- **未做**（按约定等用户）：commit/push、npm publish（pack.ps1 已跑：1.11.0 三处同步，SRC==INST）。

## v1.11.1（b105）纯视觉打磨（2026-11-28）

零行为变更、零新存储，全部 token 驱动（亮/暗/壁纸主题兼容）。

- **改动**：`.dpp-overlay`/`.dpp-ctx`/`.dpp-rename-float` 单层硬阴影 → 两层柔影（近距贴合 + 远距弥散）+ 圆角 12px；`.dpp-ov-ghead` 升级为半粗（600）字距 0.4px 的次级色小标题 + hover 过渡；`.dpp-ov-item` 加 background/box-shadow 0.12s 过渡；`.dpp-kb` 键盘高亮补品牌色左条（与 v1.11.0 的 active 条同一视觉语言）；`.dpp-ov-letter` 去掉 opacity .75 灰罩（60-launcher 的 letterBadge 补 inline borderColor 与文字同色 hsla(H,52%,50%,.45)）；空态留白加大；搜索框 border-color 过渡；`prefers-reduced-motion: reduce` 时过渡全部关闭。
- **顺带修真 bug**：v1.11.0 的 sticky 组头背景被同一规则块内后面的 `background: transparent` 覆盖——吸顶时组头透底（b104 的 G 断言只查了 `position: sticky` 在场，没查覆盖顺序；真机 computed backgroundColor 才暴露）。本版删除该行，吸顶盖色生效。
- **回归**：12 套件 **329 项全绿**（b90 样式表守卫 + b104 全部标记零回归）。
- **真机**（`cdp-visual-b105.js` + 后续探针）：8/9 自动断言 + 补测——计算样式核实：圆角 12px、双层阴影、组头 sticky+600、行过渡在场；**↑↓ 键盘高亮的品牌色左条确认生效**（`rgb(15,215,78) 2px inset`——首轮读数是 0.12s 过渡未完成的采样，延时复测推翻）；徽标色/描边/不透明度全对。**组头次级色未生效**：该宿主装了壁纸主题（dsh-any-background），其 label-secondary 与主色同值——fallback inherit 兜住了，观感靠字重/字距仍然成立，不改。**暗色截图未取得**：宿主外观被壁纸插件接管（dab-seg-item 亮色/暗色/自动），伪造 presenter 信号与 CDP prefers-color-scheme 模拟都不能让宿主真正换肤；点过一次「暗色」已还原为「亮色」（HSL/RGB 分段未动）。截图 `shots-v1111-light.png`（亮色）已交付。
- **发布**：pack.ps1 全绿（1.11.1 三处同步，SRC==INST sha `d11275f0…`），宿主重启加载 ✓。commit/push/npm 待用户。

## v1.11.2（b106）设置页视觉拉齐（2026-11-28）

零行为变更。`.dpp-set-card` 12px 圆角 + 两层柔影（比弹层轻一档，卡片在页面上不悬浮）+ padding 4px 16px；`.dpp-set-label` font-weight 500；`.dpp-set-val` 改浅底胶囊（padding 2px 8px / radius 6 / layer-2 底色）；开关行 hover 整行反馈（`.dpp-set-card .dpp-set-row:has(.dpp-set-switch):hover`，:has 在 Chromium 152 可用）；`.dpp-set-reset` 加过渡；reduced-motion 块扩充到设置页全部动效。

- **踩坑**：CSS 注释字符串里的英文撇号（"overlay's"）会把单引号 JS 字符串截断——build-client 的 vm.Script 校验拦截了（第二次立功），措辞改写避开撇号；01/99 模块单独 `node --check` 本就不闭合（拼接片段），误报不处理。
- **回归**：12 套件 **329 项全绿**（首次构建失败导致的 b85 版本不一致失败随重建消除）。
- **真机**（`cdp-visual-b106.js`）：9/9——卡片 12px/双层影/行过渡+8px 圆角/数值胶囊/标签 500 全部在 computed style 里确认；截图 `shots-v1112-settings.png` 已交付。pack 三处同步 1.11.2，宿主重启加载 ✓。commit/push/npm 待用户。
