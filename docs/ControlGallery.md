# Yui.Forms 控件图鉴

下图来自 Yui.Forms 0.2.0 的实际 WinForms 渲染。每个控件的用法链接会打开对应的 C# 示例。

- [节点流程](#节点流程)
- [窗体与基础控件](#窗体与基础控件)
- [数据展示与筛选](#数据展示与筛选)
- [报警与通讯工序](#报警与通讯工序)
- [上位机状态与料槽](#上位机状态与料槽)
- [导航与反馈](#导航与反馈)
- [半导体地图、视觉与热工](#半导体地图视觉与热工)

## 节点流程

### YFlowEditor

从工具箱拖入即可开箱即用的节点流程编辑器，内置顶部工具栏、可折叠节点库、实时属性检查器与缩放条，支持拖放/右键/拖线建节点、双击原地改名、蛇形排版、失败重试及离线动画播放。 [节点与接入指南](FlowGuide.md) · [业务示例](ApplicationExamples.md#节点流程示例)

![YFlowEditor 节点流程工作台](images/controls/YFlowEditor.png)

- [图形节点工具栏、并行分流及双路汇合](images/controls/YuiFlowEditorOverview.png)
- [判断失败后按次数重试](images/controls/YuiFlowEditorRetry.png)

### YFlowMonitor

与 `YFlowEditor` 配套的生产流程实时监控视图，内置状态胶囊、进度摘要、5 色图例与蛇形排版开关；自动区分未执行（灰）、已完成（绿）、执行中（蓝流光）、并行合流等待 `1/2`（黄）与故障（红），支持按 `ParameterKey` / PLC 步号跨线程更新。 [样式与接入指南](FlowGuide.md#3-yflowmonitor-生产流程监控视图)

![YFlowMonitor 生产流程监控视图](images/controls/YFlowMonitor.png)

- [正常执行样式](images/YFlowMonitorNormal.png) · [并行合流等待样式](images/YFlowMonitorWaiting.png) · [故障样式](images/YFlowMonitorFault.png) · [动态运行演示 (GIF)](images/YFlowMonitorDemo.gif)

## 窗体与基础控件

### YForm

主题窗体 · [使用方法](ControlExamples.md#yform)

![YForm 主题窗体](images/controls/YForm.png)

### YCard

圆角卡片 · [使用方法](ControlExamples.md#ycard)

![YCard 圆角卡片](images/controls/YCard.png)

### YButton

样式按钮 · [使用方法](ControlExamples.md#ybutton)

![YButton 样式按钮](images/controls/YButton.png)

### YTextBox

文本输入 · [使用方法](ControlExamples.md#ytextbox)

![YTextBox 文本输入](images/controls/YTextBox.png)

### YSwitch

开关 · [使用方法](ControlExamples.md#yswitch)

![YSwitch 开关](images/controls/YSwitch.png)

### YStatusBadge

状态徽标 · [使用方法](ControlExamples.md#ystatusbadge)

![YStatusBadge 状态徽标](images/controls/YStatusBadge.png)

### YNumericUpDown

数值输入 · [使用方法](ControlExamples.md#ynumericupdown)

![YNumericUpDown 数值输入](images/controls/YNumericUpDown.png)

### YSelectBox

键值选择框 · [使用方法](ControlExamples.md#yselectbox)

![YSelectBox 键值选择框](images/controls/YSelectBox.png)

### YSearchBox

搜索输入 · [使用方法](ControlExamples.md#ysearchbox)

![YSearchBox 搜索输入](images/controls/YSearchBox.png)

### YProgressBar

工序进度条 · [使用方法](ControlExamples.md#yprogressbar)

![YProgressBar 工序进度条](images/controls/YProgressBar.png)

## 数据展示与筛选

### YDataGridView

数据表格 · [使用方法](ControlExamples.md#ydatagridview)

![YDataGridView 数据表格](images/controls/YDataGridView.png)

### YTreeGrid

树表格 · [使用方法](examples/tree-grid-table.md)

![YTreeGrid 树表格](images/controls/YTreeGrid.png)

### YPager

分页条 · [使用方法](ControlExamples.md#ypager)

![YPager 分页条](images/controls/YPager.png)

### YDateRangePicker

日期区间 · [使用方法](ControlExamples.md#ydaterangepicker)

![YDateRangePicker 日期区间](images/controls/YDateRangePicker.png)

### YKeyValueList

键值详情列表 · [使用方法](ControlExamples.md#ykeyvaluelist)

![YKeyValueList 键值详情列表](images/controls/YKeyValueList.png)

### YParameterEditor

参数编辑器 · [使用方法](ControlExamples.md#yparametereditor)

![YParameterEditor 参数编辑器](images/controls/YParameterEditor.png)

### YRecipeCompare

配方差异 · [使用方法](ControlExamples.md#yrecipecompare)

![YRecipeCompare 配方差异](images/controls/YRecipeCompare.png)

## 报警与通讯工序

### YAlarmList

报警列表 · [使用方法](ControlExamples.md#yalarmlist)

![YAlarmList 报警列表](images/controls/YAlarmList.png)

### YLogView

运行日志 · [使用方法](ControlExamples.md#ylogview)

![YLogView 运行日志](images/controls/YLogView.png)

### YConnectionStatus

连接状态 · [使用方法](ControlExamples.md#yconnectionstatus)

![YConnectionStatus 连接状态](images/controls/YConnectionStatus.png)

### YHexView

十六进制报文 · [使用方法](ControlExamples.md#yhexview)

![YHexView 十六进制报文](images/controls/YHexView.png)

### YStepTimeline

工序步骤 · [使用方法](ControlExamples.md#ysteptimeline)

![YStepTimeline 工序步骤](images/controls/YStepTimeline.png)

### YInterlockPanel

联锁状态面板 · [使用方法](ControlExamples.md#yinterlockpanel)

![YInterlockPanel 联锁状态面板](images/controls/YInterlockPanel.png)

## 上位机状态与料槽

### YAxisView

轴位置视图 · [使用方法](ControlExamples.md#yaxisview)

![YAxisView 轴位置视图](images/controls/YAxisView.png)

### YSlotMap

单载具槽位图 · [使用方法](ControlExamples.md#yslotmap)

![YSlotMap 单载具槽位图](images/controls/YSlotMap.png)

### YLoadPortMap

竖向多联 LP · [使用方法](ControlExamples.md#yloadportmap)

![YLoadPortMap 竖向多联 LP](images/controls/YLoadPortMap.png)

### YTrendChart

实时趋势 · [使用方法](ControlExamples.md#ytrendchart)

![YTrendChart 实时趋势](images/controls/YTrendChart.png)

### YIoMonitor

I/O 监视 · [使用方法](ControlExamples.md#yiomonitor)

![YIoMonitor I/O 监视](images/controls/YIoMonitor.png)

### YTowerLight

三色塔灯 · [使用方法](ControlExamples.md#ytowerlight)

![YTowerLight 三色塔灯](images/controls/YTowerLight.png)

### YWaferView

晶圆与旋转缺口 · [使用方法](ControlExamples.md#ywaferview)
 
![YWaferView 晶圆视图](images/controls/YWaferView.png)

## 导航与反馈

### YTabControl

现代扁平选项卡（支持 Line / Card / Pill 样式与角标） · [使用方法](ControlExamples.md#ytabcontrol)

![YTabControl 现代选项卡](images/controls/YTabControl.png)

### YNavMenu

可折叠侧边导航栏（支持分组折叠与窄栏模式） · [使用方法](ControlExamples.md#ynavmenu)

![YNavMenu 侧边导航栏](images/controls/YNavMenu.png)

### YToast

无焦点抢占、非阻塞消息提示条 · [使用方法](ControlExamples.md#ytoast)

![YToast 非阻塞消息提示](images/controls/YToast.png)

### YDialog

主题化确认、高危二次校验与输入弹窗 · [使用方法](ControlExamples.md#ydialog)

![YDialog 主题化确认弹窗](images/controls/YDialog.png)

## 半导体地图、视觉与热工

### YWaferHeatmap

晶圆厚度 / TTV / 翘曲连续热力分布图（IDW 平滑插值、3 套现代色阶、Notch 与数据旋转角及统计探针） · [使用方法](ControlExamples.md#ywaferheatmap)

![YWaferHeatmap 晶圆厚度热力图](images/controls/YWaferHeatmap.png)

### YProcessCurveEditor

多通道工艺曲线与 Ramp-Soak 配方对比图（双 Y 轴、可拖拽配方节点、理论/实测曲线叠加与图例显隐） · [使用方法](ControlExamples.md#yprocesscurveeditor)

![YProcessCurveEditor 多通道工艺曲线](images/controls/YProcessCurveEditor.png)

### YE84SignalPanel

SEMI E84 多联握手信号监视矩阵（支持 1–6 联非连续 LP 映射、方向分组、阶段胶囊与 ES 异常高亮） · [使用方法](ControlExamples.md#ye84signalpanel)

![YE84SignalPanel E84 握手信号](images/controls/YE84SignalPanel.png)

### YChamberCard

工艺腔室 / 热盘 / 键合头综合状态卡片（状态胶囊、在片晶圆与进度条、2 列 PV/SV 指标网格与互锁底栏） · [使用方法](ControlExamples.md#ychambercard)

![YChamberCard 工艺腔室状态卡片](images/controls/YChamberCard.png)

### YWaferMap

Die 级晶圆图（离屏缓存、缩放平移、Bin 色表与良率统计） · [使用方法](ControlExamples.md#ywafermap)

![YWaferMap 晶圆 Bin Map](images/controls/YWaferMap.png)

### YTrayMap

二维矩阵料盘（单 HWND 自绘、蛇形路径与框选） · [使用方法](ControlExamples.md#ytraymap)

![YTrayMap 二维矩阵料盘](images/controls/YTrayMap.png)

### YVisionView

工业相机 / AOI 图像视口（像素探测与矩形/圆形/旋转框 ROI） · [使用方法](ControlExamples.md#yvisionview)

![YVisionView 视觉与 ROI 视口](images/controls/YVisionView.png)

### YMotionJogPanel

伺服轴点动、步进、回零与安全停机调试面板 · [使用方法](ControlExamples.md#ymotionjogpanel)

![YMotionJogPanel 伺服点动面板](images/controls/YMotionJogPanel.png)

### YThermalZoneBar

多温区 SV/PV 偏差棒图（最多 32 路） · [使用方法](ControlExamples.md#ythermalzonebar)

![YThermalZoneBar 多温区偏差监控](images/controls/YThermalZoneBar.png)

### YGauge

现代线性与对数（高真空）弧形仪表 · [使用方法](ControlExamples.md#ygauge)

![YGauge 线性与对数真空仪表](images/controls/YGauge.png)

### YSoftKeypad

工控触摸屏数字键盘（带范围与小数位校验） · [使用方法](ControlExamples.md#ysoftkeypad)

![YSoftKeypad 触控数字键盘](images/controls/YSoftKeypad.png)

### YVirtualKeyboard

工控触摸屏全键盘（QWERTY / 符号 / 密码模式，Element Plus 无边框圆角弹窗） · [使用方法](ControlExamples.md#yvirtualkeyboard)

![YVirtualKeyboard 触控全键盘](images/controls/YVirtualKeyboard.png)

### YAuthStatusBar

操作员分级权限顶栏状态条（角色胶囊、自动降权倒计时与快捷切权/注销） · [使用方法](ControlExamples.md#yauthstatusbar)

![YAuthStatusBar 权限状态栏](images/controls/YAuthStatusBar.png)

### YLoginDialog

Element Plus 风格分级登录与提权验证弹窗（内置校验与触控全键盘入口） · [使用方法](ControlExamples.md#ylogindialog)

![YLoginDialog 登录与提权弹窗](images/controls/YLoginDialog.png)
