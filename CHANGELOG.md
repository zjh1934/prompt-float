# 更新日志

版本号遵循语义化版本；**每次出包升一个小版本**（patch +1），约定见
[project/版本与发布.md](project/版本与发布.md)。

## v0.1.5（2026-11-29）

**主页面底部做成真正的「悬浮窗开关」**

原实现里底部那颗是「隐藏悬浮球 / 显示悬浮球」**动作按钮**，不是开关：
文案只说下一步动作、看不出当前状态；无障碍没开启时被 `isEnabled = false` 灰掉；
点完没有任何反馈；开关状态与悬浮服务是否在运行完全不联动。本版把它升级成状态式开关，
并修掉开关链路里的一个真 bug。

1. **双态可见**：文案改成「悬浮窗：开 / 悬浮窗：关」，配 `isActivated` +
   `backgroundTintList` 双态着色（开=品牌蓝、关=灰），并给 `contentDescription`
   让无障碍朗读能读出「当前为开，点击关闭」。底部仍是原来三个按钮，没加新控件。
2. **不再被禁用**：开关记录的是用户意图，唯一真相是 `SharedPreferences`。
   无障碍没开时也能先设置，服务 `onServiceConnected()` 连上后读一次 prefs 自动生效。
   点击时按「无障碍未开 / 服务未连上 / 已开启 / 已隐藏」四种情况给对应 Toast，
   不再出现「点了没反应」。
3. **即时生效链路不变**：仍走 `PasteAccessibilityService.instance?.refreshFromSettings()`
   → `collapsePanelNow()` 收面板与气泡 → `showBall()` / `removeBall()`。
4. **修复：关掉再开，球会丢位置**（本轮读代码发现）。`removeBall()` 现在先把贴边后的
   `x/y` 存进 prefs，`showBall()` 读回并夹在当前屏幕范围内；服务被系统回收后重连也能
   回到原处，横竖屏切换后不会跑到屏幕外。

**刻意不做**：不往展开的面板里加 ✕ / 任何按钮。v0.1.3 起「面板零装饰、只有两级、
点框外收起」是定案，本版只动主页面开关；关掉悬浮窗后回主页面再开即可。

**工程**
- `versionCode` 5 → 6，`versionName` 0.1.4 → 0.1.5；包名与固定签名不变 →
  **v0.1.4 可直接覆盖装，提示词与无障碍授权都保留**
- 文案全部进 `res/values/strings.xml`；零第三方依赖、Manifest 仍零 `uses-permission`
- `docs/preview/ui_review_v6.png`：开关双态的主页面预览
- `project/需求与决策.md` 补本轮判断记录；`project/版本与发布.md` 补发布记录

**验证**
- 沙盒静态自检 + 反向验证（注入违规必 FAIL、恢复必 OK），详见交付报告
- 真编译由 CI 完成（沙盒无 Android SDK / javac），结果详见交付报告

## v0.1.4（2026-11-25）

**按真机反馈重设计：纠正上一版三处自作聪明**

1. **「点框内空白收起」→ 改回「点框外任意处收起」**（通用范式）。
   上一版声称「点框外收起会吃掉点输入框那一下」，**这个判断是错的**：
   `FLAG_NOT_TOUCH_MODAL` 让窗口外触摸穿透给下层，
   `FLAG_WATCH_OUTSIDE_TOUCH` 只让本窗口收到一次 `ACTION_OUTSIDE` 通知、**不消费手势**
   （Android `WindowManager.LayoutParams` 官方文档语义）。现在显式加这两个 flag，
   输入框/键盘照常响应。
   - 如实说明代价：点输入框本身也算「框外」，面板会收起；但插入在点 chip 时同步完成，正常流程不受影响。
2. **「宽度按内容自适应」→ 改回「固定一整排」**（屏宽-32dp）。
   单条 chip 时上一版框被占满，而收起又要求点框内空白 —— 自相矛盾、根本没地方点。
   现在与词条数量无关，一条也占完整一排。
3. **「长按 → 框变大成全文态」→ 改成「两级 + 临时气泡」**。
   上一版把预览做成了视觉上的第三级，过度设计。现在层级只有 **球 → 一整排标签**；
   长按 chip 在标签行**上方弹一个独立气泡**显示全文，主框尺寸与内容一动不动。
   - 气泡是独立 `TYPE_ACCESSIBILITY_OVERLAY` 窗口，带小三角指向被长按的 chip，
     `ScrollView` 有界高度可滚长文；松手后保留（看得完），点气泡 / 点框外 / 点 chip / 收起时消失。
   - 气泡不设 `WATCH_OUTSIDE_TOUCH`，避免上层窗口抢走主框的 `ACTION_OUTSIDE`；
     气泡自身可点，双层窗口下的交互仍然确定。

**主动修的边界问题**
- 展开动画未结束就点框外：直接落地，不叠加两段 morph 动画。
- `collapsePanel()` 统一先收气泡，避免主框缩回后气泡孤零零留在屏幕上。
- 三角横向按 `chip.getLocationOnScreen()` 对准 chip 中心，并 clamp 在气泡内。

**保留**：220/180ms morph、零文字装饰、无 ✕、固定签名、MD 开发者日志。

**日志**
- 新增 `PANEL outside-tap → 收起`、`bubble show`（含 above/高度/长度）、`bubble dismiss`、
  `bubble-tap`、`collapse(reason=…)` 的 reason 增加 `outside-tap` / `bubble-tap`。

**工程**
- `versionCode` 4 → 5，`versionName` 0.1.3 → 0.1.4；签名与包名不变 → **v0.1.3 可直接覆盖装**
- 新增 `res/layout/overlay_bubble.xml`；`overlay_panel.xml` 去掉预览态控件
- `docs/preview/ui_review_v5.png` 四态预览；`CREDITS.md` 补气泡上游参考

## v0.1.3（2026-11-25）

**球 ↔ 框重做（真机截图反馈，按设计判断改过三处）**

- **球长大成框，不再球框并存**：同一个 `FrameLayout` 容器用 `ValueAnimator` 逐帧插值
  宽 / 高 / 位置 / `GradientDrawable` 圆角，球文字淡出、chips 淡入；展开时球 View 立刻
  `INVISIBLE`，收起反向缩回球。
- **时长 220ms（收起 180ms）**，不是用户提的「1 秒左右」——瞬时操作拖到 1 秒只会觉得卡。
- **删掉全部装饰**：标题「预设提示词」、蓝色竖条、`收起 ✕`、底部「点一条即插入 · 左右滑动看更多」。
  面板里只剩一排 chip。「可横滑」改由 `requiresFadingEdge` 右侧渐隐 + 被裁半颗的 chip 暗示。
- **✕ 删了但补上收起方式**：点框内任意空白处缩回球、点某条即插入并收起。
  **刻意不做「点框外收起」** —— 那需要全屏触摸层 / `FLAG_WATCH_OUTSIDE_TOUCH`，会吃掉用户
  点输入框的那一下，跟「不跟输入法抢」冲突。浮窗现在显式加 `FLAG_NOT_TOUCH_MODAL`，
  框外触摸穿透给输入框与键盘。
- **长按 chip → 就地预览全文**（不是弹窗）：同一个框长大成可上下滚动的预览态，
  点全文即插入、点空白即收起。弹窗要抢焦点或额外权限，跟核心冲突，故不采纳。
  `ScrollView` 给有界高度，长提示词在框内滚动而不是把框撑满屏。
- **宽度按内容自适应**：用 `Paint.measureText` 估算 chips 总宽，一条时是刚好的小框，
  多条才变宽，clamp 到屏宽-32dp；不再固定满屏宽留一大片空白。
- **主动发现并修**：主页面顶部和底部各有一个 `⋯`，删掉顶部，工具菜单统一走底部一个入口。
- `computePanelY()` 改用实际目标高度（含预览态），不再写死 150dp。
- 动画回调加身份判断，防止 `ValueAnimator.cancel()` 触发旧 `onEnd` 导致重复移除 / 递归。

**日志**
- 新增 `PANEL morph expand` / `morph collapse(reason=…)` / `preview open` / `长按第 N 条` 埋点，
  reason 含 `chip-tap` / `tap-blank` / `preview-tap` / `settings-refresh`，贴日志可验证交互路径。

**工程**
- `versionCode` 3 → 4，`versionName` 0.1.2 → 0.1.3；签名与包名不变 → **v0.1.2 可直接覆盖装**
- 删除不再引用的 `bg_ball_active.xml`；`docs/preview/ui_review_v4.png` 四态预览

## v0.1.2（2026-11-25）

**安装包命名（用户反馈：下载器里 `app-debug.apk` 太多，分不清谁是谁）**
- 命名规则改为 **软件名 + v版本号 + `.apk`** → `Citie-v0.1.2.apk`
- ⚠️ 实测：先试了 `词贴-v0.1.2.apk`，**GitHub Release 的 asset 文件名不支持中文**，
  上传时非 ASCII 前缀被吞、只剩 `-v0.1.2.apk`。故文件名用「词贴」的拉丁写法 `Citie`，
  中文名放 asset 的 `label`（页面显示「词贴 v0.1.2 安装包」，label 实测支持中文）
- CI 从 `versionName` 动态拼名；`upload-artifact` 与 Release 资产同步；发布后自动补中文 label
- v0.1.1 的 `citie.apk` 也重命名为 `Citie-v0.1.1.apk`，feed 里最近两版命名统一
- 约定写进 `project/版本与发布.md`，以后每版自动带上版本号

**订阅地址纠正（之前给错了）**
- 用户截图是「新建订阅 / RSS 2.0 · Atom · JSON Feed」输入框 → 该填
  `https://github.com/zjh1934/prompt-float/releases.atom`
- 上一轮给的**仓库地址**只对 Obtainium 这类自动抓包工具成立，对 feed 订阅框是错的
- 如实说明边界：GitHub 原生 `releases.atom` 只有版本通知、**不带 APK 附件**（无 `<enclosure>`），
  订阅后仍需自己去 Releases 下包；若工具需要从 feed 直接解析安装包，需另做带 enclosure 的 feed
- Release 说明里内置两类订阅地址，方便直接复制

**工程**
- `versionCode` 2 → 3，`versionName` 0.1.1 → 0.1.2
- 无功能代码改动，签名与包名不变 → **v0.1.1 可直接覆盖装 v0.1.2**

## v0.1.1（2026-11-25）

**修核心 bug**
- **「点悬浮球展开、面板立马自动收起」已修**。根因：自己 `addView()` 添加
  `TYPE_ACCESSIBILITY_OVERLAY` 面板时系统会派发 `TYPE_WINDOW_STATE_CHANGED`，
  旧逻辑收到就 `collapsePanel()`，把刚展开的面板自己收掉了；键盘弹出同样会误收。
  现在**彻底不用无障碍事件收起面板**，收起只发生在用户明确操作（收起 ✕ / 点提示词 / 再点球 /
  服务销毁 / 设置刷新）。事件订阅收窄到 window/focus 两类。

**新增：一键导出开发者日志（MD）**
- 主页面底部「导出日志」：生成 Markdown → 写私有文件 → 复制剪贴板 → 打开分享，可直接贴给维护者
- 内容含环境快照（版本/包名/机型/API/无障碍状态/悬浮服务实例）、错误汇总、完整事件时间线、
  隐私说明、复现步骤占位
- 埋点覆盖 `APP / SERVICE / A11Y / BALL / PANEL / INSERT / UI / DATA`；
  `collapse(reason=…)`、`paste=…`、`setText=…` 都带上了，贴一份日志就能定位
- 右上角 `⋯` 可清空日志（先留快照再清）、另存 `.md`（系统文件选择器）
- **隐私红线**：不记提示词正文、输入框文本、剪贴板内容、窗口文字，只记事件/布尔值/数量/长度

**界面：砍掉冗余**
- 删除品牌头、LOGO、副标题、版本标签、用法长句、状态解释行、底部提示
- 现在只有：一行状态（圆点 + 文字 + 按钮）、提示词列表、底部三个动作
- 文案全改短词；LOGO 只用于桌面图标，不在页面里重复展示

**固定包名与签名（免卸载重装）**
- 包名 `com.yuanbao.promptfloat` 永久固定，**没改**（改了反而更得卸载）
- 真正让覆盖安装失败的是 CI 每次随机生成 debug 签名 → 现在把一把**公开的开发签名**
  `app/debug.keystore` 入库，debug / release 构建共用
- ⚠️ **一次性代价**：v0.1.0 是旧随机签名包且密钥已随 runner 销毁，
  `v0.1.0 → v0.1.1` 仍需卸载一次；**从 v0.1.1 起往后永久免卸载**
- CI 增加签名 SHA-256 校验打印

**工程**
- 新增 `project/` 目录：项目管理文件与 `app/` 源码分目录、同仓库
  （需求与决策 / 版本与发布 / 开发者日志说明 / 待办与已知限制）
- `versionCode` 1 → 2，`versionName` 0.1.0 → 0.1.1
- CI 不再硬编码 `v0.1.0`，改为从 `versionName` 读版本生成 tag
- APK 文件名固定 `citie.apk`，保证下载工具订阅稳定

## v0.1.0（2026-11-25）

首个开源版本。

**核心**
- 悬浮球（可拖拽、松手贴边、不会停在键盘区），点一下展开成横向提示词面板
- 不替换系统输入法，浮窗全程 `FLAG_NOT_FOCUSABLE`
- 通过 `AccessibilityService.findFocus(FOCUS_INPUT)` 定位当前输入框
- 三级插入兜底：`ACTION_PASTE` → `ACTION_SET_TEXT`（按选区拼接，不覆盖草稿）→ 剪贴板
- 球在屏幕下半部时，面板自动翻到球上方
- 球展开时变深蓝激活态

**主页面**
- 状态卡、提示词增删改、上下排序、JSON 导入导出、空状态引导

**工程**
- MIT 协议，零第三方依赖，零 `uses-permission`
- GitHub Actions 编译 + 自动发 Release 挂 APK
- `CREDITS.md` 写清自写部分与上游参考链接

**已知限制**
- 需要用户手动开启一次无障碍服务
- 密码框 / Flutter / 部分自绘输入框可能拒绝自动插入，已兜底到剪贴板
- 未做真机兼容性矩阵
