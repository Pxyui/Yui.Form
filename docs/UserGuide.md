# Yui.Forms 使用手册

[项目主页](../README.md) · [控件图鉴](ControlGallery.md) · [逐控件示例](ControlExamples.md) · [版本更新](../CHANGELOG.md)

## 安装与快速开始

Yui.Forms 用于 Windows Forms 项目，支持 .NET 8、9、10 和 .NET Framework 4.8、4.8.1。

在 Visual Studio 的 NuGet 包管理器中搜索 `Yui.Forms`，安装到实际使用控件的 WinForms 项目。也可以在该项目目录运行：

```powershell
dotnet add package Yui.Forms
```

想试用候选版时，可在 NuGet 包管理器选中 **包括预发行版**，然后选择可用的预览版本。本文描述当前源码和候选版功能，正式版与候选版的差异见[版本更新](../CHANGELOG.md)。

使用设计器时，重新生成项目后打开窗体，按 `Ctrl+Alt+X` 展开工具箱，从 **Yui.Forms** 分类拖入控件。选中控件后，可在属性窗口的 **Yui.Forms** 分类中查看中文属性说明。需替换窗体主题时，让窗体继承 `YForm`。其他控件可以直接用在普通 `Form` 中。

也可以用代码添加控件。将 `using` 语句放在文件顶部，在窗体构造函数的 `InitializeComponent()` 后添加创建按钮的代码。

```csharp
using System.Windows.Forms;
using Yui.Forms;

var button = new YButton
{
    Text = "检测设备",
    Dock = DockStyle.Top
};
button.Click += (_, _) => MessageBox.Show("开始检测");
Controls.Add(button);
```

后台线程采集的数据通过 `BeginInvoke` 等方式交给窗体的 UI 线程，再调用控件的刷新方法。

## 主题与布局

整窗使用 `YForm.ThemeMode` 切换浅色和深色主题，窗体内的 Yui.Forms 控件会同步配色。用 WinForms 原生的 `Dock`、`Anchor` 和布局容器安排控件。需要单独调整四侧间距时，使用 `YPadding` 和 `YMargin`。

支持 `YPreviewData` 的控件可以在设计器中预览示例数据。正式运行时通过控件的绑定属性或代码提供业务数据。

## YFlowEditor 节点流程编辑器

1. 将 `YFlowEditor` 拖入窗体，设置 `Dock = Fill` 和 `YShowEditorTools = true`。运行后点击 **编辑流程**。
2. 添加开始、动作、判断和结束等节点。选择图形的输出端口和下游输入端口接线，用 **排版** 整理节点。
3. 用 **校验流程** 定位连接和参数问题，再用 **播放动画** 或单步走查预览流程。
4. 保存为 JSON。应用启动时可以调用 `LoadJson(path)` 或使用 `SetDocument(document)` 加载现有配置。

分流与双路汇合适用于两侧均完成后继续的工序。判断分支可用择一汇合合并替代路径。失败重试可配置次数、延时和耗尽出口。通过 **编辑初始节点** 可在设计器配置启动内容。

宿主根据设备接口执行真实动作、处理联锁和超时，并把结果送回流程。流程发布、设备反馈、单片取放和双片键合的完整示例见[流程接入](ApplicationExamples.md#节点流程示例)。

## YTreeGrid 树表格

| 业务场景 | 设置 |
| --- | --- |
| CEID → RPTID → VID、设备拓扑或区域设备清单 | `YDisplayMode = YuiTreeGridDisplayMode.Tree`，为子行设置父节点 ID。 |
| VID、ECID、参数清单或普通记录列表 | `YDisplayMode = YuiTreeGridDisplayMode.Flat`，首列按普通数据列对齐。 |
| 设计器配置初始内容 | 使用 **编辑列**、**编辑节点** 和数据绑定属性。首列标题通过 `YTreeColumnHeader` 设置。 |
| 主区随窗口改变宽度 | `Dock = Fill` 和 `YAutoColumnWidth = true`。内容需要换行时再开启 `YAutoRowHeight`。 |
| 大表查看 | 启用 `YPaginationEnabled`，设置 `YPageSize`，用节点 ID 选择、定位或恢复勾选。 |

每行必须有唯一、稳定的 ID。RPTID 或 VID 在不同父节点下重复时，建议用完整路径组合成节点 ID，列值仍可保留原来的设备编号。

```csharp
var tree = new YTreeGrid
{
    Dock = DockStyle.Fill,
    YTreeColumnHeader = "CEID / RPTID / VID",
    YPaginationEnabled = true,
    YPageSize = 25
};
tree.SetColumns(new YuiTreeGridColumn("名称"), new YuiTreeGridColumn("状态"));
tree.SetNodes(new[]
{
    new YuiTreeGridNode("ceid:1", null, "CEID 1"),
    new YuiTreeGridNode("ceid:1/rpt:1001", "ceid:1", "RPTID 1001"),
    new YuiTreeGridNode("ceid:1/rpt:1001/vid:1", "ceid:1/rpt:1001", "VID 1",
        new object[] { "Clock", "在线" })
});
tree.TrySelectNode("ceid:1/rpt:1001/vid:1");
Controls.Add(tree);
```

支持对象列表、带子节点的泛型对象、字典、交错数组和 JSON。开启 `YAllowEditing` 并为列指定 `Editable` 后，可通过双击或 F2 编辑。在 `CellEditValidating` 中确认输入，使用 `CellEditCommitted` 将有效值保存到业务对象。合并格可用 `YAllowMergedCellEditing` 单独开启编辑，提交指向合并首格。

[查看绑定、批量刷新、复制导出、外部分页与合并单元格的完整示例](examples/tree-grid-table.md)

## 设备状态与工序展示

- 设备监控用 `YTrendChart` 展示趋势，`YIoMonitor` 展示 I/O，`YAlarmList` 展示报警，`YHexView` 查看通讯报文。
- 工序与联锁用 `YStepTimeline` 和 `YInterlockPanel` 展示，`YRecipeCompare` 可查看配方差异。
- 物料与运动用 `YLoadPortMap`、`YAxisView`、`YRobotArmView` 和 `YWaferView` 展示。料槽、手臂与晶圆位置可随应用传入的设备状态更新。
- 故障回放用 `YReplayTimeline` 对齐趋势、报警和报文。流程诊断可用于定位失败或超时的节点和时刻，见[执行诊断与故障回放](ApplicationExamples.md#执行诊断与故障回放)。导入结构见[回放 XML 说明](device-replay.md)。

[逐控件 C# 示例](ControlExamples.md) · [监控、工序、绑定与回放案例](ApplicationExamples.md)

## 排查常见问题

| 现象 | 检查项 |
| --- | --- |
| 工具箱暂未出现 Yui.Forms 分类 | 确认窗体属于引用该包的 WinForms 项目。重新生成后关闭并重新打开设计器。也可通过代码创建控件。 |
| 表格填满容器，但列宽没有跟随 | `Dock = Fill` 控制外部边界。`YAutoColumnWidth = true` 让列宽随容器变化。 |
| 导入对象列表后值为空 | 核对节点 ID、父 ID、文字绑定和各列的绑定字段。修改列表后调用 `RefreshDataSource()`。 |
| 双击表格无法编辑 | 检查控件级允许编辑、实际目标列的可编辑设置，以及是否需要开启合并格编辑。 |
| 找不到手册里的新属性 | 在[版本更新](../CHANGELOG.md)中核对功能属于哪个版本，并检查实际项目解析到的包版本。 |
