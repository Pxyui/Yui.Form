# Yui.Forms

面向 WinForms 桌面软件、工业上位机与半导体设备软件的 **Element Plus 现代扁平圆角风格**控件库。  
原生支持 Windows 上的 **.NET 8 / 9 / 10** 与 **.NET Framework 4.8 / 4.8.1**，**零额外第三方 NuGet 运行时依赖**，内置浅色/深色双主题、高对比度适配与 510 条中文设计器属性说明。

[![NuGet](https://img.shields.io/nuget/v/Yui.Forms.svg?style=flat-square)](https://www.nuget.org/packages/Yui.Forms/)
[![Downloads](https://img.shields.io/nuget/dt/Yui.Forms.svg?style=flat-square)](https://www.nuget.org/packages/Yui.Forms/)
[![License](https://img.shields.io/badge/license-MIT-blue.svg?style=flat-square)](LICENSE.txt)

[快速开始与使用手册](docs/UserGuide.md) · [流程编排与生产监控指南](docs/FlowGuide.md) · [控件图鉴（47 控件实拍）](docs/ControlGallery.md) · [逐控件 C# 示例](docs/ControlExamples.md) · [综合业务案例](docs/ApplicationExamples.md) · [版本更新](CHANGELOG.md)

![Yui.Forms 精选模组总览](docs/images/YuiFormsShowcase.png)

---

## 快速安装

```powershell
dotnet add package Yui.Forms
```

或在 Visual Studio **NuGet 包管理器**中搜索 `Yui.Forms` 安装，重新生成后按 `Ctrl+Alt+X` 即可在工具箱 **Yui.Forms** 分组中直接拖放全部控件。

---

## 精选控件实拍预览

### 1. 节点流程编辑器 (`YFlowEditor`)、生产监控图 (`YFlowMonitor`) 与虚拟树表格 (`YTreeGrid`)

`YFlowEditor` 默认开启开箱即用内嵌工作台（分组节点库、实时属性检查器、拖放/右键/拖线建节点与蛇形排版）；配套 `YFlowMonitor` 实时呈现已走过、执行中流光、合流等待 `1/2` 与故障定位（详见 [流程编排与生产监控指南](docs/FlowGuide.md)）。`YTreeGrid` 一键切换树形/平面模式，支持 10 万行虚拟滚动、右侧固定列与合并单元格编辑。

![YFlowMonitor 动态运行演示](docs/images/YFlowMonitorDemo.gif)

![YFlowEditor 开箱即用工作台](docs/images/controls/YFlowEditor.png)

![YTreeGrid 树表格](docs/images/controls/YTreeGrid.png)

### 2. 半导体工艺可视化与工位监控

| 晶圆厚度 / TTV 热力图 (`YWaferHeatmap`) | 多通道工艺曲线 (`YProcessCurveEditor`) |
| :---: | :---: |
| ![YWaferHeatmap](docs/images/controls/YWaferHeatmap.png) | ![YProcessCurveEditor](docs/images/controls/YProcessCurveEditor.png) |

| SEMI E84 握手信号矩阵 (`YE84SignalPanel`) | 工艺腔室状态卡片 (`YChamberCard`) |
| :---: | :---: |
| ![YE84SignalPanel](docs/images/controls/YE84SignalPanel.png) | ![YChamberCard](docs/images/controls/YChamberCard.png) |

### 3. 视觉运动、热工仪表与 Element Plus 触控弹窗

| 工业相机与 ROI (`YVisionView`) | 伺服点动安全面板 (`YMotionJogPanel`) |
| :---: | :---: |
| ![YVisionView](docs/images/controls/YVisionView.png) | ![YMotionJogPanel](docs/images/controls/YMotionJogPanel.png) |

| 触控全键盘 (`YVirtualKeyboard`) | 分级登录与提权 (`YLoginDialog`) |
| :---: | :---: |
| ![YVirtualKeyboard](docs/images/controls/YVirtualKeyboard.png) | ![YLoginDialog](docs/images/controls/YLoginDialog.png) |

> 查看全部 47 个公开控件实拍图，请访问 [控件图鉴](docs/ControlGallery.md)。

---

## 30 秒代码体验

```csharp
using System.Windows.Forms;
using Yui.Forms;

public sealed class MainForm : YForm
{
    public MainForm()
    {
        Text = "上位机示例 · Yui.Forms";
        ThemeMode = YuiThemeMode.Light; // 一键切换 Light / Dark

        var card = new YChamberCard
        {
            Dock = DockStyle.Fill,
            YChamberName = "键合腔 CH-A",
            YState = YuiChamberState.Running,
            YHasWafer = true,
            YWaferId = "WF-2604-08",
            YProgressPercent = 68
        };
        card.SetMetrics([
            new("腔室温度", "264.8 °C", "SV 265.0 °C"),
            new("压头压力", "21.9 kN", "SV 22.0 kN"),
            new("腔室真空", "3.2E-5 Torr", "高真空达标", YuiStatusTone.Success),
            new("剩余时间", "01:42", "步进 4 / 6", YuiStatusTone.Info)
        ]);
        Controls.Add(card);
    }
}
```

---

## 完整文档索引

| 文档 | 内容说明 |
| --- | --- |
| [使用手册](docs/UserGuide.md) | 安装、设计器使用、主题与布局规范、核心场景接入代码与常见问题排查 |
| [流程编排与生产监控指南](docs/FlowGuide.md) | `YFlowEditor` 10 种节点详解、`YFlowMonitor` 正常/合流/故障样式与配色、3 种工业接入范式 |
| [控件图鉴](docs/ControlGallery.md) | 全部 47 个公开控件的 Windows 实拍渲染图与分类索引 |
| [逐控件示例](docs/ControlExamples.md) | 每个控件的最简独立 C# 接入代码 |
| [综合业务案例](docs/ApplicationExamples.md) | 节点流程、设备监控、外部分页、故障回放等完整页面示范 |
| [版本更新](CHANGELOG.md) | 各版本新增、改进与修复记录 |
| [路线图](ROADMAP.md) | 从 `0.2.0` 到 `1.0.0` 正式版的演进与验收标准 |

---

## 问题反馈与联系作者

如果你在使用中遇到任何疑问、发现 Bug，或希望讨论上位机控件需求与协作：

- **提交 Issue**（推荐，请附包版本、目标框架与最小复现步骤）：[GitHub Issues](https://github.com/Pxyui/Yui.Form/issues)
- **联系作者邮箱**：`yuisukir@qq.com` / `yuisukir@gmail.com`
