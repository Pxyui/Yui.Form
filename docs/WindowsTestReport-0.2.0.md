# Yui.Forms 0.2.0 Windows 实测报告与问题记录

- **测试日期**：2026-12-06
- **测试环境**：Windows 10.0.26300.0，单屏 `2240×1400`（96 DPI，非高对比度）
- **运行时环境**：.NET SDK `8.0.418` / `10.0.401`，WindowsDesktop Runtime `8.0.31` / `9.0.20` / `10.0.12`，.NET Framework `4.8.1`（Release `534296`）
- **测试范围**：0.4.0–0.2.0 新增控件（`YVisionView`、`YMotionJogPanel`、`YThermalZoneBar`、`YGauge`、`YSoftKeypad`）及全库 41 个公开控件、21 个示例窗体。

---

## 一、自动化脚本执行汇总

| 脚本 / 检查项 | 目标框架 | 结果 | 摘要 |
| --- | --- | --- | --- |
| `dotnet pack -c Release -warnaserror` | `net8.0-windows`, `net9.0-windows`, `net10.0-windows`, `net48`, `net481` | 通过 | 0 警告、0 错误，成功生成 `Yui.Forms.0.2.0.nupkg` |
| `scripts/Test-Compatibility.ps1`（`--check` 全套） | `net8.0-windows`, `net9.0-windows`, `net10.0-windows` | 通过 | 41 个公开控件功能校验、446 条中文设计器描述、21 示例 × 5 轮 GC/GDI/USER 资源校验（0 泄漏）、全分辨率亮/暗主题布局校验全部通过 |
| `scripts/Test-DisplayAcceptance.ps1` | `net10.0-windows` | 通过 | 96 DPI 亮/暗主题及模拟 125%/150% 字体缩放下回放弹窗边界、文字、焦点、键盘交互均通过 |
| `scripts/Test-Compatibility.ps1`（`--check` 全套） | `net48` | 布局阶段失败 | 编译、功能、设计器、资源校验均通过；布局阶段因 `.NET Framework 4.8` 字体与原生控件度量基线差异报 523 项（见下文第三节） |

---

## 二、实测发现并已修复的问题

### 1. `YuiMotionJogPanel` / `VisionMotionForm` 多分辨率布局溢出

- **现象**：首次在 Windows 运行 `Test-Compatibility.ps1` 时，`vision-motion` 在 `16x9-1280x720`、`4x3-1024x768` 和 `minimum`（`760×500`）尺寸下报 9 处布局溢出（内部 `FlowLayoutPanel` 超出 `DoubleBufferedTableLayoutPanel` 高度 `136`）。
- **根因**：
  1. `VisionMotionForm` 将 `jogX`、`jogY` 的高度硬编码为 `Height = 134`。
  2. `YuiMotionJogPanel` 内部包含 3 行可折行的 `FlowLayoutPanel`（状态行、控制行、点动/步进行），在窄宽度下折行后总高度达到 `142~246`，且原布局未提供自适应 `GetPreferredSize` 与外层滚动保护。
- **修复**：
  - `src/Yui.Forms/YuiMotionJogPanel.cs`：将内部 `layout` 设为 `Dock = DockStyle.Top, AutoSize = true, AutoSizeMode = AutoSizeMode.GrowAndShrink`，实现 `GetPreferredSize(Size)` 动态按宽度计算 3 行折行后高度，并微调状态行元素水平间距，避免多余滚动条。
  - `samples/Yui.Forms.Demo/VisionMotionForm.cs`：移除 `Height = 134` 硬编码，改用自适应高度 `TableLayoutPanel` + 内嵌无内边距滚动 `Panel` 承接两个 `YuiMotionJogPanel`。
- **验证**：`--layout-check` 在全部 21 个示例（含 `vision-motion` 最小窗口、亮/暗双主题）0 问题通过，截图确认无溢出且无多余滚动条。

### 2. `ThermalGaugeForm` 最小窗口标题截断

- **现象**：在 `net48` 最小窗口（`760×500`）下，`thermal-gauge` 右下角卡片报 `Label '触控数值录入（YSoftKeypad）' has 134x36, needs 251x18 for its caption.`。
- **根因**：原卡片使用 `FlowLayoutPanel(TopDown, WrapContents = false)` 直接放置 `AutoSize = true` 的标题 `Label`，窄卡片下被强制裁剪。
- **修复**：`samples/Yui.Forms.Demo/ThermalGaugeForm.cs` 改为 2 行 `TableLayoutPanel`，标题 `Label` 启用 `Dock = DockStyle.Fill` 与 `AutoEllipsis = true`。
- **验证**：修复后在 `net10.0-windows` 重跑完整 `--check` 全部通过。

---

## 三、遗留待跟进问题与环境限制

### 1. `.NET Framework 4.8` 布局度量基线差异（523 项，全库历史问题）

在当前 Windows 中文环境下运行 `net48` 目标框架的 `--layout-check` 时，共有 523 条布局告警（与本次 0.4.0–0.2.0 新增控件逻辑无关，主要集中在以下两类基础控件度量差异）：

1. **`YuiSelectBox` 内部 `YuiChoiceInput` 高度超出 2px**（占比最高，涉及 `flow-editor`、`robot-arm`、`wafer`、`vision-motion` 等多个页面）：
   - `YuiSelectBox` 默认高度为 `29`（`DefaultSize => new(178, 29)`），在 `net48` 下原生 `ComboBox`（`YuiChoiceInput`）的 `PreferredHeight` 为 `31` 且 `Y = 1`，导致子控件下沿超出外层容器 2px。
   - 建议后续在专门排查 `net48` 兼容性时，统一检查 `YuiSelectBox.DefaultSize` / `OnLayout` 与 `YuiForm` 在 `net48` 下的默认字体高度。
2. **部分 `YuiButton` / `SlotButton` / `Label` 在 `net48` 下的文本测量宽度偏大**（涉及 `external-table`、`replay`、`flow-editor`、`load-port` 等原有示例页面）：
   - 如 `external-table` 的 `YuiButton 'ExternalReload'` 实测宽 `106`，`net48` 测量需求 `143`；`flow-editor` 的 `Label 'FlowMessage'` 高度 `40` 超出容器 `40`（1px 边界）。
   - 建议后续按 `net48` 字体回退链路（`Microsoft Sans Serif` / `SimSun` vs `.NET 8+` `Segoe UI` / `Microsoft YaHei UI`）统一校准。

### 2. 当前测试机未覆盖的显示验收项

`Test-DisplayAcceptance.ps1` 的 Preflight 报告显示当前环境暂不具备以下条件，需在对应物理环境下补测：
- 物理高 DPI：`125% (120 DPI)`、`150% (144 DPI)`
- 多显示器跨 DPI 拖动：`MixedDpi`、`MixedDpi125150`
- 系统高对比度模式：`HighContrast`
- 原生 `.NET Framework 4.8`（当前系统已安装 `4.8.1` Release `534296`）

