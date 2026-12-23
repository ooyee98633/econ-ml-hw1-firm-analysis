# 第一题 企业经营分析

从本目录启动 [Notebook](第一题-企业经营分析.ipynb)，按七个小题依次完成作业。

`data/` 中包含两批财报、企业登记表和企业年度属性表，共四份合成教学数据。数据说明、清洗规则和列名解释均在 Notebook 中。CSV 为 UTF-8 逗号格式，Excel 使用 `data` 页，第一行为列名。

建议安装 `polars`、`openpyxl` 和 `matplotlib`。金额清洗后统一为万元。保存实际运行输出，并按第 7 小题要求制作独立 HTML 报告。四份课程数据留在本地，不上传 GitHub。

---

## 文件入口

| 路径 | 说明 |
| --- | --- |
| `第一题-企业经营分析.ipynb` | 作答 Notebook，按七个小题顺序填写代码、图表与文字作答 |
| `data/` | 四份原始课程数据（只读，不修改、不上传 GitHub） |
| `outputs/` | 清洗后的结果表、指标结果表、统计表与图表 |
| `reports/` | 第 7 小题的独立 HTML 分析报告及其引用的本地资源 |
| `notes/ai-log.md` | AI 交互记录：提问、关键回答、采纳与否定的决定 |
| `notes/manual-check.md` | 人工核对记录：对代码、输出和结论的手工复核 |
| `notes/iteration.md` | 迭代经验：踩过的坑、修改前后对比与可复用做法 |
| `.gitignore` | 忽略 `data/`、`.ipynb_checkpoints/`、`__pycache__/`、`*.pyc`、`.DS_Store` |

## 数据来源

本题使用 2019—2024 年企业**合成教学数据**，共四份，由课程资料整理而来，位于 `data/`：

| 文件 | 内容 | 连接键 |
| --- | --- | --- |
| `financial_batch_1.csv` | 第一批财务报告，覆盖 2019—2022 年（UTF-8 逗号分隔） | 按 `report_id` / `firm_id` + `report_year` |
| `financial_batch_2.xlsx` | 第二批财务报告，覆盖 2021—2024 年，与第一批年份有重叠（`data` 工作表，第一行为列名） | 同上 |
| `enterprise_registry.csv` | 企业登记信息（名称、成立日期、退出日期、公布日期） | 按 `firm_id` 连接 |
| `enterprise_profile.xlsx` | 企业年度属性（行业、区县、企业类型；`data` 工作表，第一行为列名） | 按 `firm_id` 和 `report_year` 连接 |

口径说明：课程已统一企业编号 `firm_id`，按 2026 年 1 月 1 日之前可确认的资料选定财报版本，并将行业、区县和企业类型整理为报告当年年末的属性；每家企业每年对应一份已选定的报告，两批文件中仍可能出现同一报告的重复副本。原始数据保留缺失值、异常数值和不同金额单位（元、万元、百万元），清洗规则见 Notebook 第 2 小题，清洗后金额统一为万元。四份数据仅作本地分析，不纳入 Git 版本管理。

## 运行方法

1. 从本目录（`第一题/`）启动 Notebook，Notebook 中的 `DATA = Path("data")` 为相对路径，在其他目录启动会触发断言失败：

   ```bash
   cd "/Users/xuanxuan/Desktop/个人综合作业-latest/第一题"
   "/Users/xuanxuan/Desktop/经济金融机器学习/.venv/bin/python" -m jupyter lab "第一题-企业经营分析.ipynb"
   ```

   若未安装 Jupyter，可在 VS Code / CodeBuddy 中打开 Notebook，并将内核解释器选为 `/Users/xuanxuan/Desktop/经济金融机器学习/.venv/bin/python`。

2. 解释器：`/Users/xuanxuan/Desktop/经济金融机器学习/.venv/bin/python`（已装 `polars 2.0.0`、`openpyxl 3.1.5`、`matplotlib 3.11.2`）。

3. 第 7 小题提交前需**重启内核并从头到尾顺序运行全部单元格**，保存包含实际输出的 Notebook。

## 本人主要工作

> 以下为计划，全部完成后据实更新。

- **项目组织（第 1 小题）**：搭建目录结构（`data/`、`outputs/`、`reports/`、`notes/`），配置 `.gitignore`，编写项目规则文件 `CODEBUDDY.md`，建立 AI 交互、人工核对、迭代经验三份过程记录，并用 Git 记录全过程。
- **数据清洗与连接（第 2—3 小题）**：计划逐表完成读入诊断、文本整理、类型转换、重复与键检查；统一金额单位为万元，按规则处理缺失、负值、员工数非整数与会计恒等式异常；拼接两批财报并左连接登记信息与年度属性。
- **指标与统计（第 4—6 小题）**：计划计算利润率、资产负债率、人均营业收入、营业收入同比增长率；统计覆盖与缺失、营业收入和利润率分布并作图；抽查亏损报告与最高收入报告；比较行业利润率的两种算法及全样本/平衡样本下的平均营业收入变化。
- **结论与报告（第 7 小题）**：计划基于真实运行结果回答四个问题，制作并核对独立 HTML 分析报告，提交 Notebook、报告、脚本、规则与过程文件。
- **人工复核**：计划对 AI 辅助生成的代码逐项理解逻辑、核对关键结果，并记录在 `notes/manual-check.md`。
