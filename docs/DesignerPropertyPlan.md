# Yui.Forms 属性窗口梳理与开发计划

## 本轮核查与已完成项

以当前源码构建 .NET Framework 4.8 / 4.8.1 与 .NET 8 / 9 / 10 五个目标框架的 WinForms 控件库，并通过 `DemoChecks.RunDesignerChecks` 对 33 个公开 `Y` 系列控件做全量自检：

- **可见自定义属性与事件中文描述**：已补齐原先缺失中文描述的 37 个自定义事件，并扩展 `CheckDesignerDescriptions()` 覆盖全部声明于控件本体的可见属性和事件（不再局限于 `Y` 前缀）。5 个目标框架均已通过 **316 项**可见自定义属性和事件的中文描述校验。
- **属性保存与统一入口**：`YSearchBox.Text` 已恢复 `Visible` 序列化与重置；`YTextBox.AutoSize` 与 `.NET Framework` 下的 `YuiTextBox.PlaceholderText` 均已隐藏设计器保存入口，统一由 `YAutoSize` 与 `YPlaceholderText` 负责保存且保持旧代码兼容。
- **树表格嵌套绑定与编辑**：
  - 新增 `YChildrenMember`、`YuiTreeGridColumnAttribute` 注解列、`SetTree<T>` 嵌套泛型绑定（支持注解列与显式 `YuiTreeGridColumn<T>`）以及列级 `Editable`（`YuiTreeGridColumn`、`YuiTreeGridColumn<T>`、`YuiDesignTreeColumn`）。
  - 新增控件总开关 `YAllowEditing`（默认 `False`）、`CellEditValidating` 与 `CellEditCommitted` 事件，以及 `BeginEdit` / `CommitEdit` / `CancelEdit` / `IsEditing`。
  - 已使用 CEID → RPTID → VID 数据核对展开、文本及数字编辑、布尔及枚举选项和提交事件。校验拒绝时保留编辑器和输入，显示默认提示或宿主提供的 `ErrorMessage`。`Esc`、收起分支或刷新数据会结束编辑。
  - 兼容原来调用 `YuiTreeGridColumn(string, string, int, string)` 的 0.1.1 已编译程序。
- **P1 / P2 控件属性窗口补齐**：
  - `YDataGridView` 新增 `YDefaultRowHeight`、`YHeaderPadding`，并为 `ReadOnly`、`AllowUserToAddRows`、`AutoSizeColumnsMode`、`AutoSizeRowsMode`、`DataSource`、`Columns` 补齐中文说明；验证 `YAlarmList` 默认只读且不允许用户新增行。
  - `YFlowEditor` 新增 `YEditKindCaptions`（节点类型名称），复用 `SetKindCaption`。
  - `YParameterEditor` 新增 `YEditFields`（编辑字段），复用 `SetFields`。
  - `YTrendChart` 新增 `YEditSeries`（编辑序列），复用 `SetSeries`。
  - `YStepTimeline` 新增 `YQueuedText` / `YRunningText` / `YPausedText` / `YCompletedText` / `YFaultText`，`YInterlockPanel` 新增 `YUnknownText` / `YSatisfiedText` / `YBlockedText` / `YFaultText` / `YStaleText`，均复用 `SetStateText`。
  - `YReplayTimeline` 新增 `YTimeFormat`（时间显示格式），统一驱动当前位置标签与标记提示格式。
  - `YNumericUpDown` 为原生 `Minimum`、`Maximum`、`Increment`、`DecimalPlaces`、`ReadOnly` 补齐中文说明。

Visual Studio 设计器中实际弹窗、保存、关闭重开以及候选包打包发布列为最终人工发布验收项。

## 0.1.1 用户报告的树表格问题

以下两项列为 **P0**，先于树表格的新编辑功能处理。现象来自用户的实际工程，原因待复现确认。

| 问题 | 排查范围 | 修复验收 |
| --- | --- | --- |
| 在 Visual Studio 中选中 `YTreeGrid`，属性窗口看不到 **Yui.Forms** 分类，也看不到 **编辑列** 和 **编辑节点**。 | 用独立窗体安装 0.1.1，分别检查原窗体和新拖入的控件。确认设计器实际加载的控件类型和程序集版本，分别检查分类视图、按字母排序视图中的属性，以及右侧 **…** 按钮能否打开。 | 选中控件后，在分类视图能找到 **Yui.Forms → 编辑列 / 编辑节点**。两个弹窗均可添加、修改和取消，保存重开后内容可还原。 |
| 给 `YTreeGrid` 设置 `Dock` 后，父布局尺寸变化时，树表格没有按预期调整。 | 在 `Form`、`Panel` 和 `TableLayoutPanel` 中复测，分别观察外层控件边界与内部表格、分页栏的布局。记录实际的 `Dock` 值、父容器、缩放方式和操作步骤。 | 用 `Dock = Fill` 验证放大、缩小和恢复尺寸。在设计器和运行时，控件都应跟随可用布局区域，内部表格与分页栏同步调整。额外覆盖边缘停靠和分页开关切换。 |

独立工程从本机已缓存的 NuGet.org 0.1.1 包核对了五个目标的 DLL，均与发布前验收的 DLL 一致。0.1.1 的属性元数据包含两个集合入口。在独立运行窗体中，外框在上述三种容器里都随 `Dock.Fill` 变化，关闭 `YAutoColumnWidth` 时附加列保持固定宽度。在修订版中将“编辑列”设为默认属性，并在 `Dock` 与 `YAutoColumnWidth` 的中文提示里说明两项设置的关系。用户工程中属性分组和弹窗的实际表现仍需在 Visual Studio 中复测。

## 属性窗口与代码的规则

属性窗口展示的可修改配置，同时提供可从 C# 赋值的公开属性。设计器赋值、业务代码赋值和重置操作走同一套校验和刷新逻辑。例如 `tree.YAllowEditing = true;` 与在属性窗口选中 `True` 具有相同效果。

- 窗体布局、外观、初始值、交互开关、列及字段定义放入属性窗口。已有合适的 WinForms 原生属性时，沿用该属性并补中文说明。
- 采集数据、播放进度、当前选中项和设备反馈继续通过方法、事件或数据绑定接入。配置项可以有设计器预览，预览数据由单独入口控制。
- 新增设置采用清楚的中文显示名和描述，说明单位、默认值和生效条件。历史属性名继续可用于代码和已有窗体，属性窗口只保留一个主入口，保存时只写一份设置。
- 集合配置可在属性窗口逐项编辑。代码可以给同一集合属性赋值或使用已有方法。取消退出时恢复编辑前的快照，保存并重开后恢复顺序与字段值。

## 控件核查与优先级

| 优先级 | 控件 | 已确认的现状 | 排入计划 |
| --- | --- | --- | --- |
| P0 | `YTreeGrid` | 已有列、节点、JSON、平面字段绑定、分页和自动尺寸属性。可编辑开关和 `Children` 绑定尚未实现。 | 加入嵌套泛型绑定和注解列。增加控件总开关 `YAllowEditing` 与列级 `Editable`，并提供中文属性说明。 |
| P0 | `YSearchBox`、`YTextBox` | 搜索框 `Text` 可见但禁止序列化。输入框的两个自动尺寸属性同时可见、同时需要保存。 | 修复搜索框初始文字保存。输入框统一自动尺寸的设计器入口，验证旧窗体仍能读取原有赋值。 |
| P1 | `YDataGridView`、`YAlarmList`、`YLogView`、`YPager` | 普通表格和报警表已继承原生列、数据源、只读和自动尺寸设置。普通表格的固定默认行高和表头内边距目前由构造代码设置。日志容量、自动滚动，报警列标题和分页器关联，以及分页器的页大小选项均已露出。 | 给表格的原生常用项补中文说明，增加可配置的默认行高和表头内边距。报警表核对继承来的编辑入口和只读默认行为。日志与分页器优先验收现有设置和重置。 |
| P1 | `YFlowEditor` | 已有只读、画布工具、预览和初始节点集合。节点类型的文字通过 `SetKindCaption` 配置。 | 增加“节点类型名称”集合入口，复用现有文字设置逻辑，支持在代码中设定同一配置。 |
| P1 | `YParameterEditor`、`YTrendChart` | 参数定义通过 `SetFields` 配置，趋势序列定义通过 `SetSeries` 配置。两者已有示例预览。 | 增加“编辑字段”和“编辑序列”。保存参数字段的名称、类型、单位、约束等定义，以及曲线的序列配置。采集值和趋势样本走现有运行时入口。 |
| P1 | `YStepTimeline`、`YInterlockPanel` | 表头已在属性窗口，步骤状态文字和联锁状态文字由 `SetStateText` 配置。 | 参考 `YIoMonitor` 和 `YTowerLight` 已有的状态文字设置，提供中文状态文案属性，复用原方法。 |
| P2 | `YReplayTimeline` | 只有播放按钮显隐等少量配置可见。时间格式在位置刷新和标记提示中写死。 | 增加“时间显示格式”，让当前位置和标记提示使用同一设置。样本时间、回放进度和标记数据仍由宿主管理。 |
| P2 | `YKeyValueList`、`YHexView`、`YIoMonitor`、`YRecipeCompare` | 表头已可设。十六进制查看器已有容量和跟随最新，I/O 已有状态文字和分组显示，配方对比已有值文案。 | 验收表头中文提示、默认值恢复和窄窗预览。实时点位、报文、配方对比结果仍通过已有数据接口接入。 |
| P2 | `YAxisView`、`YConnectionStatus`、`YLoadPortMap`、`YRobotArmView`、`YSlotMap`、`YTowerLight`、`YWaferView` | 行程、状态文案、料槽尺寸与排布、手臂机构和晶圆外观均已有属性入口。 | 优先复测尺寸单位、数值范围、保存还原和 DPI。继续区分初始设计配置与运行中的设备反馈。 |
| P2 | `YButton`、`YCard`、`YDateRangePicker`、`YForm`、`YNumericUpDown`、`YProgressBar`、`YSelectBox`、`YStatusBadge`、`YSwitch` | 常用主题、日期文案、选项和开关尺寸已有属性。数值框的上下限、步长、小数位来自原生 WinForms 属性。 | 补原生常用项的中文提示和入口说明。重点回归选项与初始值的保存顺序、默认值、重置和预览。 |

## 执行顺序

1. **先解决树表格现有问题，再修复属性保存。** 优先复现并修复 0.1.1 的 **Yui.Forms** 分类与两个集合编辑入口缺失、`Dock` 布局不跟随两项问题。随后修复 `YSearchBox.Text` 和 `YTextBox.AutoSize` 的保存行为。按成员的可见性和声明类型扩展检查，覆盖可见的自定义配置和事件。
2. **交付树表格的嵌套绑定和编辑。** 先用一套 CEID → RPTID → VID 数据验收 `Children` 绑定、字段注解和显式列定义，再实现编辑。控件总开关和列开关默认均为 `False`。单击箭头、双击树列文字展开，双击可编辑字段或按 `F2` 编辑。覆盖文本、数字、布尔和枚举。程序验证提交时收到正确的节点键、字段名、新旧值，以及校验拒绝、`Esc` 取消、收起分支和刷新数据后的行为。同一手势只触发一次展开。
3. **分批补齐其他控件的入口。** 先完成表格公共设置、流程文案、参数字段、趋势序列与工序状态文字，再做回放格式及其余控件复查。每批记录涉及的 C# 设置方式、属性窗口位置、默认值和旧窗体兼容情况。
4. **验收并发布。** 同一组设置用属性窗口和 C# 各配置一次，比较运行行为。选一个现代 .NET 窗体和一个 .NET Framework 窗体实际验证中文提示、集合弹窗、取消、保存、关闭重开、重置、重新编译和运行。再跑五个目标框架的包安装及功能回归，更新 NuGet 文档后打候选包。

## 核查入口

- [控件公开类型](../src/Yui.Forms/YControls.cs) 与 [设计属性检查](../samples/Yui.Forms.Demo/DemoDesignerChecks.cs)
- [中文描述检查](../samples/Yui.Forms.Demo/DemoChecks.cs#L128)
- [树表格属性](../src/Yui.Forms/YuiTreeGrid.cs) 与 [数据源及字段绑定](../src/Yui.Forms/YuiTreeGrid.Binding.cs)
- [搜索框文字](../src/Yui.Forms/YuiSearchBox.cs#L75) 与 [输入框自动尺寸](../src/Yui.Forms/YuiTextBox.cs#L118)
- [普通表格默认行高](../src/Yui.Forms/YuiDataGridView.cs#L70)、[参数字段](../src/Yui.Forms/YuiParameterEditor.cs#L109) 与 [趋势序列](../src/Yui.Forms/YuiTrendChart.cs#L274)
