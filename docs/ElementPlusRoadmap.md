# Yui.Forms × Element Plus 渐进式实现路线图（✅ 已于 v1.0.0 全部完成）

> **状态**：全 4 阶段通用控件、三大底层基础设施与 `YForm / YPage / YModalForm` 三层应用架构已全部实现并通过 **70 个公开控件 / 656 条中文设计器说明 / 32 个示例零泄漏 / 深色模式零白边** 全量验收，正式合并发布 **`Yui.Forms 1.0.0`**！

---

## 一、现状盘点（Element Plus ~68 组件 vs Yui.Forms 47 控件）

### 1. 已具备或已有等价实现（~18 项）
| Element Plus | Yui.Forms 现状 | 后续演进 |
| --- | --- | --- |
| Button | `YButton` | 接入 `YuiIcons`（前后置矢量图标、纯图标圆形按钮、加载态） |
| Input | `YTextBox` / `YSearchBox` | 补充可清空按钮、密码明文切换、前后缀图标 |
| InputNumber | `YNumericUpDown` | 保持，补充无边框/步进按钮圆角精细化 |
| Select | `YSelectBox` | `v0.6.0` 升级多选 Tag 与本地/远程搜索过滤 |
| Switch | `YSwitch` | 接入 `YuiAnimator` 丝滑过渡 |
| DatePicker | `YDateRangePicker` | 补充单日期选择与快捷面板优化 |
| Table / TreeTable | `YDataGridView` / `YTreeGrid` | 已远超普通表格能力（10 万行虚拟滚动、固定列、合并编辑） |
| Pagination | `YPager` | 保持 |
| Tag / Badge | `YStatusBadge` | 补充可关闭/可编辑标签 `YTag` 与角标 `YBadge` |
| Progress | `YProgressBar` | 可按需扩展环形进度模式 |
| Timeline | `YStepTimeline` | 补充横向/纵向向导步骤条 `YSteps` |
| Descriptions | `YKeyValueList` | 可扩展多列边框表格风格 |
| Tabs / Menu | `YTabControl` / `YNavMenu` | 接入 `YuiIcons`，`YNavMenu` 支持折叠为图标栏 |
| Dialog / Message | `YDialog` / `YToast` | 保持，补充 `YModalForm` 公开可继承基类 |
| Card | `YCard` | 保持 |

### 2. 纯 Web/CSS 概念（不强搬）
- `Row / Col`（24 栅格）、`Space`、`Affix`、`Backtop`、`Anchor`、`InfiniteScroll`、`ConfigProvider`、`Teleport`
- 在 WinForms 中由 `TableLayoutPanel` / `FlowLayoutPanel` / `Dock` / `YuiTheme` 原生承担，仅按需提供桌面实用的 `YDivider` 与 `YSplitter`。

### 3. 独占护城河（继续保持）
- 27 个半导体与工业上位机专业控件（`YFlowEditor`、`YFlowMonitor`、`YWaferMap`、`YWaferHeatmap`、`YTrayMap`、`YE84SignalPanel`、`YChamberCard`、`YProcessCurveEditor`、`YVisionView`、`YMotionJogPanel` 等）。

---

## 二、三大底层基础设施（先筑底座，再批量造控件）

1. **`YuiIcons`（内置零依赖矢量图标引擎）**
   - 极简 SVG Path 解析器（纯 GDI+ `GraphicsPath`）+ 60~80 个高频线性图标（成功/警告/错误/信息/关闭/箭头/搜索/眼睛/加减/刷新/设置/上传/下载/文件夹/用户/锁等）。
   - 随 `DeviceDpi` 与当前主题前景色无损缩放，零第三方依赖。
2. **`YuiPopupHost`（统一跨边界浮层宿主）**
   - 解决 WinForms 子控件无法越出父 `Panel` 边界的问题。
   - 统一处理 `WS_EX_NOACTIVATE`（不抢主窗体标题栏焦点）、点击外部自动关闭、多屏/高 DPI 边缘自动翻转、宿主移动自动跟随/收起、1px 圆角边框与阴影。
   - 复用方：`YDropdown`、`YPopover`、`YTooltip`、`YCascader`、`YColorPicker`、`YTimePicker`、`YSelectBox` 多选。
3. **`YuiAnimator`（共享轻量微动效时钟）**
   - 单个共享定时器驱动缓动插值（120~180ms EaseOutCubic），避免每个控件独立创建 `Timer` 造成卡顿或句柄泄漏。
   - 提供全局开关 `YuiTheme.EnableAnimations`（低配工控机可一键关闭）。

---

## 三、`YForm` 窗体体系分析与演进设计

### 现状
- **`YuiForm : Form`**（公开具体类）与 **`YForm : YuiForm`**（工具箱/设计器统一 `Y*` 别名）：**不能改成 `abstract`**，因为 Visual Studio WinForms 设计器在打开继承自 `YForm` 的用户窗体时，必须能直接实例化其基类。
- **`internal abstract class YuiModalForm : YuiForm`**：目前仅供库内部 `YDialog`、`YSoftKeypad`、`YVirtualKeyboard`、`YLoginDialog` 继承，提供 Element Plus 无边框圆角窗口、48px 标题栏、拖动、关闭按钮与 `CS_DROPSHADOW`。

### 建议升级方向（`v0.3.0` 优先落地，向后兼容且 100% 兼容 VS 设计器）
普通 WinForm 只需把 `: Form` 改为 `: YForm`，即可直接变成 Element Plus 现代风格窗体，并提供**双模式窗体外观（`YChromeStyle`）**：

1. **`YChromeStyle = System`（默认 · DWM 原生现代风，零破坏兼容）**
   - 自动调用 Windows 10/11 DWM API：`DWMWA_USE_IMMERSIVE_DARK_MODE`（深色标题栏）、Win11 `DWMWA_CAPTION_COLOR`（标题栏自动匹配 Element Plus `Surface` 色）、`DWMWA_TEXT_COLOR`、`DWMWA_BORDER_COLOR` 与圆角偏好。
   - 100% 保留系统原生圆角、阴影、分屏贴靠（Aero Snap）与设计器零坐标偏移。
2. **`YChromeStyle = Custom`（一键切换 · 全平台一致的 Element Plus 自绘标题栏）**
   - 保留 `FormBorderStyle.Sizable` 并通过 Win32 `WM_NCCALCSIZE` + `WM_NCHITTEST` 实现：在 **Win10 / Win11 呈现完全一致的 Element Plus 扁平圆角标题栏**，同时原生保留 Aero Snap、8 方向缩放、系统阴影与**最大化绝不遮挡任务栏**。
   - 内置应用图标、主标题、可选副标题（`YSubtitle`）、可选标题栏一键明暗切换按钮（`YShowThemeToggle`）、高 DPI 矢量最小化/最大化/关闭按钮（关闭悬停警示红）与 1px 精致边框。
   - 通过 `DisplayRectangle` / `Padding` 安全避让，确保 `Dock = Fill` 控件与设计器拖放控件绝不被标题栏遮挡。
3. **公开可设计器的弹窗基类 `YModalForm`**
   - 将内部 `YuiModalForm` 梳理为公开非抽象基类 `YModalForm : YForm`，业务开发直接 `public partial class MyDialog : YModalForm` 即可在 VS 设计器里拖放控件，开箱拥有 Element Plus 无边框圆角弹窗外观。
4. **全局/窗体级主题与便捷入口**
   - 在 `YForm` 上预留便捷反馈方法（如 `ShowToast(...)`）及后续主色/动效配置扩展口。

---

## 四、四阶段版本迭代规划

### 阶段 1：`v0.3.0` — 现代窗体 `YForm` + 核心底座 + 高频基础/表单补齐
> **目标**：先让窗体壳子本身具备 Element Plus 现代颜值，再补齐普通表单页面最缺的基础控件，彻底告别混用原生 WinForms 控件的视觉割裂。

- **窗体与基础设施**：
  - **`YForm` 双模式现代窗体**（`System` DWM 主题标题栏 + `Custom` Element Plus 自绘标题栏，含 `YSubtitle`、`YShowThemeToggle`、`ShowToast`）+ 公开可设计弹窗基类 **`YModalForm`**
  - `YuiIcons`（核心 60 个零依赖矢量线性图标）
  - `YuiPopupHost`（统一跨边界浮层宿主）
- **新增控件（7 个）**：
  1. `YCheckBox`（复选框，支持三态 `Indeterminate` 与按钮边框模式）
  2. `YRadioButton`（单选框，支持同容器自动互斥与按钮边框模式）
  3. `YSegmented`（分段控制器，Element Plus `el-segmented`，替代单选按钮组/轻量切换）
  4. `YSlider`（圆角滑块，支持单值/范围双滑块、刻度与悬停数值气泡）
  5. `YAlert`（页面内联提示条，支持 Info/Success/Warning/Error、图标、描述与可关闭）
  6. `YDivider`（水平/垂直分割线，支持左/中/右嵌入标题文字）
  7. `YTag`（可关闭、可选中、多尺寸圆角标签，与只读 `YStatusBadge` 互补）

---

### 阶段 2：`v0.4.0` — 反馈交互与容器增强
> **目标**：补齐 Element Plus 标志性的反馈与信息组织体验。

- **基础设施**：
  - `YuiAnimator`（共享微动效调度器 + 全局开关）
  - 公开可设计弹窗基类 `YModalForm`
- **新增控件（6 个）**：
  1. `YDrawer`（左/右/上/下侧边滑出抽屉，支持遮罩层、Esc 关闭与自定义内容区）
  2. `YNotification`（右下/右上角堆叠通知卡片队列，支持标题、正文、状态图标与自动倒计时）
  3. `YCollapse`（手风琴折叠面板，支持单开/多开模式与平滑展开）
  4. `YEmpty`（空状态占位组件，内置矢量插画、提示语与底部操作槽）
  5. `YTooltip` / `YPopover`（圆角气泡提示与富内容弹出卡片，基于 `YuiPopupHost`）
  6. `YLoadingOverlay`（局部控件或整窗体半透明加载遮罩 + 旋转环 + 提示文字）

---

### 阶段 3：`v0.5.0` — 高级表单与导航
> **目标**：补齐中后台与复杂参数配置页的高频复合控件。

- **新增控件（7 个）**：
  1. `YDropdown`（下拉操作菜单，支持图标、分组分割线与禁用项）
  2. `YBreadcrumb`（面包屑路径导航，支持图标与点击跳转）
  3. `YSteps`（横向/纵向步骤条，支持等待/进行中/完成/失败状态与可点击切换）
  4. `YTimePicker`（时:分:秒滚轮/下拉时间选择器）
  5. `YColorPicker`（HSV 色板 + 预设色块 + HEX/RGB 输入取色器）
  6. `YCascader`（多级联动级联选择器）
  7. `YFilePicker`（桌面版 `el-upload`，支持文件/目录选择、拖放区域、扩展名过滤与文件列表）

---

### 阶段 4：`v0.6.0` — 增强型通用组件与能力升级
> **目标**：形成通用桌面 UI + 工业上位机双栖完整生态。

- **新增与升级（4 项）**：
  1. `YTree`（轻量级树控件：复选框级联、关键字过滤、节点图标与拖拽，定位轻量导航/权限树，与重型 `YTreeGrid` 分工明确）
  2. `YTransfer`（左右双栏穿梭框，支持搜索过滤与全选，适合通道/权限/配方项分配）
  3. `YSplitter`（现代扁平可拖动分栏容器，支持折叠按钮）
  4. `YSelectBox` 能力升级（多选 Tag 胶囊、内置搜索框、清空按钮）

---

## 五、统一验收门禁（每阶段必过）

每个新控件合入前均须满足既有商业级标准：
1. **5 目标框架零警告构建**：`net48`、`net481`、`net8.0-windows`、`net9.0-windows`、`net10.0-windows`。
2. **设计器规范（`--designer-check`）**：`Y*` 公开工具箱包装类、完整中文 `[Description]`、合理的 `DefaultSize` / `AutoSize`（无多余留白）。
3. **双主题与抗锯齿**：接入 `YuiPalette.Bind`（Light/Dark/高对比度）与 `SmoothingMode.AntiAlias` + `PixelOffsetMode.HighQuality`。
4. **零泄漏与多分辨率布局（`--check`）**：通过 `DemoResourceChecks`（GDI/USER 句柄零增长）与 `DemoLayoutChecks`（4×3 / 16×9 / 最小尺寸 / 双主题零溢出）。
