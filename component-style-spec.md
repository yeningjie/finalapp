# 校园学习助手 · 全局组件样式参数说明

> 配套原型：`campus-study-assistant.html`  
> 视觉基准：Flutter Material 3 默认规范（`useMaterial3: true`）  
> 画布：固定 375 × 812 px，不做响应式缩放；所有尺寸使用固定像素  
> 说明：Apple Design Library 仅作为外部参考，颜色与组件参数均以 Material 3 为准

---

## 1. 交付范围

| 页面 | 路由标识 | 主要内容 |
|---|---|---|
| 1 今日 | `today` | 日期时间、寄语、当日课程、当日待办、底部三栏 |
| 2 课程详情 | `course` | 课程信息、调课状态、事件标签、相关事项 |
| 3 记事 | `notes` | 标签栏、便签列表、新建/编辑/删除 |
| 4 添加课表 | `timetables` | 图片导入入口、我的课表列表、点击切换 |
| 5 新建事项 | `newtodo` | 事项内容、提醒时间、备注 |
| 6 导入课表 | `import` | 选图/示例、识别中、7 天预览、命名并导入 |
| 7 查课 | `query` | 月历、有课圆点、日期摘要、跳转当天 |

辅助浮层：课程操作菜单、调课面板、便签编辑面板、添加寄语对话框、确认对话框、新建标签对话框、SnackBar。

---

## 2. 设计 Token

### 2.1 颜色

| Token | 值 | 用途 |
|---|---|---|
| `primary` | `#6750A4` | 主按钮、选中日期、强调图标 |
| `onPrimary` | `#FFFFFF` | 主色上的文字/图标 |
| `primaryContainer` | `#EADDFF` | 头部装饰、强调容器 |
| `onPrimaryContainer` | `#21005D` | 强调容器上的文字 |
| `secondary` | `#625B71` | 次级操作 |
| `secondaryContainer` | `#E8DEF8` | 次级容器、计数徽标 |
| `onSecondaryContainer` | `#1D192B` | 次级容器文字 |
| `tertiary` | `#7D5260` | 时间、辅助信息 |
| `tertiaryContainer` | `#FFD8E4` | 记事入口图标底 |
| `error` | `#B3261E` | 删除、停课 |
| `errorContainer` | `#F9DEDC` | 删除按钮底色 |
| `surface` | `#FEF7FF` | 页面背景 |
| `onSurface` | `#1D1B20` | 主文字 |
| `onSurfaceVariant` | `#49454F` | 次要文字 |
| `surfaceContainerLowest` | `#FFFFFF` | 卡片 |
| `surfaceContainerLow` | `#F7F2FA` | 面板/空状态 |
| `surfaceContainer` | `#F3EDF7` | 底部栏、预览底 |
| `surfaceContainerHigh` | `#ECE6F0` | 对话框 |
| `outline` | `#79747E` | 输入框、描边 |
| `outlineVariant` | `#CAC4D0` | 分隔线、弱描边 |
| `inverseSurface` | `#322F35` | SnackBar |

页面背景使用固定渐变：`linear-gradient(160deg, #E9E1F8 0%, #F8F1F6 44%, #FFE9DC 100%)`；这只是预览壳，Flutter App 内使用 `surface`。

### 2.2 课程色板

同一门课程使用同一种颜色；同一课程在不同星期出现时复用同一组 token。课程卡片同时使用 `bg / border / ink / accent / soft` 五个值。

| 课程 | tone | bg | border | ink | accent | soft |
|---|---|---|---|---|---|---|
| 马克思主义基本原理 | `amber` | `#FFF4D6` | `#F0CC7A` | `#5C4100` | `#D99A00` | `#FFE9B0` |
| 概率论与数理统计A | `lavender` | `#EEE8FF` | `#B9A6EA` | `#3E2B78` | `#7B5CC7` | `#DDD2FA` |
| 移动应用软件开发实训 | `coral` | `#FFE5E0` | `#F2A79B` | `#7A2E24` | `#D95F4C` | `#FFD2C9` |
| 大数据基础 | `orange` | `#FFEBD8` | `#F3BC85` | `#6E3A08` | `#D97F2B` | `#FFDCB8` |
| 离散数学 | `rose` | `#FFE4EE` | `#EDA3C1` | `#742A48` | `#CE5F92` | `#FFD0E1` |
| 大学英语读写（3） | `cyan` | `#DFF6F8` | `#8CD3DB` | `#14505A` | `#2D97A3` | `#C7EEF2` |
| 体育（3） | `green` | `#E2F7E6` | `#95D49F` | `#245B2C` | `#3E9B4D` | `#C9EFCF` |
| 数字电路 | `blue` | `#E3EEFF` | `#9FC0EE` | `#1D3F73` | `#3F74C9` | `#CFE0FA` |
| 数字电路实验 | `indigo` | `#E9E9FF` | `#A8A9EE` | `#2E2F77` | `#5558C2` | `#D9D9FB` |
| 数据结构实验 | `teal` | `#E0F5EF` | `#8FD2BF` | `#184F41` | `#2A937A` | `#C7EDE3` |
| 数据结构 | `violet` | `#F1E7FF` | `#C6A6E8` | `#4A2A70` | `#7F52B8` | `#E4D3FA` |
| 形势与政策（3） | `sand` | `#F6E9E2` | `#D2AC97` | `#5E3427` | `#9E6A52` | `#EED8CD` |
| 国家安全教育 | `olive` | `#EEF5DC` | `#BCD48A` | `#3E4A1B` | `#7E9A32` | `#DFEBBE` |
| 改革开放史 | `slate` | `#E8EFF3` | `#AFC4CF` | `#2F4652` | `#5E8195` | `#D5E3EA` |
| 大学生劳动教育理论与实践 | `honey` | `#FFF1D9` | `#EDC98F` | `#5C3D0A` | `#C98A2E` | `#FFE4BC` |
| 软件开发综合实践 | `sky` | `#E3F2FB` | `#9CCBE8` | `#17475F` | `#3D8DB8` | `#CFE9F6` |
| 大学生心理健康教育实践 | `apricot` | `#FFEBDF` | `#F0B48F` | `#6E3517` | `#D97A3C` | `#FFDCC5` |

已调课 / 已停课统一降饱和为：`bg #F4F1F7`、`border #D8D2DF`、`ink #625D6B`、`accent #8C8794`、`soft #E8E3EC`。

### 2.3 字体

字体栈：`Roboto` → `Noto Sans SC` → `PingFang SC` → `Microsoft YaHei` → `system-ui`。

| 语义 | 字号 / 行高 | 字重 | 用途 |
|---|---|---|---|
| Display / 星期 | 28 / 30.8 | 800 | 首页“星期四” |
| Headline / 时间 | 21 / 21 | 700 | 首页时间胶囊 |
| TitleLarge | 20 / 27 | 600 | 对话框标题、详情课程名 |
| TitleMedium | 16 / 22.4 | 600 | 区块标题、AppBar 标题 |
| TitleSmall | 13.5 / 18.2 | 700 | 课程标题 |
| BodyLarge | 14 / 22 | 400 | 表单、按钮 |
| BodyMedium | 13 / 18.8 | 400 | 待办标题、对话框正文 |
| BodySmall | 11.5 / 17 | 400 | 说明、便签正文 |
| LabelLarge | 14 / 20 | 600 | 主按钮 |
| LabelMedium | 10.5 / 14.7 | 600 | 徽标、计数、元信息 |
| LabelSmall | 9.5 / 13.3 | 600 | 课程状态徽标、预览标签 |

中文标题增加 `letter-spacing: 0.1–0.5px`；时间数字使用 `font-variant-numeric: tabular-nums`。

### 2.4 形状、间距、高度

| Token | 值 |
|---|---|
| 圆角 XS / S / M / L / XL / 2XL | 4 / 8 / 12 / 16 / 24 / 28 px |
| 胶囊 | 999 px |
| 间距序列 | 4 / 8 / 12 / 16 / 24 / 32 px |
| 页面左右内边距 | 16 px |
| 状态栏高度 | 44 px |
| AppBar 高度 | 56 px |
| 底部动作栏 | 84 px（含 18 px 安全区） |
| 主按钮高度 | 40 px |
| 输入框高度 | 52 px |
| 底部面板圆角 | 顶部 28 px |
| 对话框圆角 | 28 px |
| 卡片圆角 | 16 px（课程卡、便签卡、课表卡） |
| 头部卡片圆角 | 24 px |
| Home Indicator | 124 × 4 px，距底 6 px |

### 2.5 阴影与动效

| 层级 | 值 |
|---|---|
| 卡片 e1 | `0 1px 2px rgba(29,27,32,.08), 0 1px 3px 1px rgba(29,27,32,.04)` |
| 浮起 e2 | `0 1px 2px rgba(29,27,32,.10), 0 2px 6px 2px rgba(29,27,32,.06)` |
| 对话框 e3 | `0 4px 8px 3px rgba(29,27,32,.08), 0 1px 3px rgba(29,27,32,.10)` |
| 头部卡片 | `0 6px 20px rgba(103,80,164,.14)` |
| 底部面板 | `0 -10px 36px rgba(29,27,32,.20)` |

动效：页面进入 220ms；卡片入场 260ms，逐张延迟 35ms；底部面板 260ms；对话框 200ms；寄语切换 160ms；按下缩放 0.92–0.98。曲线统一使用 `cubic-bezier(.2,0,0,1)` 或 `ease`。

---

## 3. 组件参数

### 3.1 状态栏 StatusBar

- 高度 44，左右内边距 20，背景 `surface`。
- 时间 12.5 / 600；右侧信号、5G、电池均为深色。
- Flutter：`SafeArea` + 系统状态栏；原型里为静态模拟。

### 3.2 首页头部 HeroHeader

- 外层左右内边距 12，顶部 6。
- 卡片：圆角 24，内边距 `14 16 12`，渐变 `135deg #E9DEFF 0% → #F7ECFF 52% → #FFE6D8 100%`，阴影 `0 6px 20px rgba(103,80,164,.14)`，右上角 130 px 白色径向光斑。
- 第一行：星期 28/800 `#2A1B4A`；时间胶囊 21/700，内边距 `6 12`，白底 68% 透明度，圆角 999，1 px 描边 `rgba(103,80,164,.16)`。
- 第二行：日期 12.5 `#5B4A78`；“今天”胶囊 10/700，主色底白字，内边距 `2 8`；非今日时替换为“返回今天”按钮（10.5/600，`4 10`，主色底）。
- 第三行：左侧“第 13 周 · 课表名”10.5，课表名 700 且超长省略；右侧 30 × 30 圆形前后日按钮，白底 72%，内阴影描边。
- Flutter：`Container(decoration: BoxDecoration(gradient, borderRadius, boxShadow))` + `Column/Row`；日期切换用 `PageView` 或 `GestureDetector` 的左右滑动。

### 3.3 寄语条 QuoteBar

- 高 48（最小），圆角 16，内边距 `8 8 8 10`，白到浅粉渐变，1 px `rgba(103,80,164,.14)` 描边，e1 阴影。
- 引号圆形 26 × 26，`primaryContainer` 底，主色引号 21 px。
- 文本 12 / 1.5，颜色 `#3F2E66`，**单行**：`maxLines: 1`、`overflow: ellipsis`、`softWrap: false`。
- 添加入口 30 × 30 圆形，主色底白字，阴影 `0 3px 8px rgba(103,80,164,.30)`。
- 轮播：每 5 秒切换，切换时透明度 0 + 下移 4 px，160ms；用户新增后立即显示新句。
- 字符限制：20 个字符（含标点）；输入框实时截断并显示 `n/20`。
- Flutter：`Timer.periodic(const Duration(seconds: 5))` + `AnimatedSwitcher`；文本 `Text(maxLines: 1, overflow: TextOverflow.ellipsis)`；限制用 `LengthLimitingTextInputFormatter(20)`。

### 3.4 区块标题 SectionHeader

- 标题 16/600；右侧计数胶囊 10.5/600，`secondaryContainer` 底，内边距 `2 8`，圆角 999。
- 右侧添加按钮 32 × 32 圆形，`primaryContainer` 底，图标 19 px，按下缩放 0.92。
- 区块间距：标题下 10，区块之间 20。

### 3.5 课程卡片 CourseCard

- 网格：`46px | 1fr`，列间距 10，内边距 10，圆角 16，1 px 课程色描边，阴影 `0 2px 7px rgba(62,43,107,.07)`。
- 背景 = 课程 `bg`；时间块 46 宽，圆角 12，背景 `soft`，上下内边距 7，时间 12/800，结束时间 9.5，颜色 `ink`。
- 标题 13.5/700 `ink`，单行省略；右上“⋯”按钮 26 × 24 圆形，白底 55%。
- 第二行：节次 + 周次 10.5，`ink` 78% 不透明度，单行省略。
- 第三行：地点图标 11 px + 地点 + `·` + 教师，10 px，`ink` 72%，单行省略。
- 状态徽标：9.5/600，内边距 `2 7`，圆角 999，白底 72%，课程色描边。
- 已调课/已停课：替换为灰色 token，去阴影；停课标题加删除线。
- 调课安排卡片：描边 1.5 px，阴影略强。
- 点击：普通卡进入详情；已调课卡弹出取消调课确认；已停课卡弹出恢复确认；“⋯”打开操作面板。
- Flutter：`Card`/`InkWell`/`Container` + `Row`；操作菜单用 `showModalBottomSheet`；课程色建议封装 `CourseTone` 常量或 `ThemeExtension`。

### 3.6 待办 TodoList

- 容器：白底，圆角 16，内边距 `2 14`，e1 阴影。
- 单项：上下 12，底部分隔线 1 px `surfaceContainerHigh`；最后一项无分隔线。
- 复选框：19 × 19，2 px `outline` 描边，圆角 3；选中背景/描边变主色，白色对勾。
- 标题 13/1.45；时间行 10.5，`tertiary`，带 11 px 时钟图标。
- 完成态：标题删除线，整体透明度 0.55–0.65。
- Flutter：`CheckboxListTile` 或 `Checkbox` + `ListTile`；`Checkbox(shape: RoundedRectangleBorder(borderRadius: 3), materialTapTargetSize: shrinkWrap)`。

### 3.7 底部动作栏 BottomActionBar

- 高 84（含底部 18 安全区），三列等宽，背景 `surfaceContainer` 94% + 18 px 模糊，顶部 1 px 分隔线。
- 每项：图标胶囊 48 × 30，圆角 999；图标 21 px；标签 10.5/600。
- 三个入口的图标底色分别为：查课 `primaryContainer`、记事 `tertiaryContainer`、添加课表 `secondaryContainer`。
- 说明：这是“动作入口”而不是常驻 Tab，因此没有持久选中态。
- Flutter：`BottomAppBar` + `Row(children: [Expanded(InkWell(...))])`；或 `NavigationBar`（但需接受选中态语义）。

### 3.8 AppBar

- 高 56，左右内边距 8，背景 `surface`，底部 1 px `rgba(121,116,126,.08)` 分隔线。
- 标题 16/600 居中；左侧 40 × 40 圆形返回按钮，图标 22 px；右侧占位 48。
- Flutter：`AppBar(centerTitle: true, elevation: 0, scrolledUnderElevation: 0)`。

### 3.9 课程详情

- 状态条：圆角 12，内边距 `10 12`，11/1.6；警告 `#FFF4D6/#5C4100`，错误 `#FFE5E0/#7A2E24`，信息 `primaryContainer`，左侧 4 px 色条。
- 头图：圆角 24，内边距 16，`linear-gradient(135deg, tone.bg, #FFFFFF 90%)`，1 px `tone.border`，阴影 `0 4px 16px rgba(62,43,107,.08)`。
- 课程代码胶囊：10/700，白底 72%，`tone.ink`；课程名 20/600 `tone.ink`；类型 11.5，`tone.ink` 72%。
- 信息卡：白底圆角 16，左右内边距 14，e1；每行上下 11，分隔线 1 px；标签宽 66，11 px 次要色；值 12.5。
- 事件标签：内边距 `4 10`，圆角 8，10.5/600，使用课程色调容器。
- 相关事项：白底圆角 16，每行 11 px，圆点 7 px `tertiary`，日期右对齐 10.5。

### 3.10 记事

- 标签栏：背景 `surface`，内边距 `9 12`，底部 1 px 分隔线；横向滚动，间距 6。
- 标签 Chip：内边距 `6 10`，圆角 8，字号 11.5，1 px `outlineVariant`；带 6 px 色点。
- 选中 Chip：使用标签色调 `bg/border/ink`，字重 700。
- 便签卡：白底，圆角 16，左侧 4 px 标签色条，内边距 `12 14`，e1 阴影，间距 10。
- 标题 13.5/1.4 600；正文 11.5，最多两行；更新时间 10，72% 不透明度。
- 删除按钮 28 × 28 圆形，`errorContainer` 底，`error` 图标 15 px。
- 新建便签按钮：高 40，胶囊，`secondaryContainer` 底。
- 标签色顺序：lavender → orange → rose → cyan → green → orange。

### 3.11 添加课表 / 我的课表

- 导入头图：圆角 24，内边距 14，渐变同首页，阴影 `0 6px 20px rgba(103,80,164,.14)`；左侧 56 × 72 课表缩略图，圆角 8，`object-fit: cover; object-position: top`。
- 标题 15/1.35 600 `#2A1B4A`；说明 10.5 `#5B4A78`；按钮高 36。
- 课表卡：白底，圆角 16，1.5 px `outlineVariant`，内边距 10，间距 9，e1。
- 当前课表：1.5 px 主色描边，背景 `linear-gradient(135deg, rgba(234,221,255,.55), #FFFFFF 70%)`。
- 缩略图 48 × 62，圆角 8；标题 13.5/700；元信息 10.5；来源胶囊 9.5。
- 当前标记：24 × 24 主色圆形 + 白色对勾；非当前显示 18 px“›”。
- 点击课表：切换 `current` → 重新渲染首页 → 自动回到首页并 SnackBar 提示。

### 3.12 导入课表

- 上传区：最小高 172，1.5 px 虚线 `outline`，圆角 16，背景 `surfaceContainerLow`；居中 56 × 56 圆形图标（`primaryContainer`）。
- 主标题 13/600；副标题 10.5 次要色。
- 预览图：最大高 230，圆角 12，1 px 描边，白底，`object-fit: contain`。
- 识别中：`secondaryContainer` 底，圆角 12，内边距 12；18 × 18 旋转指示器。
- 结果摘要：9.5/600 胶囊，`surfaceContainer` 底，1 px 描边，间距 5。
- 7 天预览：7 等分列，间距 3，外层 `surfaceContainerLow` 圆角 16 内边距 7；列白底圆角 8，表头 8.5/700，课程块 7.5/700 + 6.5 节次，使用课程色调；空课 7.5 次要色。
- 课表名称：输入框高 52，圆角 4，1 px `outline`；聚焦 2 px 主色。
- 确认导入：主按钮，高 40，胶囊；导入后进入“我的课表”，新表为当前。

### 3.13 查课日历

- 月份标题 15/600；左右 40 × 40 圆形按钮。
- 星期行 10 px 次要色，底部间距 6。
- 网格 7 列，间距 4；单元格 42 × 42 圆形，12 px。
- 今日：1.5 px 主色内描边 + 主色文字；选中：主色实心 + 白字；有课：数字下方 4 px 圆点（`tertiary`，选中时白色）。
- 日期摘要：`primaryContainer` 到 `#F3E8FF` 渐变，圆角 16，内边距 14；日期 14/600，星期/周次 10，课程列表 11/1.65。
- 主按钮“查看当天课程”；次按钮“回到今天”。
- Flutter：可用 `CalendarDatePicker` 定制主题，或自绘 `GridView`；注意固定 375 宽下保持 42 px 单元格。

### 3.14 表单与按钮

- 文本字段：高 52，圆角 4，1 px `outline`，内边距 14；聚焦 2 px `primary`，内边距 13 以保持内容不跳动。
- 多行：最小高 112，内边距 14，行高 1.6。
- 标签：11/600，次要色，位于输入框上方（原型采用外置标签，转 Flutter 时可改为 `OutlineInputBorder` + `floatingLabelBehavior: auto`）。
- 主按钮：高 40，胶囊，主色底白字，14/600，水平内边距 20，e1 阴影；按下变 `#574285`。
- tonal 按钮：`secondaryContainer` 底，`onSecondaryContainer` 字。
- 描边按钮：1 px `outline`，主色字。
- 文本按钮：无边框，主色字，高 40，水平内边距 12。
- 禁用：透明度 0.38。

### 3.15 底部面板、对话框、SnackBar

- 底部面板：顶部圆角 28，背景 `surfaceContainerLow`，内边距 `8 20 30`，阴影 `0 -10px 36px rgba(29,27,32,.20)`，拖拽条 32 × 4（`outlineVariant`）。
- 菜单项：上下 9，图标圆 42 × 42（primary/secondary/error container），标题 14.5，右侧“›”17 px。
- 调课面板：字段间距 14；日期、节次、地点、教师；确认按钮主色；取消描边。
- 对话框：左右 22，圆角 28，背景 `surfaceContainerHigh`，内边距 24，e3 阴影；标题 20/600，正文 13/1.6；按钮右对齐文本按钮。
- 寄语对话框：输入框高 52，圆角 4；下方 `n/20` 计数 10 px，主色数字。
- SnackBar：反色背景 `#322F35`，白字 12，圆角 8，内边距 `11 16`，距底 100，最大宽 320；显示 2.4s。

### 3.16 空状态

- 背景 `surfaceContainerLow`，圆角 16，内边距 `24 16`，居中。
- 44 × 44 圆形图标底 `primaryContainer`，主色图标；正文 11.5，行高 1.7。

---

## 4. 数据与状态

### 4.1 课程 Course

```dart
class Course {
  final String id;
  final String name;
  final String code;       // 如 [40]
  final String shortName;  // 课表预览用
  final String teacher;
  final String location;
  final int weekday;       // 1-7
  final List<int> periods; // 起止节次，如 [3,4]
  final List<int> weeks;   // 起止周，如 [3,16]
  final String? parity;    // odd / even / null
  final String tone;       // amber / lavender / ...
}
```

### 4.2 课表 Timetable

```dart
class Timetable {
  final String id;
  String name;
  String meta;
  String source;   // 已保存 / 图片导入
  bool current;
  String? image;   // 本地路径 / base64 / 网络地址
  String school;   // 学校名称
  String termStart; // 第 1 周周一，yyyy-MM-dd，必须是周一
  List<Course> courses;
}
```

- 初始只有一张“2026 秋季学期”，由用户提供的课表整理而来。
- 导入成功后新增一张课表，并设为当前。
- 点击任意课表：`current = true` → 首页、查课日历、识别预览全部读取当前课表。
- 课程色由 `tone` 决定；同名课程必须使用同一 `tone`。

### 4.3 调课 / 停课状态

```dart
// key: timetableId + "|" + courseId + "@" + yyyy-MM-dd
Map<String, Override> overrides;
List<MovedCourse> movedIn;

class Override {
  final String type;    // moved / cancelled
  final MoveTarget? to; // 调课目标：date、periods、location、teacher
}

class MovedCourse {
  final String id;
  final String sourceKey;
  final String sourceDate;
  final String ttId;
  final String date;
  final List<int> periods;
  final String location;
  final String teacher;
  final String tone;
}
```

- 调课：源日期写入 `moved`，目标日期追加 `movedIn`，界面自动跳到目标日期。
- 已调课卡片点击 → 删除 `override` 与对应 `movedIn` → 回到源日期。
- 停课：源日期写入 `cancelled`，卡片变灰；再次点击删除 `override` 恢复。
- 键中包含课表 id，切换课表不会串状态。

### 4.4 寄语

- 默认 9 句（励志 + 婉约词），每句 ≤ 20 字符。
- 每 5 秒轮换；新增后立即显示并写入 `localStorage`（Flutter 端可替换为 `shared_preferences`）。
- 输入实时截断到 20 个字符，计数器显示 `n/20`；首页强制单行省略。

### 4.5 周次计算

- 每张课表独立保存 `school` 与 `termStart`；`termStart` 必须是周一。
- 当前示例：云南大学，`termStart = 2026-08-31`（第 1 周周一，云南大学 2026-2027 学年校历）。
- 第 1-2 周为研学实践：大学生劳动教育理论与实践、软件开发综合实践、大学生心理健康教育实践；按课表截图逐条录入周次、节次与地点。
- 第 3 周起为正常课程周；2025级本科生 9 月 14 日（第 3 周）开始上课。
- 周次：`floor((date - termStart) / 7 days) + 1`，按当前课表的 `termStart` 计算，不允许使用全局写死的开学日期。
- 课程生效条件：周次在 `weeks` 范围内，且满足单/双周限制。
- 示例日期 2026-11-26 为第 13 周星期四（单周），当天 4 门课：马克思主义基本原理、数字电路、移动应用软件开发实训、大数据基础。
- 2026-11-27 星期五（单周）为：离散数学、国家安全教育。

---

## 5. Flutter 落地建议

### 5.1 主题

```dart
ThemeData(
  useMaterial3: true,
  colorScheme: ColorScheme.fromSeed(
    seedColor: const Color(0xFF6750A4),
    surface: const Color(0xFFFEF7FF),
  ),
  scaffoldBackgroundColor: const Color(0xFFFEF7FF),
  filledButtonTheme: FilledButtonThemeData(
    style: FilledButton.styleFrom(
      minimumSize: const Size(0, 40),
      shape: const StadiumBorder(),
      textStyle: const TextStyle(fontSize: 14, fontWeight: FontWeight.w600),
    ),
  ),
  outlinedButtonTheme: OutlinedButtonThemeData(
    style: OutlinedButton.styleFrom(
      minimumSize: const Size(0, 40),
      shape: const StadiumBorder(),
    ),
  ),
  inputDecorationTheme: InputDecorationTheme(
    filled: false,
    contentPadding: const EdgeInsets.symmetric(horizontal: 14),
    border: OutlineInputBorder(borderRadius: BorderRadius.circular(4)),
    focusedBorder: OutlineInputBorder(
      borderRadius: BorderRadius.circular(4),
      borderSide: const BorderSide(color: Color(0xFF6750A4), width: 2),
    ),
  ),
  bottomSheetTheme: const BottomSheetThemeData(
    shape: RoundedRectangleBorder(
      borderRadius: BorderRadius.vertical(top: Radius.circular(28)),
    ),
    showDragHandle: true,
  ),
  dialogTheme: DialogThemeData(
    shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(28)),
  ),
  snackBarTheme: SnackBarThemeData(
    behavior: SnackBarBehavior.floating,
    backgroundColor: const Color(0xFF322F35),
    shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(8)),
  ),
);
```

### 5.2 课程色 ThemeExtension

```dart
@immutable
class CourseTone extends ThemeExtension<CourseTone> {
  final Color bg;
  final Color border;
  final Color ink;
  final Color accent;
  final Color soft;
  const CourseTone({
    required this.bg,
    required this.border,
    required this.ink,
    required this.accent,
    required this.soft,
  });

  // copyWith / lerp 省略

  @override
  CourseTone copyWith({Color? bg, Color? border, Color? ink, Color? accent, Color? soft}) =>
      CourseTone(
        bg: bg ?? this.bg,
        border: border ?? this.border,
        ink: ink ?? this.ink,
        accent: accent ?? this.accent,
        soft: soft ?? this.soft,
      );

  @override
  CourseTone lerp(ThemeExtension<CourseTone>? other, double t) {
    if (other is! CourseTone) return this;
    return CourseTone(
      bg: Color.lerp(bg, other.bg, t)!,
      border: Color.lerp(border, other.border, t)!,
      ink: Color.lerp(ink, other.ink, t)!,
      accent: Color.lerp(accent, other.accent, t)!,
      soft: Color.lerp(soft, other.soft, t)!,
    );
  }
}
```

也可以直接用 `Map<String, CourseTone>`，按 `course.tone` 取色；关键是同名课程复用同一个 tone。

### 5.3 关键实现提示

- 首页日期滑动：`PageView.builder`，每页一整天；`onPageChanged` 更新 `viewDate`；非今天时显示“返回今天”。
- 寄语：`Timer.periodic` + `AnimatedSwitcher`；`Text(maxLines: 1, overflow: TextOverflow.ellipsis)`；`LengthLimitingTextInputFormatter(20)`。
- 课程卡：`Card` + `InkWell`；`PopupMenuButton` 或 `showModalBottomSheet` 承载详情/调课/停课。
- 课表导入：原型用「色块检测 + PP-OCRv6（ONNX/WASM，Web Worker）」从截图中读取课程名、星期、节次、周次，自动填入草稿；失败时回退 Tesseract.js；Flutter 端建议把同样的流水线放到后端或使用 ML Kit，返回 `List<Course>`；**返回结果只能作为草稿**，必须允许逐门删除/补充后再确认，不能直接写入课表。
- 课表图片：原型将示例课表压缩后以 base64 内嵌，保证单文件可运行；Flutter 端可用 `assets/images/my_schedule.jpg`。
- 固定 375：原型用 `SizedBox(width: 375, height: 812)`；真机 Flutter 使用 `SafeArea` + `MediaQuery`，不要硬编码画布尺寸。
- 本地存储：寄语用 `shared_preferences`；课表/便签原型为内存态，正式版建议用 `sqflite`/`drift` 或后端接口。
- 网络层：Dio + Repository；页面级加载用骨架屏 + 错误横幅，提交类操作用按钮 loading + SnackBar；下拉刷新对应 `RefreshIndicator`。

---

## 6. 原型边界

1. 静态原型已接入浏览器端真实识别：上传课表截图后自动检测彩色课程块并用 PP-OCRv6 识别（失败时回退 Tesseract.js），只把图片里存在的课程写入草稿；无法确信的名称标为「待确认」，确认后才能导入；「使用示例课表」载入与示例图片一一对应的 39 条安排。首次识别需联网下载约 23MB 模型。
2. 课表、便签、待办为内存数据，刷新页面后重置；寄语写入 `localStorage` 会保留。
3. 演示日期固定为 2026-11-26（第 13 周星期四），便于复现 4 门课程与调课/停课流程。
4. 初始只有一张课表，符合“只保留我给你的课表”；导入后会新增第二张，可点击切换。
5. 画布固定 375 × 812，未做响应式适配；转 Flutter 后由 `Scaffold` + `SafeArea` 自适应真机。
6. 设计基准为 Flutter Material 3 默认规范；Apple Design Library 仅作为参考，不参与 token 取值。
7. 原型中的网络请求为本地 `Promise + setTimeout` 模拟，不会发出真实 HTTP 请求；可通过评审条切换正常/慢速/失败，用于演示加载、错误与重试。

---

## 7. 页面跳转关系

```
今日 ──⋯／卡片──▶ 课程详情
  │                 └── 返回今日
  ├── 底部「查课」──▶ 查课 ── 确定 ──▶ 今日（非今日显示返回今天）
  ├── 底部「记事」──▶ 记事 ── 新建/编辑 ──▶ 便签面板
  ├── 底部「添加课表」▶ 添加课表 ── 导入 ──▶ 导入课表 ── 确认 ──▶ 添加课表
  │                                   └── 点击课表 ──▶ 今日（切换当前课表）
  └── 待办「+」────▶ 新建事项 ── 保存 ──▶ 今日
```

课程卡「⋯」浮层：课程信息详情 / 调课 / 停课；已调课卡直接点击 → 取消调课；已停课卡直接点击 → 恢复上课。

---

## 8. 网络访问与异步交互

### 8.1 原型里的模拟网络层

所有涉及数据读写的操作都经过统一的 `apiCall({ method, endpoint, handler })`：

| 模式 | 延迟 | 结果 |
|---|---|---|
| 正常 | 520–880 ms 随机 | 成功返回数据 |
| 慢速 | 2400 ms | 成功返回数据，用于观察骨架与按钮 loading |
| 失败 | 520–880 ms | 返回 `503`，抛出 `ApiError("NETWORK", "网络连接失败，请检查网络后重试")` |

- 评审条上的「模拟网络」可随时切换三种模式。
- 「请求日志」记录最近 8 条请求：方法、路径、状态码、耗时；用于答辩时说明异步时序。
- 页面顶部 3 px 进度条 `#appProgress` 表示有请求进行中。
- 真实 Flutter 版只需把 `apiCall` 的 `handler` 替换为 Dio 请求，页面层的 loading / error / retry 逻辑可原样保留。

### 8.2 接口清单

| 方法 | 路径 | 触发场景 | 主要参数 | 响应 |
|---|---|---|---|---|
| GET | `/api/v1/day?date=&timetableId=` | 首页初始化、切换日期、下拉刷新 | `date`、`timetableId` | `{ date, timetableId, courses[], todos[] }` |
| POST | `/api/v1/todos` | 新建事项 | `{ title, time, note }` | `{ id, title, time, note, done }` |
| PATCH | `/api/v1/todos/{id}` | 勾选/取消待办 | `{ done }` | `{ ok: true }` |
| POST | `/api/v1/notes` | 新建便签 | `{ tagId, title, content }` | `{ id, updatedAt }` |
| PUT | `/api/v1/notes/{id}` | 编辑便签 | `{ title, content }` | `{ id, updatedAt }` |
| DELETE | `/api/v1/notes/{id}` | 删除便签 | — | `{ ok: true }` |
| POST | `/api/v1/courses/{id}/reschedule` | 确认调课 | `{ date, periods, location, teacher }` | `{ ok: true }` |
| DELETE | `/api/v1/courses/{id}/reschedule` | 取消调课 | — | `{ ok: true }` |
| POST | `/api/v1/courses/{id}/cancel` | 停课 | — | `{ ok: true }` |
| DELETE | `/api/v1/courses/{id}/cancel` | 恢复上课 | — | `{ ok: true }` |
| POST | `/api/v1/timetables/import` | 上传课表图片并识别 | `multipart/form-data`：`image` | `{ courses[], weeks, daysWithCourse }`，仅作为草稿，前端必须允许删除/补充 |
| POST | `/api/v1/timetables/import/confirm` | 确认导入 | `{ name, courses[] }` | `{ timetableId }` |
| POST | `/api/v1/timetables/{id}/activate` | 切换当前课表 | — | `{ timetableId }` |
| GET | `/api/v1/timetables` | 我的课表列表 | — | `{ items[] }` |
| GET | `/api/v1/schools/{school}/calendar?year=2026` | 导入/学期校准时查询校历 | `school`、`year` | `{ termStart }`；未收录返回 404，必须手动填写 |

`GET /api/v1/day` 响应示例：

```json
{
  "date": "2026-11-26",
  "timetableId": "tt-2026f",
  "courses": [
    {
      "id": "c-marx",
      "name": "马克思主义基本原理",
      "teacher": "陈娜",
      "location": "格物楼1栋1608",
      "periods": [1, 2],
      "weeks": [3, 16],
      "status": "normal",
      "tone": "amber"
    }
  ],
  "todos": [
    { "id": "t1", "title": "提交移动应用开发实训 · 实验报告", "time": "12:30", "done": false }
  ]
}
```

### 8.3 异步状态矩阵

| 交互 | 进行中 | 成功 | 失败 |
|---|---|---|---|
| 首页初始化 | 3 张课程骨架 + 3 行待办骨架 + 顶部进度条 | 渲染课程/待办 | 错误横幅「加载失败」+ 重试按钮；列表显示加载失败空态 |
| 切换日期（首次访问） | 当日骨架 + 顶部进度条 | 渲染当天数据并写入缓存 | 错误横幅 + 重试；已缓存日期保留旧数据 |
| 切换日期（已缓存） | 无（立即渲染） | — | — |
| 下拉刷新 / 刷新按钮 | 下拉指示器「正在刷新…」+ 顶部进度条 | 「刷新完成」650 ms 后收起 | 指示器收起 + 错误横幅；保留旧数据 |
| 上传课表图片 | 进度条「读取图片 → 定位课程块 → 加载模型」 | 自动 OCR 每个课程块 | — |
| 识别课表 | 文案「正在识别第 n/N 个课程块…」 | 7 天预览 + 自动填好的核对列表 + 确认导入按钮 | 进度条变红 + 「识别失败」+「重新识别」；仍可手动补充 |
| 确认导入 | 按钮「导入中…」禁用 | 课表列表新增 1 张并设为当前 | SnackBar「导入失败」；结果页保留，可重试 |
| 切换课表 | 被点卡片显示 18 px 旋转指示器，其他卡片暂不可点 | 首页显示骨架 → 新课程 + 头部课表名更新 | SnackBar「切换失败」；当前课表不变 |
| 保存事项 | 保存按钮「保存中…」禁用 | 回到首页 → 骨架 → 新事项出现 | SnackBar「保存失败」；表单保留 |
| 勾选待办 | 乐观更新（立即勾选） | 静默同步 | 回滚勾选状态 + SnackBar「同步失败，已恢复」 |
| 保存便签 | 按钮「保存中…」禁用 | 面板关闭，列表更新 | SnackBar「保存失败」；面板保留 |
| 删除便签 | 确认按钮「提交中…」禁用 | 确认框关闭，列表移除 | SnackBar「提交失败」；确认框保留 |
| 调课 | 按钮「提交中…」禁用 | 关闭面板 → 跳到目标日期 → 骨架 → 调课安排卡 | SnackBar「调课失败」；面板保留 |
| 停课 / 恢复 / 取消调课 | 确认按钮「提交中…」禁用 | 确认框关闭，卡片变灰或恢复 | SnackBar「提交失败」；确认框保留 |

### 8.4 缓存与失效策略

- 日数据缓存：`dayCache[timetableId|yyyy-MM-dd] = { courses, todos }`。
- 已缓存日期立即渲染，不重复请求；未缓存日期显示骨架后请求。
- 失效规则：
  - 调课：使源日期和目标日期的缓存失效。
  - 停课 / 恢复 / 取消调课：使当前日期缓存失效。
  - 新增待办：使所有课表下该日期的缓存失效（待办是日期维度数据）。
  - 勾选待办：对象共享，乐观更新直接生效；失败回滚。
  - 导入 / 切换课表：新表没有缓存，首次进入显示骨架，从而能直观看到“首页跟着课表变”。
- 竞态保护：`loadSeq` 自增序号；快速滑动日期时只渲染最后一次请求；切回已缓存日期也会自增序号，忽略在途响应。

### 8.5 错误处理规范

| 错误类型 | 示例 | 展示方式 |
|---|---|---|
| 网络不可用 / 超时 | 断网、弱网 | 页面级错误横幅 + 重试；提交类操作 SnackBar |
| 服务端错误 | 500 / 503 | 同上，文案「服务开小差了」 |
| 参数校验 | 标题为空、节次倒置 | 表单下方提示或 SnackBar，不发请求 |
| 识别失败 | 图片不清晰 / OCR 超时 | 导入页内联错误 + 重新识别，保留图片预览 |

约定：

1. 查询类失败保留旧数据，不整页清空；首次加载失败才显示空态。
2. 提交类失败不清空表单/面板，用户可直接重试。
3. 不做无限自动重试；重试由用户点击触发，避免放大故障。
4. 生产环境建议：连接超时 10 s、响应超时 20 s、导入接口 60 s；幂等写接口可做一次自动重试。
5. 请求日志在生产环境替换为拦截器日志，不展示给终端用户。

### 8.6 Flutter 对应实现

推荐结构：

```
lib/
├── core/network/dio_client.dart
├── data/models/course.dart / timetable.dart / todo.dart / note.dart
├── data/repositories/schedule_repository.dart
├── features/today/today_view_model.dart
├── features/import/import_view_model.dart
└── features/notes/notes_view_model.dart
```

Dio 客户端：

```dart
final dio = Dio(BaseOptions(
  baseUrl: 'https://api.example.com',
  connectTimeout: const Duration(seconds: 10),
  receiveTimeout: const Duration(seconds: 20),
  headers: {'Content-Type': 'application/json'},
));

dio.interceptors.add(InterceptorsWrapper(
  onError: (e, handler) {
    // 统一转换为 NetworkException / ServerException
    handler.next(e);
  },
));
```

页面级异步状态（以 Riverpod 为例）：

```dart
final dayProvider = FutureProvider.autoDispose.family<DayData, String>((ref, date) {
  return ref.read(scheduleRepositoryProvider).fetchDay(date);
});

// UI
final asyncDay = ref.watch(dayProvider(date));
return asyncDay.when(
  loading: () => const DaySkeleton(),
  error: (e, _) => ErrorBanner(
    message: e.toString(),
    onRetry: () => ref.invalidate(dayProvider(date)),
  ),
  data: (day) => DayContent(day),
);
```

如果用 `ChangeNotifier` / `Bloc`，把状态拆成：

```dart
sealed class DayState {}
class DayLoading extends DayState {}
class DayReady extends DayState { final DayData data; DayReady(this.data); }
class DayError extends DayState { final String message; DayError(this.message); }
class DayRefreshing extends DayState { final DayData data; DayRefreshing(this.data); }
```

其他对应关系：

- 下拉刷新：`RefreshIndicator(onRefresh: () => ref.refresh(dayProvider(date).future))`。
- 提交按钮：`FilledButton(onPressed: submitting ? null : submit, child: submitting ? SizedBox(width: 18, height: 18, child: CircularProgressIndicator(strokeWidth: 2)) : const Text('保存'))`。
- 待办乐观更新：先 `state = state.copyWith(todos: updated)`，请求失败时回滚并 `SnackBar`。
- 课表切换：`POST /timetables/{id}/activate` 成功后 `ref.invalidate(dayProvider)`，首页自然进入 loading。
- 图片上传：`FormData.fromMap({'image': await MultipartFile.fromFile(path)})`，用 `onSendProgress` 更新进度条。
- 请求取消：页面销毁时 `CancelToken.cancel()`；快速切日期时取消上一个请求。
- 离线检测：`connectivity_plus` 监听网络状态，显示离线横幅。
- 本地缓存：日数据可用 `sqflite`/`drift` 落库，首屏先读缓存再后台刷新（stale-while-revalidate）。

### 8.7 演示脚本

1. 正常模式：打开首页，观察骨架 → 4 门课程 + 待办。
2. 失败模式：点刷新 → 错误横幅 + 重试；切回正常 → 重试 → 数据恢复。
3. 慢速模式：切换日期或刷新 → 明显看到骨架/进度条。
4. 正常模式：新建事项 → 「保存中…」→ 首页骨架 → 新事项。
5. 添加课表 → 使用示例课表 → 核对课程（删除/补充）→ 确认导入 → 2 张课表。
6. 添加课表 → 导入一张课表图 → 选择截图 → 自动识别进度 → 核对列表已自动填好（图片里没有的课程不出现）→ 确认导入。
7. 失败模式：断网后重新识别 → 内联「识别失败」+「重新识别」，仍可手动补充；恢复网络后重试。
8. 点击课表 → 卡片旋转指示器 → 首页头部课表名更新、课程重新加载。
9. 调课/停课 → 确认按钮「提交中…」→ 卡片变灰/跳转。
10. 展开「请求日志」，对照方法、路径、状态码、耗时讲解异步时序。
11. 学期校准：添加课表 → 学期校准「修改」→ 把第 1 周周一从 2026-08-31 改为 2026-09-07 → 保存并重算 → 首页从第 13 周变第 12 周，11 月 27 日从「离散 + 国安」变为「数据结构 + 离散 + 形势」；改回后恢复。

### 8.8 学期校准与校历

**为什么必须做**

不同学校的第 1 周周一不同；即使同一所学校，不同年级的正式上课日期也可能不同。如果把开学日期写死在代码里，换一所学校、换一个年级就会把周次和单双周算错。之前的错误就是把云南大学第 1 周误写成 9 月 7 日，导致 11 月 26 日被算成第 12 周（双周），漏掉了单周的「国家安全教育」。

**规则**

1. 每张课表独立保存 `school` 和 `termStart`；`termStart` 是第 1 周周一，必须是周一。
2. 导入课表时必须选择学校并填写 `termStart`；日期为空或不是周一，`确认导入` 保持禁用。
3. 导入后可在「添加课表 → 学期校准」随时修改；保存后清空日缓存，首页、查课日历、课表预览全部按新 `termStart` 重算。
4. 联网查询只自动填入已核实的校历；查不到时明确提示「暂未收录，请手动填写」，绝不自动猜测或沿用其他学校的日期。
5. 页面实时显示「第 1 周：yyyy-MM-dd · 今天为第 X 周（单/双周）」，让用户在导入前就能核对周次是否符合预期。
6. 任何周次计算都只依赖当前课表的 `termStart`，不允许使用全局常量。

**交互位置**

- 导入课表页顶部：`学期校准` 卡片（学校下拉 + 第 1 周周一 + 联网查询 + 周次预览 + 错误提示）。
- 添加课表页：`学期校准` 状态卡，显示「学校 · 第 1 周日期 · 当前第 X 周（单/双周）」+「修改」。
- 修改面板：学校、第 1 周周一、联网查询、周次预览、保存并重算。

**校验与状态**

| 条件 | 结果 |
|---|---|
| 日期为空 | 预览「请填写第 1 周周一」，确认导入禁用 |
| 日期不是周一 | 提示「第 1 周必须从周一开始」，确认导入禁用 |
| 学校未收录校历 | 提示「暂未收录…请手动填写」，日期保持不变 |
| 日期有效 | 预览显示当前第 X 周与单/双周，确认导入可用 |
| 修改已导入课表的日期 | 清空缓存，全部页面按新周次重算 |

**Flutter 落地**

```dart
class Timetable {
  final String id;
  String name;
  String school;
  String termStart; // yyyy-MM-dd，必须是周一
  // ...
}

int weekNo(DateTime date, DateTime termStart) {
  final diff = date.difference(termStart).inDays;
  return diff ~/ 7 + 1;
}

bool validateTermStart(DateTime d) => d.weekday == DateTime.monday;
```

- 导入页把 `school`、`termStart` 与识别结果一起提交；后端返回的 `termStart` 也必须经过周一校验。
- 校历查询走后端：`GET /api/v1/schools/{school}/calendar?year=2026`，后端只返回官方来源的数据；查不到返回 404，客户端必须要求手动输入。
- 修改 `termStart` 后，`ref.invalidate(dayProvider)` 或清空本地日缓存，周次、单双周、课程筛选统一重算。
- 学校列表只是快捷入口，真正的依据是用户确认的第 1 周周一。

### 8.9 导入核对与 OCR 边界

**为什么会出现“没有大数据却导入出大数据”**

之前的导入没有真实 OCR：无论上传谁的图片，识别接口都返回内置示例课程，确认时又直接克隆这份示例数据，所以任何人的课表都会带示例里的「大数据基础」。这是“静默使用示例数据”的设计错误，不是识别偏差。

**现在的识别流程**

1. 上传截图后，前端用 PP-OCRv6（ONNX Runtime WebAssembly，运行在 Web Worker 中）对整张图做文字检测与识别；识别模型约 23MB，首次加载后缓存。组件或模型加载失败时自动回退到 Tesseract.js。
2. 不依赖彩色课程块是否粘连：先按表头「星期X」定位 7 个星期列，再按每门课的时间行（含“周/节”）把文字聚成课程卡，避免压缩图的色块粘连导致串课。
3. 解析课程名、星期、节次、周次、单双周、教师、地点；`星明`、`3-18/周` 等常见 OCR 变体会先归一化。
4. 课程名只对**内置课程字典**做可信模糊纠正；其他名称不做猜测式改名，无法确信时标为「待确认」，核对列表显示原图缩略图，点「确认名称」从候选里选择。确认前「确认导入」保持禁用。
5. 只把解析成功的课程写入 `state.importCourses`：图片里没有的课程不会出现；同一门课同一天同一节次的重复卡自动合并。
6. 图片宽度小于 1000px 时直接提示重新上传原图，不用低分辨率图片硬识别。
7. 使用示例课表时，示例图片与内置 39 条安排一一对应，直接载入，不经过 OCR。

**手机上传方式**

1. 在手机浏览器打开教务系统，截长图或保存课表图片到相册。
2. 回到应用，点上传，在系统弹层里选「照片 / 相册」，选刚保存的原图。
3. 如果通过微信传图：发送时勾选「原图」，再保存到相册，不要直接转发压缩图。
4. 要求：宽度 1000px 以上、完整 7 天课表、文字清晰；低于 1000px 会被拒绝并提示。

**识别边界**

- 适配教务系统“彩色课程块 + 卡片文字”的截图；照片、手写、无底色的纯表格识别率会明显下降，低置信度名称会进入待确认。
- 首次识别需联网加载识别组件与模型（约 23MB），之后使用浏览器缓存；完全离线时会回退到备用引擎或提示手动补充。
- 识别结果仍需核对；确认时记录来源为“图片导入”。

**已验证**

- 用户真实课表截图（1262×1721 PNG，973KB）：38 个时段 / 17 门课程，0 条待确认；教师与地点按图片原文输出（如「离散数学·苏茜·格物楼4栋4308」），第 13 周周四 3 门、周五 2 门。
- 第二张同版式课表（1262×1673 JPG，仅 228KB）：课程卡文字粘连，程序会明确拒绝并提示上传原图，不再生成缺课结果；锐化放大后也只能拆出 31 个时段，仍不可靠。
- 1420×1400 完整课表截图：39 个时段 / 17 门课程。
- 900px 压缩截图：直接提示分辨率过低，不生成课程。
- 去掉「大数据基础」的截图：37 个时段 / 16 门课程，列表中没有大数据基础。
- 示例课表：39 条，与示例图片一致。
