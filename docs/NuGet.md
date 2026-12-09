# Yui.Forms

面向 WinForms 桌面软件、工业上位机与半导体设备软件的 **Element Plus 现代风格 UI 框架**。支持 Windows 上的 `.NET 8 / 9 / 10` 与 `.NET Framework 4.8 / 4.8.1`，**零第三方运行时依赖**，内建 XML IntelliSense 文档与 **656 条中文设计器属性说明**。

![Yui.Forms 1.0 三层应用架构（浅色）](https://raw.githubusercontent.com/Pxyui/Yui.Form/main/docs/images/YFormShellLight.png)

## 快速安装

```powershell
dotnet add package Yui.Forms
```

## 核心亮点（70 个公开控件 + 完整桌面应用架构）

- **YForm / YPage / YModalForm 三层应用架构** · `YForm` 双模式现代窗体（Win10/11 DWM 主题标题栏 / Element Plus 自绘标题栏 + 一键明暗切换 + 嵌套自动去重标题栏）、`YPage` 轻量菜单子页（自动继承主题 + `PageEntered/PageLeft` 生命周期）、`YModalForm` 可设计圆角弹窗（自动避让标题栏/底部确认栏 + `ShowDialogOn` 自动同步主题）。
- **Element Plus 全套现代通用组件** · `YCheckBox`、`YRadioButton`（支持 `YGroupName`）、`YSegmented`、`YSlider`、`YAlert`（多行自动撑高 + 悬停全文）、`YDivider`、`YTag`、`YCollapse`、`YEmpty`、`YLoadingOverlay`、`YBadge`、`YDrawer`、`YNotification`、`YTooltip`、`YDropdown`、`YBreadcrumb`、`YSteps`、`YTimePicker`、`YColorPicker`（含 RGBA 透明预览）、`YCascader`、`YFilePicker`、`YTree`、`YTransfer`、`YSplitter`。
- **YFlowEditor & YFlowMonitor 节点流程编排与生产监控** · 开箱即用内嵌工作台、拖放/右键/拖线建节点、蛇形布局、10 种工业节点；配套 `YFlowMonitor` 生产监控视图，自动区分已走过/执行中流光/合流等待 `1/2`/故障状态并内置跨线程安全。
- **YTreeGrid 虚拟树表格与 27 个工业/半导体专业控件** · 10 万行虚拟滚动、右侧固定列、合并编辑、晶圆热力图 `YWaferHeatmap`、Die 级晶圆图 `YWaferMap`、二维料盘 `YTrayMap`、工艺曲线 `YProcessCurveEditor`、SEMI E84 `YE84SignalPanel`、腔室卡片 `YChamberCard`、视觉视口 `YVisionView`、安全点动 `YMotionJogPanel` 及全库后台线程安全 `Post*` 推送。

## 文档导航

- [完整使用手册（含三层架构骨架与 Post* 线程规范）](https://github.com/Pxyui/Yui.Form/blob/main/docs/UserGuide.md)
- [控件图鉴（70 控件实拍）](https://github.com/Pxyui/Yui.Form/blob/main/docs/ControlGallery.md) · [逐控件 C# 示例](https://github.com/Pxyui/Yui.Form/blob/main/docs/ControlExamples.md) · [节点流程与监控指南](https://github.com/Pxyui/Yui.Form/blob/main/docs/FlowGuide.md) · [版本更新](https://github.com/Pxyui/Yui.Form/blob/main/CHANGELOG.md)

## 问题反馈与联系作者

- **GitHub Issues**：https://github.com/Pxyui/Yui.Form/issues
- **作者邮箱**：`yuisukir@qq.com` / `yuisukir@gmail.com`
