# Yui.Forms 使用手册

[项目主页](../README.md) · [控件图鉴](ControlGallery.md) · [逐控件示例](ControlExamples.md) · [综合业务案例](ApplicationExamples.md) · [版本更新](../CHANGELOG.md)

## 目录

- [1. 安装与快速开始](#1-安装与快速开始)
- [2. 主题、布局与线程规范](#2-主题布局与线程规范)
- [3. YFlowEditor 节点流程编辑器](#3-yfloweditor-节点流程编辑器)
- [4. YTreeGrid 树形与平面表格](#4-ytreegrid-树形与平面表格)
- [5. 半导体工艺、地图与视觉运动控件](#5-半导体工艺地图与视觉运动控件)
- [6. Element Plus 导航、触控键盘与分级权限](#6-element-plus-导航触控键盘与分级权限)
- [7. 常见问题排查](#7-常见问题排查)
- [8. 问题反馈与联系作者](#8-问题反馈与联系作者)

---

## 1. 安装与快速开始

Yui.Forms 面向 Windows Forms 项目，原生支持 **.NET 8 / 9 / 10** 和 **.NET Framework 4.8 / 4.8.1**，无任何第三方运行时依赖。

### 方式一：命令行安装

```powershell
dotnet add package Yui.Forms
```

### 方式二：Visual Studio NuGet 管理器

1. 右键目标 WinForms 项目 → **管理 NuGet 程序包** → 搜索 `Yui.Forms` 并安装（如需试用预发布版，勾选 **包括预发行版**）。
2. 重新生成项目后，打开窗体设计器并按 `Ctrl+Alt+X` 展开工具箱，在 **Yui.Forms** 分组中即可拖放全部控件。
3. 选中任意控件后，在属性窗口的 **Yui.Forms** 分类下可直接查看中文属性与事件说明。

### 最简窗体示例

```csharp
using System.Windows.Forms;
using Yui.Forms;

public sealed class DemoForm : YForm
{
    public DemoForm()
    {
        Text = "设备调试 · Yui.Forms";
        ClientSize = new Size(960, 620);

        var button = new YButton
        {
            Text = "开始检测",
            YVariant = YuiButtonVariant.Primary,
            Dock = DockStyle.Top,
            Height = 38
        };
        button.Click += (_, _) => YToast.Success(this, "检测任务已下发");
        Controls.Add(button);
    }
}
```

> **提示**：让主窗体继承 `YForm` 可获得整窗主题联动；所有 `Y*` 控件也均可直接放入标准 WinForms `Form` 中使用。

---

## 2. 主题、布局与线程规范

- **深浅主题切换**：设置 `YForm.ThemeMode = YuiThemeMode.Dark` 或 `YuiThemeMode.Light`，窗体内所有 Yui.Forms 控件会自动同步配色，且自动兼容 Windows 高对比度模式。
- **边距与布局**：优先使用 WinForms 原生 `TableLayoutPanel`、`Dock`、`Anchor` 进行自适应布局；控件级内/外边距统一通过设计器属性 `YPadding` 与 `YMargin` 调整。
- **设计器预览数据**：支持 `YPreviewData = true` 的复杂控件（如 `YWaferHeatmap`、`YProcessCurveEditor`、`YE84SignalPanel`、`YChamberCard`、`YMotionJogPanel` 等）可在设计器中预览模拟数据，运行时由业务代码替换。
- **跨线程更新规范**：所有控件属性与刷新方法均要求在 WinForms UI 线程调用。PLC / 串口 / 相机等后台采集线程请通过 `BeginInvoke` 切回 UI 线程后再更新控件。

---

## 3. YFlowEditor 节点流程编辑器

1. 拖入 `YFlowEditor`，设置 `Dock = DockStyle.Fill` 与 `YShowEditorTools = true`，运行后点击 **编辑流程**。
2. 添加开始、动作、判断、循环、分流/汇合与结束节点，连线后点击 **排版** 自动整理画布。
3. 点击 **校验流程** 检查断线、环路与参数完整性，使用 **播放动画** 或单步走查离线验证。
4. 通过 `SaveJson` / `LoadJson` 或 `SetDocument` 持久化版本化 JSON 配置。

完整接入（流程发布、设备反馈、单片取放与双片键合）见 [节点流程示例](ApplicationExamples.md#节点流程示例)。

---

## 4. YTreeGrid 树形与平面表格

| 业务场景 | 推荐配置 |
| --- | --- |
| CEID → RPTID → VID、设备拓扑 | `YDisplayMode = YuiTreeGridDisplayMode.Tree`，为子节点指定父 ID |
| VID / ECID / 报警或普通列表 | `YDisplayMode = YuiTreeGridDisplayMode.Flat`，首列按普通列对齐 |
| 随窗口自适应宽度 | `Dock = Fill` + `YAutoColumnWidth = true`（需换行再开 `YAutoRowHeight`） |
| 10 万行大表浏览 | 开启 `YPaginationEnabled = true`、设置 `YPageSize`，按键选中与定位 |
| 双击/F2 单元格编辑 | 开启 `YAllowEditing = true` 并设置列 `Editable = true`，监听 `CellEditValidating` / `CellEditCommitted` |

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

更多绑定、外部分页、固定列与合并编辑示例见 [树表格专项文档](examples/tree-grid-table.md)。

---

## 5. 半导体工艺、地图与视觉运动控件

- **晶圆厚度 / TTV 热力图 (`YWaferHeatmap`)**：传入物理坐标采样点 `(XMm, YMm, Value)`，自动完成 IDW 平滑插值、TTV/均值/均匀性统计与悬停坐标探针。
  ```csharp
  var heatmap = new YWaferHeatmap { Dock = DockStyle.Fill, YWaferDiameterMm = 200, YUnit = "μm" };
  heatmap.SetSamples([
      new YuiWaferSamplePoint(0, 0, 725.4, "C0"),
      new YuiWaferSamplePoint(60, 0, 726.8, "E1"),
      new YuiWaferSamplePoint(-60, 0, 723.9, "W1")
  ]);
  ```
- **多通道工艺曲线 (`YProcessCurveEditor`)**：支持左右双 Y 轴同步绘制理论 Ramp-Soak 配方曲线与虚线实测曲线，可拖拽圆点实时调参。
- **SEMI E84 握手信号 (`YE84SignalPanel`)**：采用零分配 `[Flags]` 位掩码 `YuiE84Signals` 高频刷新 1–6 联 LoadPort，自动按 `OHT → 设备` / `设备 → OHT` 分组并标红 `ES` 异常。
- **工艺腔室状态卡片 (`YChamberCard`)**：一套卡片适配键合腔、解键合腔、热盘、冷盘与涂胶清洗工位，集中展示状态胶囊、在片晶圆、进度条与 2 列 PV/SV 指标。
- **视觉、运动与热工**：`YWaferMap`（Die 级晶圆图）、`YTrayMap`（二维矩阵料盘）、`YVisionView`（像素探测 + 矩形/圆形/旋转框 ROI）、`YMotionJogPanel`（失焦/报警自动急停点动面板）、`YThermalZoneBar`（32 路温区偏差棒图）、`YGauge`（线性/对数高真空仪表），以及 `YLoadPortMap`、`YRobotArmView`、`YTrendChart`、`YIoMonitor`、`YAlarmList`、`YHexView`、`YReplayTimeline`。

---

## 6. Element Plus 导航、触控键盘与分级权限

- **导航与非阻塞反馈**：使用 `YTabControl`（Line/Card/Pill 三样式 + 角标）、`YNavMenu`（分组折叠 + 窄栏模式）与 `YToast`（无焦点抢占提示条）。
- **统一无边框圆角弹窗**：`YDialog`（确认 / 高危二次校验 / 输入）、`YSoftKeypad`（4×4 触控数字键盘，支持 `YSoftKeypad.Edit(numericUpDown)`）、`YVirtualKeyboard`（QWERTY 触控全键盘，支持 `YVirtualKeyboard.Edit(textBox)`）。
- **分级权限会话**：顶栏嵌入 `YAuthStatusBar` 显示当前用户、角色胶囊与自动降权倒计时，点击“切权/登录”时拉起 `YLoginDialog` 完成校验与权限切换。

```csharp
var authBar = new YAuthStatusBar { Dock = DockStyle.Top, Height = 42 };
authBar.LoginRequested += (_, _) =>
{
    var options = new YuiLoginDialogOptions { InitialUserName = "eng01", DefaultRole = YuiUserRole.Engineer };
    if (YLoginDialog.Show(this, options, out YuiLoginResult? res) && res is not null)
        authBar.SetSession(new YuiAuthSession(res.UserName, res.Role, res.UserName, TimeSpan.FromMinutes(15)));
};
```

---

## 7. 常见问题排查

| 现象 | 检查项 |
| --- | --- |
| 工具箱未出现 `Yui.Forms` 分组 | 确认窗体位于已引用 `Yui.Forms` 的 WinForms 项目中，重新生成后重启设计器标签页。 |
| 表格填满容器但列宽未自适应 | `Dock = Fill` 控制外框；开启 `YAutoColumnWidth = true` 让列宽跟随容器。 |
| 跨线程刷新抛出异常 | 请用 `BeginInvoke` 将后台采集回调切回 UI 线程再调用控件方法。 |
| 双击表格无法进入编辑 | 检查 `YAllowEditing = true`、目标列的 `Editable = true`，合并格需额外开启 `YAllowMergedCellEditing`。 |
| 找不到手册中的新控件/属性 | 对照 [版本更新](../CHANGELOG.md) 核对项目当前安装的 NuGet 包版本是否为最新。 |

---

## 8. 问题反馈与联系作者

如果你在接入、调试或二次开发过程中遇到任何疑问，欢迎随时联系：

- **GitHub Issues**（推荐，请附上 `Yui.Forms` 版本、目标框架与复现步骤）：[https://github.com/Pxyui/Yui.Form/issues](https://github.com/Pxyui/Yui.Form/issues)
- **作者邮箱**：`yuisukir@qq.com`
