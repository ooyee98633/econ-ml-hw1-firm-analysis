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

## 第 2 小题第三步（第一批）（2026-12-23）

- polars 2.0 中 `with_columns([expr...])` 不能直接传列表，需解包 `with_columns(*[...])`；单列 map_elements 生成器也改为列表解包，避免 "Nested object types" 报错。
- 跨表构造布尔掩码（用清理后的文本判断原值是否被按缺失处理）不能直接放 `pl.any_horizontal`（列来自两个 DataFrame），改用 `functools.reduce(lambda a,b: a|b, [Series...])`。
- 会计恒等式异常存在两套口径：单位换算后全量核查线索 4 条，按题面顺序（资产为负先置缺）后实际判定异常 1 条。输出中同时展示两者并说明差异，避免数字被误读。
- 百万元换算后用 `.round(6)` 消除浮点尾差（96.8731×100 → 9687.31 而非 9687.310000000001），不影响原始精度（最小到 0.01 元即 1e-6 万元）。
