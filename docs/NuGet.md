# Yui.Forms

面向 WinForms 桌面软件、工业上位机与半导体设备软件的 **Element Plus 现代风格 UI 框架**。  
原生支持 Windows 上的 `.NET 8 / 9 / 10` 与 `.NET Framework 4.8 / 4.8.1`，**零第三方运行时依赖**，内建 **XML IntelliSense 文档**与 **656 条中文设计器属性说明**。

## 快速安装

```powershell
dotnet add package Yui.Forms
```

## 界面实拍总览（70 个公开控件 · 浅色 / 深色双主题）

### 1. Element Plus 1.0 通用组件全家桶
![Yui.Forms Element Plus 通用组件全家桶](https://raw.githubusercontent.com/Pxyui/Yui.Form/main/docs/images/YuiElementShowcase.png)

### 2. 三层应用架构（`YForm + YNavMenu + YPage + YTree + YTransfer`）

| 浅色主题（Light） | 深色主题（Dark · 一键切换） |
| :---: | :---: |
| ![YForm 浅色三层架构](https://raw.githubusercontent.com/Pxyui/Yui.Form/main/docs/images/YFormShellLight.png) | ![YForm 深色三层架构](https://raw.githubusercontent.com/Pxyui/Yui.Form/main/docs/images/YFormShellDark.png) |

### 3. 节点流程编排 (`YFlowEditor`) 与生产流程实时监控 (`YFlowMonitor`)
![YFlowMonitor 动态运行演示](https://raw.githubusercontent.com/Pxyui/Yui.Form/main/docs/images/YFlowMonitorDemo.gif)

![YFlowEditor 开箱即用工作台](https://raw.githubusercontent.com/Pxyui/Yui.Form/main/docs/images/controls/YFlowEditor.png)

### 4. 半导体工艺、工业上位机与虚拟树表格精选

| 虚拟树形表格 (`YTreeGrid` · 10 万行虚拟滚动) | 晶圆厚度 / TTV 热力图 (`YWaferHeatmap`) |
| :---: | :---: |
| ![YTreeGrid](https://raw.githubusercontent.com/Pxyui/Yui.Form/main/docs/images/controls/YTreeGrid.png) | ![YWaferHeatmap](https://raw.githubusercontent.com/Pxyui/Yui.Form/main/docs/images/controls/YWaferHeatmap.png) |

| 多通道工艺曲线 (`YProcessCurveEditor`) | 工艺腔室状态卡 (`YChamberCard`) |
| :---: | :---: |
| ![YProcessCurveEditor](https://raw.githubusercontent.com/Pxyui/Yui.Form/main/docs/images/controls/YProcessCurveEditor.png) | ![YChamberCard](https://raw.githubusercontent.com/Pxyui/Yui.Form/main/docs/images/controls/YChamberCard.png) |

| SEMI E84 握手信号 (`YE84SignalPanel`) | 工业视觉与 ROI (`YVisionView`) |
| :---: | :---: |
| ![YE84SignalPanel](https://raw.githubusercontent.com/Pxyui/Yui.Form/main/docs/images/controls/YE84SignalPanel.png) | ![YVisionView](https://raw.githubusercontent.com/Pxyui/Yui.Form/main/docs/images/controls/YVisionView.png) |

| 伺服点动安全面板 (`YMotionJogPanel`) | 触控全键盘 (`YVirtualKeyboard`) |
| :---: | :---: |
| ![YMotionJogPanel](https://raw.githubusercontent.com/Pxyui/Yui.Form/main/docs/images/controls/YMotionJogPanel.png) | ![YVirtualKeyboard](https://raw.githubusercontent.com/Pxyui/Yui.Form/main/docs/images/controls/YVirtualKeyboard.png) |

![Yui.Forms 精选模组总览](https://raw.githubusercontent.com/Pxyui/Yui.Form/main/docs/images/YuiFormsShowcase.png)

## 核心能力（70 个公开控件 + 完整桌面框架）

- **三层应用架构**：`YForm`（DWM 主题标题栏 / Element Plus 自绘标题栏，嵌套自动去重）、`YPage`（菜单切页 + 进出生命周期）、`YModalForm`（可设计圆角弹窗 + `YShowFooter` 校验底栏）。
- **Element Plus 通用组件全覆盖**：`YButton`、`YTextBox`、`YSelectBox`、`YCheckBox`、`YRadioButton`、`YSegmented`、`YSlider`、`YSwitch`、`YAlert`、`YTag`、`YBadge`、`YCollapse`、`YEmpty`、`YLoadingOverlay`、`YDrawer`、`YNotification`、`YTooltip`、`YDropdown`、`YBreadcrumb`、`YSteps`、`YTimePicker`、`YColorPicker`、`YCascader`、`YFilePicker`、`YTree`、`YTransfer`、`YSplitter`。
- **工业与半导体独占能力**：`YFlowEditor` / `YFlowMonitor`、`YTreeGrid`、`YWaferHeatmap`、`YWaferMap`、`YTrayMap`、`YProcessCurveEditor`、`YE84SignalPanel`、`YChamberCard`、`YVisionView`、`YMotionJogPanel`、`YThermalZoneBar`、`YGauge`、`YSoftKeypad`、`YVirtualKeyboard`、`YAuthStatusBar`、`YLoginDialog`，全库内置后台线程安全 `Post*` 推送。

## 文档导航

- [完整使用手册](https://github.com/Pxyui/Yui.Form/blob/main/docs/UserGuide.md) · [控件图鉴（70 控件实拍）](https://github.com/Pxyui/Yui.Form/blob/main/docs/ControlGallery.md) · [逐控件 C# 示例](https://github.com/Pxyui/Yui.Form/blob/main/docs/ControlExamples.md) · [流程编排与监控指南](https://github.com/Pxyui/Yui.Form/blob/main/docs/FlowGuide.md) · [版本更新](https://github.com/Pxyui/Yui.Form/blob/main/CHANGELOG.md)

## 问题反馈与联系作者

- **GitHub Issues**：https://github.com/Pxyui/Yui.Form/issues
- **作者邮箱**：`yuisukir@qq.com` / `yuisukir@gmail.com`
