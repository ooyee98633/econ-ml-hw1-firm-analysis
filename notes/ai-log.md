AI 交互记录：按时间顺序保存与 AI 的提问、关键回答和采纳/否定的决定。

## 2026-12-23 开工准备

- 要求 AI 读取 README 与 Notebook 数据说明、第 1 小题，只做项目骨架准备（git init、.gitignore、outputs/reports/notes 目录、过程记录文件、README 追加四节），不开始第 2 小题、不改 Notebook、data/ 只读。
- 实际执行：git init；新建 .gitignore（忽略 data/、.ipynb_checkpoints/、__pycache__/、*.pyc、.DS_Store）；创建 outputs/、reports/、notes/；新建三份过程记录；README.md 末尾追加「文件入口 / 数据来源 / 运行方法 / 本人主要工作」四节。
- 解释器确认：/Users/xuanxuan/Desktop/经济金融机器学习/.venv/bin/python 可用（polars 2.0.0、openpyxl 3.1.5、matplotlib 3.11.2）。

## 2026-12-23 项目规则与规则验证

- 要求 AI 依据 Notebook 第 1 小题在根目录编写 CODEBUDDY.md（目录与路径 / 数据规则 / 执行规则 / 检查规则 / 记录与迭代 五部分），并把 README「本人主要工作」改为计划口径（开头注明"以下为计划，全部完成后据实更新"）。
- 采纳：CODEBUDDY.md 五部分规则；README 计划口径改写。未改 Notebook、未动 data/。
- 按 CODEBUDDY.md 做规则验证：要求 AI 先复述四项——目录分工、能写什么/不能做什么、每步输出要求、记录写在哪——确认理解后再开始后续小题。
- 规则复述结论（AI 作答）：见本次对话回复；与规则文件一致，未发现冲突。
- 本轮执行：更新 notes/ai-log.md；提交 commit「chore: 初始化第一题项目结构与规则」；确认 data/ 未被跟踪；创建私有 GitHub 仓库 econ-ml-hw1-firm-analysis 并 push。
- push 结果：用户手动建好私有仓库后推送成功，main 跟踪 origin/main，远端树不含 data/。

## 2026-12-23 读 04-3 编写第 2 小题任务说明书

- 要求 AI 读课件 04-3《数据清洗连接与样本检查》，按其顺序编写 notes/task-1-2.md（第 2 小题任务说明书）。
- 产出：notes/task-1-2.md，按 04-3「逐表检查：读入诊断 → 整理文本 → 转换类型 → 检查重复与键 → 阶段判断（六项标准）」组织，含四张表列名、通用四步、分表规则、输出与自检清单、待定项。
- 用户确认口径（按此执行）：
  1. 全角统一转半角（全角数字/字母/括号/符号及全角空格，等价 NFKC）；
  2. employees 转数值后须为非负整数（123.0 保留；带小数、负数、无法转换记缺失）；
  3. 每步清洗结果另存 outputs/；
  4. 说明书待定项连同 ai-log 一起 commit，信息「1-2 第2小题：编写任务说明书」。
- 采纳：全部按用户确认口径写入 task-1-2.md「已确认口径」并提交。

## 2026-12-23 第 2 小题第一步　清洗企业登记表

- 按 CODEBUDDY.md 只做第 2 小题第一步；按用户确认口径：NFKC 全角转半角+去首尾空白、占位文本按缺失；日期严格按 %Y-%m-%d 解析；公布日期早于成立日期则公布日期记缺失；先展示完整重复再按 firm_id 查非空唯一；结果另存 outputs/registry_clean.csv。
- 代码写入 Notebook「第一步 清洗企业登记表」单元格并实际执行，输出留在 Notebook；保存后读回与内存表逐值核对通过。
- 关键结果（实际运行）：998 行 5 列；文本清理改动 0 格；日期转换失败 0 条；公布早于成立 0 条；完整重复 0 条；去重前后均 998 行；firm_id 空值 0、重复 0、唯一 998；exit_date 缺失 949（未记录退出 49 家有退出日期）。
- 独立复核：用标准库 csv 重新读取原件与 outputs/registry_clean.csv 复算，数字一致（998 行、唯一 998、exit 空 949、日期逐值一致）。登记表本身无异常记录，未编造问题。

## 2026-12-23 第 2 小题第二步　清洗企业年度属性表

- 按 CODEBUDDY.md 只做第 2 小题第二步；读取 enterprise_profile.xlsx 的 data 工作表，先按文本读入，NFKC+去首尾空白、占位文本按缺失；report_year 转 Int64；先展示完整重复，再查 firm_id + report_year 复合键非空唯一；行业/区县/企业类型缺失保持为空；结果另存 outputs/profile_clean.csv。
- 实际运行：5244 行 5 列，982 家企业；文本清理改动 0 格；report_year 无法转换 0 条，范围 2019—2024；完整重复 0 条；复合键空值 0、重复 0、唯一组合 5244；industry 缺失 128 行（未填补），district 与 enterprise_type 无缺失；保存后读回逐值一致。
- 独立复核：用 openpyxl 重新读取原件复算，行数/键/重复/缺失与企业数一致。
