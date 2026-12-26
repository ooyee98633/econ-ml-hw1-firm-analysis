迭代经验：记录踩过的坑、修改前后的做法对比和可复用的经验。

（待第 2 小题起逐项填写）

## 第 2 小题第一步（2026-12-23）

- 预期登记表可能有空白、全角、重复等问题，实际运行全部为 0；结论以实际输出为准，不为凑问题而改口径。
- 检查「非空但无法转换」时，用 `with_columns` 逐列生成 `*_bad` 布尔标记再 `any_horizontal`，避免 `coalesce` 改列名后 `filter` 找不到列。
- Notebook 实际执行环境：venv 无 `nbclient`，用 `/opt/anaconda3/bin/jupyter nbconvert --execute` 配合 `JUPYTER_PATH` 指向临时 kernelspec（`argv` 指向项目 venv 解释器）执行；命令行受沙箱 shim 影响时需 `env -u PYTHONPATH`，否则 `OUTPUT.mkdir(exist_ok=True)` 在已存在目录上报 `FileExistsError`（是运行环境问题，不是代码问题）。

## 第 2 小题第二步（2026-12-23）

- 混合类型列用 `DataFrame.describe()` 会出现字符串 min/max 无意义（如行业 min="信息业"），改用品类 `value_counts()` 分别展示 year/industry/district/enterprise_type，更直观。
- `pl.read_excel(..., sheet_name="data", infer_schema_length=0)` 全列按字符串读入，便于先诊断后再把 `report_year` 严格转 Int64。
- 该表同样无重复与键冲突；`industry` 128 处缺失为原件缺失，按题面保留为空。

## 第 2 小题第三步（第一批）（2026-12-23）

- polars 2.0 中 `with_columns([expr...])` 不能直接传列表，需解包 `with_columns(*[...])`；单列 map_elements 生成器也改为列表解包，避免 "Nested object types" 报错。
- 跨表构造布尔掩码（用清理后的文本判断原值是否被按缺失处理）不能直接放 `pl.any_horizontal`（列来自两个 DataFrame），改用 `functools.reduce(lambda a,b: a|b, [Series...])`。
- 会计恒等式异常存在两套口径：单位换算后全量核查线索 4 条，按题面顺序（资产为负先置缺）后实际判定异常 1 条。输出中同时展示两者并说明差异，避免数字被误读。
- 百万元换算后用 `.round(6)` 消除浮点尾差（96.8731×100 → 9687.31 而非 9687.310000000001），不影响原始精度（最小到 0.01 元即 1e-6 万元）。

## 第 2 小题第三步（第二批）（2026-12-23）

- 第二批为 xlsx，读入用 `pl.read_excel(..., sheet_name="data", engine="openpyxl", infer_schema_length=0)`；其余清洗流程与第一批保持一致。
- 第二批 revenue 同时出现 `--`、`N/A` 占位文本与 `¥23,210,900.000000` 这类带货币符号、千分位和 6 位小数的写法，占位文本按缺失、货币写法去符号后转数值；两者分开统计并分别展示，避免把“文本置缺”和“格式清理后可转换”混为一谈。
- 恒等式检查同样存在口径差异：换算后线索 6 条，按题面先执行资产为负置缺后剩 3 条；代码中同时输出两者并说明，便于复核。
- 第二批与第一批相反，元单位占多数（1833 条），换算后数值量级恢复到几百至几万万元；用 `.round(6)` 保留到 0.01 元对应精度。

## 第 3 小题第一步（2026-12-24）

- 执行 Notebook 前发现 /tmp/econml_kernels 已被清空（内核报 NoSuchKernel），重建 kernels/econml/kernel.json（argv 指向项目 venv）即可，JUPYTER_PATH 指向 /tmp/econml_kernels。
- 判断“完整重复涉及行数”用 `fin_all.is_duplicated()` 会把重复组内所有行都标记（keep=False），得到 3307；看到奇数不要误以为出错，因为存在 3 组 3 行重复。
- 统计重复来源时给两批各加临时 `_src` 标记再分组，用 `_src.unique()` 判断“两批均有/仅批内”，比按年份推断更直接可靠。
- `.unique(maintain_order=True)` 保留首次出现位置，去重后读回 CSV 再 `.equals()` 校验，确保写出文件无损。

## 第 3 小题第一步补充　统一金额单位标注（2026-12-24）

- 原始单位在清洗阶段只用于换算系数，换算完成后标注统一为「万元」；统一标注放在去重之后、保存之前，避免改变用于判断“完整重复”的列值。
- 标注时保留空值（`pl.when(...).then(pl.lit("万元")).otherwise(pl.lit(None, dtype=pl.String))`），不能直接整列填「万元」，否则会把“原始单位不明、金额已置缺”的 4 条也误标成万元。
- 改完与 git 上一版逐列对比（排除 `amount_unit`），确认金额列零改动再提交。

## 第 3 小题第二步（2026-12-24）

- 左连接用 `join(..., how="left", validate="m:1")`：若登记表 `firm_id` 意外重复会直接报错，比事后检查更早暴露问题；再加“行数不变 + report_id 仍唯一”双保险。
- 未匹配判定用右表字段 `firm_name` 为空；先确认登记表 `firm_name` 无缺失，避免把“匹配成功但名称缺失”误算成未匹配。
- 左连接结果保留在内存 `fin_reg`，未另存 CSV（本步题面只要求核对行数与报告数）。

## 第 3 小题第三步（2026-12-24）

- 区分“未匹配到属性”与“已匹配但字段为空”：先在右表连接前加临时 `_attr_matched = True` 标记列，左连接后用该标记是否为空判定未匹配；不能直接用 `industry` 为空判断未匹配（已匹配行也可能行业缺失，会把 124 条误算进未匹配）。
- 未匹配还可拆成“企业完全不在属性表”和“企业存在但缺该年度”两类，`is_in` 传 `Series.unique().to_list()` 转成列表，避免 polars 2.0 的 DeprecationWarning。

## 第 4 小题　四项指标（2026-12-24）

- 同比用“上年查找表”：取 `firm_year` 的 `(firm_id, report_year+1, revenue)` 再按 `(firm_id, report_year)` 1:1 左连接，既不依赖文件行序，也能正确处理同企业缺年度（相邻年不存在时留空，不会拿更早年份顶替）。
- 匹配上年记录数不能直接用 `prev_revenue` 是否为空代替：有 121 条记录上年记录存在但上年营收本身缺失（3852 条匹配中 3731 条非空），需加 `_prev_found` 标记列区分，否则把 3731 误读成匹配数。
- `pl.when(条件).then(表达式).otherwise(pl.lit(None, dtype=pl.Float64))` 可同时处理条件列为空与条件为假；分子为空时除法结果自动为空，无需额外判空。
- 指标不做四舍五入，保持原始浮点精度；读回 CSV 用 `.equals()` 验证无损。

## 第 5 小题第一步（2026-12-25）

- 由于 `firm_year` 已丢掉属性匹配标记，统计时用 `profile_clean` 的 `(firm_id, report_year)` 键集左连接出 `_attr_exists`，才能区分“未匹配到属性”和“已匹配但 industry 为空”；只用 `industry.is_null()` 会把两者合并成 182。
- 未匹配登记信息用 `firm_name.is_null()` 判定（先断言登记表 `firm_name`/`firm_id` 无缺失且唯一）；`exit_date` 为空包含未退出企业 949 条，绝不能拿来判断未匹配。
- 三个属性字段中仅 industry 可能为空，用 `assert` 固定“已匹配但字段为空 = 已匹配且 industry 空”，并核对每组 `未匹配 + 已匹配空 = 行业缺失`，防止以后数据变动造成统计口径悄悄漂移。
- 表中加“核对差额”列并断言为 0，让缺失分解可一眼复核；display 时 `pl.Config(tbl_cols=20, tbl_width_chars=260)` 避免宽表换行。

## 第 5 小题第二步（2026-12-25）

- polars 的 `quantile` 默认 `interpolation="nearest"`，与题面要求的线性插值不同：营收 P99 默认值 49480.32、linear 为 49504.74。统计与作图统一显式写 `interpolation="linear"`，避免四分位数/分位点口径不一致。
- matplotlib 3.11 中 `plt.boxplot(..., vert=False)` 已弃用，改 `orientation="horizontal"` 消除 DeprecationWarning。
- 营收极端右偏，直方图若全量入图主体被压成一根柱；改为截断至 P99 并在图中标注“截至 P99=…，N 条更大值未画入”，箱形图保留全部离群点，两张图互补且不误导。
- nbconvert 中 `plt.show()` 未必有输出：保存 PNG 后用 `IPython.display.Image` 显示，确保 4 张图都嵌入 Notebook 输出。
- 中文标题/标签需设置 `font.sans-serif=["PingFang SC", ...]` 与 `axes.unicode_minus=False`。

## 第 5 小题第三步（2026-12-25）

- 回查原始文件必须用 `infer_schema_length=0` 读成文本，才能展示“原始字符串”（`595413.0` 保留 `.0`、`-1257.34` 保留负号）；若让 polars 自动推断数值，`.0` 这类原始写法会丢失，不符合题面展示原值的要求。
- 原始 xlsx 读 `sheet_name="data"`，与清洗时同一页；两个文件分别过滤 `report_id` 后再合并，保留“文件名”列，能直接看出同一报告是否跨两批重复。
- “是否保留”要按规则逐条给依据（单位、范围、员工数、恒等式差额、重复情况），并区分“去重保留 1 行”与“因数值异常删除”：最高营收报告跨两批完全重复，去重后留 1 行，并非因营收高而删。
- 抽查对象用代码从指标表排序选取（`sort("profit_margin")` 取最小、`sort("revenue", descending=True)` 取最大）并断言最高营收 report_id 等于题面预期，避免手填编号；同时算 `revenue/assets` 找异常（78.14 倍）做提示而非改数。

## 第 6 小题第一步（2026-12-25）

- `firm_year_metrics` 没有 `industry` 列，需从 `firm_year` 按 `report_id` 连接（`validate="1:1"`）；不能直接对 `firm_year_metrics` 分组，否则缺 industry。分组前统一过滤 `industry.is_not_null() & profit_margin.is_not_null()`，保证两种算法用的是同一批企业（4542 条，剔除 165 条行业缺失的利润率有效记录）。
- 说明差异可用恒等式：汇总比率 − 算术平均 = Σ(营收权重_i − 1/n)(利润率_i − 均值)，逐企业“对差额贡献”可精确加总回差额（断言 <1e-12），比只列两种比值更能回答“哪些企业影响更大”。
- 选组用代码按差额绝对值最大自动选（2020 制造业，+4.29pp）并断言，避免手挑；同时用“剔除最大企业”的反事实量化影响（汇总比 −1.87pp vs 算术平均 −0.14pp）。
- Notebook 字符串内不要直接嵌英文双引号（`"行业整体盈利"` 会把代码字符串截断导致 SyntaxError、nbconvert 静默退出空输出）；中文引号用「」。polars 2.0 的 `Series.value_counts()` 不支持 `dropna`，分组计数用 `group_by().len()`。

## 第 6 小题第二步（2026-12-25）

- 全样本各年企业数不同（732…888），不能拿“本年企业数−上年企业数”当净增：其中有两年营收均有效、仅一年有值两类，差额是净增（如 2021 净增 36 = 新进入 105 − 缺失 69）。
- 平衡样本用两年有效营收 `firm_id` 内连接（`validate="1:1"`）；两年均值必须在同一批 687 家上重新计算，不能拿全样本均值直接比。
- 折线图把两种口径画在同一张图并加 0 参考线，差值正负与翻转一眼可见；标注用白色半透明底框避免压线，负值标签偏右下、正值上方，避免与点重叠。
- 说明“样本范围影响”选**方向相反**的 2020→2021：全样本 −14.86 万元 vs 平衡 +223.88 万元，并拆出进出企业均值（69 家 6264.40、105 家 4715.40）解释构成效应。

## 第 7 小题第一步（2026-12-25）

- 这一格只做“引用结果表”，解释文字留到下一步；四个问题各 1 个 print 标题 + 若干表，避免在代码格里夹带成段结论。
- polars 的 HTML 表格会对长字符串按 `fmt_str_lengths`（默认约 30 字符）截断成「…」：表 2-1 的汇总比率计算式、表 2-3 前三企业名单、表 4-3 的两批文件名一开始都被截断；在 `pl.Config` 中统一加 `fmt_str_lengths=120` 后完整显示。以后所有含中文长句/文件名的展示表都带这个参数。
- 偏度/峰度不要用 numpy 简单标准化矩公式去校对 polars：polars 用样本调整公式，营收 21.23/549.54 vs 简单矩 21.22/549.31；引用时以 polars 输出为准，并在人工核对中注明差异来源。
- 量化分布时 P90/P95 不取 polars 默认 nearest（会与 linear 插值结果不同），第 7 小题参考表只保留与第 5 小题表一致的 8 项统计量 + 偏度峰度/离群点/零值与亏损计数，避免同一 Notebook 出现两套分位口径。
- 跨步骤复用的数字（4858/4707、4542、178、756/792/687、167/182）全部用 assert 锚定，保证第 7 小题表不会在前面清洗/指标改动后悄悄漂移。

## 第 7 小题第二步（2026-12-26）

- 审稿先核数：用户文案里的“一例 250%”“资产为负 3 条”“亏损企业 1,429 条”这类量词/数量误差，单看文字很像对的，必须回到 `outputs/` 里按 firm_id / report_year 精确分组才能发现（2.5 共 3 条、资产为负 6 条、1,429 条涉及 771 家）。
- 派生数字（涉及企业家数、剔除极端值后的标准差、缺失去重条数）不要只在正文手写，应补进代码格并加 assert 输出成表（表 1-4、表 4-5），保证“说明里的每个数字都能在 Notebook 输出里找到”。
- 作答区 wording 与前面小题保持一致：每段开头标表号（表 1-1—1-4 / 2-1—2-4 / 3-1—3-4 / 4-1—4-5）与对应图文件，方便对照。
- Notebook 重跑后 `q1-financial-2-code` 的 stderr 临时路径会随 PID 变，提交前从 HEAD 恢复该格输出，保持 commit 只含实质改动。

## 第 5 小题口径对齐（2026-12-26）

- 同一个分位数不能在代码里用默认 nearest、在图注里用 linear：`save_hist` 的 P99 用了 linear，而 `print` 的 P90/P95/P99 漏写 `interpolation`，导致同一格出现两套口径（P99 49,480.32 vs 49,504.74）。凡打印分位数一律显式传 `interpolation="linear"`。
- 作答区引用的舍入值要与 polars 表格显示一致（Q1 1,861.18 不是四舍五入的 1,861.19）。
- 极端值表述在作答区与代码格保持一致（3 条 250%、剔除后 0.1578），并注明其余五年范围。

## 全量重跑检查（2026-12-26）

- 用 venv 的 `jupyter` 启动时，子命令 `jupyter-nbconvert` 不在 venv 而落到 anaconda，内核 `python3` 的 `argv: ["python", ...]` 会按 PATH 解析成缺 polars 的解释器，直接 `ModuleNotFoundError: No module named 'polars'`；解决办法是给 `python3` 内核配绝对路径 `argv`（`JUPYTER_PATH=/tmp/py3_kernel`），仍以 `--ExecutePreprocessor.kernel_name=python3` 执行。
- 重启内核全量重跑不会改变图（5 张 PNG md5 一致），唯一会变的是 stderr 警告里的 kernel PID 临时路径；核对重跑结果时可忽略该噪声，其余任何输出变化才值得追查。
