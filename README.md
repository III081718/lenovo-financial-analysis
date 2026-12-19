# Lenovo 费用结构与经营表现分析（Power BI 个人作品）

基于联想集团公开年报（FY2022/23–FY2025/26）的收入、毛利、期间费用率与经营利润分析，使用 Power BI Desktop 完成一页交互式看板。

## 作品文件

- [Dashboard PDF](./dashboard/Lenovo费用分析.pdf) —— 一页看板 PDF，可直接查看
- [Power BI 源文件](./dashboard/Lenovo费用分析.pbix) —— 可用 Power BI Desktop 打开交互
- [数据底稿](./data/Lenovo_IncomeStatement_FY2022-2026.xlsx) —— 4 个财年整理数据、数据字典、指标参考

## 数据来源（公开）

- 联想集团投资者关系 · 年报/中期报告：https://investor.lenovo.com/en/publications/reports.php
- 联想集团 · Annual Income Statement（年度利润表）：https://investor.lenovo.com/en/financial/income_statement.php?data=annual
- 使用年报：FY2025/26、FY2024/25、FY2023/24、FY2022/23（均已下载核对）
- 单位：原表为 US$'000；展示中按百万美元 / 亿美元换算
- 财年口径：联想财年截至每年 3 月 31 日

> 说明：本作品使用公开合并报表数据，**不是联想内部 IT 预算或内部数据**；仅用于个人学习与作品集展示，不代表联想官方观点。

## 数据与分析口径

提取 Consolidated Income Statement 的核心科目：Revenue、Cost of sales、Gross Profit、Selling and distribution expenses、Administrative expenses、Research and development expenses、Other operating (expense)/income – net、Operating profit。

指标口径：

- 毛利率 = Gross Profit / Revenue
- 研发费用率 = R&D / Revenue
- 销售费用率 = Selling and distribution / Revenue
- 管理费用率 = Administrative / Revenue
- 经营利润率 = Operating profit / Revenue
- 同比变化 = 本年 / 上年 − 1

数据核对：

- Revenue − Cost of sales = Gross Profit
- Gross Profit − 销售 − 管理 − 研发费用 + 其他经营收支净额 = Operating profit
- 关键数字与官网 Annual Income Statement 及年报 PDF 逐项核对

## 关键发现

1. **FY2025/26 收入与经营利润创新高**：营业收入 83,074.6 百万美元，同比 **+20.26%**；经营利润 3,261.7 百万美元，同比 **+50.72%**；经营利润率从 3.13% 回升至 **3.93%**。
2. **毛利率承压但费用管控改善**：毛利率从 FY2023/24 的 17.24% 降至 FY2025/26 的 15.42%；同期研发费用率 3.57% → 3.00%、销售费用率 5.82% → 4.87%、管理费用率 4.38% → 3.72%，规模效应和费用率下降支撑了经营利润率回升。
3. **管理启示**：在毛利率下降阶段，收入规模增长、经营杠杆和期间费用管控是利润改善的关键；对 IT/费用管理而言，应结合预算 vs 实际差异分析、滚动预测与 Action Tracking 持续跟踪结构性变化。

## 我的工作

- 从联想集团公开年报/官网年度利润表收集并核对 4 个财年数据，整理为结构化数据底稿；
- 在 Power BI Desktop 中建立数据模型与 DAX 度量值（收入、毛利率、三项费用率、经营利润率、最新财年卡片等）；
- 设计一页看板：KPI 卡片、收入与经营利润率组合图、费用率趋势折线图、四财年明细表、年份切片器；
- 完成数据核对、导出 PDF 并撰写分析结论。（AI 辅助开发，关键数字均人工核对）

## 局限

- 使用公开合并报表数据，并非 IT 部门级预算/成本数据，不能直接替代企业内部 IT 预算差异分析；
- 仅覆盖 4 个财年，趋势判断样本有限；
- 未做因果推断；费用分类与口径以年报为准。
