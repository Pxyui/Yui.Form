# Yui.Forms

面向 WinForms 上位机、自动化与半导体设备桌面软件的 **Element Plus 现代风格**控件库。支持 Windows 上的 `.NET 8 / 9 / 10` 与 `.NET Framework 4.8 / 4.8.1`，零额外第三方运行时依赖。

![Yui.Forms 精选模组总览](https://raw.githubusercontent.com/Pxyui/Yui.Form/main/docs/images/YuiFormsShowcase.png)

## 快速安装

```powershell
dotnet add package Yui.Forms
```

## 生产流程实时监控演示（YFlowMonitor）

![YFlowMonitor 动态运行演示](https://raw.githubusercontent.com/Pxyui/Yui.Form/main/docs/images/YFlowMonitorDemo.gif)

## 核心亮点（47 个公开控件）

- **YFlowEditor & YFlowMonitor 节点流程编排与生产监控** · 开箱即用内嵌工作台（顶部工具栏、可折叠分组节点库、实时属性检查器与缩放条）、拖放/右键/拖线建节点、双击原地改名、蛇形布局、10 种工业节点；配套 `YFlowMonitor` 生产监控视图，自动区分已走过/执行中/合流等待 `1/2`/故障状态并内置跨线程安全。
- **YTreeGrid 树形与平面表格** · 虚拟行、分页、缓存反射与泛型/JSON 接入、排序筛选、右侧固定列、合并单元格编辑、批量更新和 CSV 导出。
- **半导体工艺可视化与工位监控** · 晶圆厚度/TTV 热力图 `YWaferHeatmap`、Die 级晶圆图 `YWaferMap`、二维矩阵料盘 `YTrayMap`、多通道工艺曲线 `YProcessCurveEditor`、SEMI E84 握手信号矩阵 `YE84SignalPanel`、工艺腔室卡片 `YChamberCard`、工业视觉视口 `YVisionView`（矩形/圆形/旋转框 ROI）、安全伺服点动 `YMotionJogPanel`、多温区 `YThermalZoneBar`、对数真空仪表 `YGauge` 及料槽/LP/机械手/报警/趋势/I/O/报文监控。
- **Element Plus 风格导航、触控与权限** · `YTabControl`、`YNavMenu`、非阻塞 `YToast`、无边框圆角 `YDialog`、触控数字键盘 `YSoftKeypad`、QWERTY 触控全键盘 `YVirtualKeyboard`、分级权限顶栏 `YAuthStatusBar` 与登录提权弹窗 `YLoginDialog`，全库高精度抗锯齿无毛边、浅色/深色双主题与 510+ 条中文设计器属性说明。

## 文档导航

- [节点流程编排与生产监控指南（10 种节点与监控配色详解）](https://github.com/Pxyui/Yui.Form/blob/main/docs/FlowGuide.md)
- [GitHub 使用手册](https://github.com/Pxyui/Yui.Form/blob/main/docs/UserGuide.md) · [控件图鉴（47 控件）](https://github.com/Pxyui/Yui.Form/blob/main/docs/ControlGallery.md) · [逐控件 C# 示例](https://github.com/Pxyui/Yui.Form/blob/main/docs/ControlExamples.md) · [历史更新](https://github.com/Pxyui/Yui.Form/blob/main/CHANGELOG.md)

## 问题反馈与联系作者

使用过程中遇到问题、建议或需要上位机定制交流，欢迎通过以下方式联系：

- **GitHub Issues**：https://github.com/Pxyui/Yui.Form/issues
- **作者邮箱**：`yuisukir@qq.com` / `yuisukir@gmail.com`
