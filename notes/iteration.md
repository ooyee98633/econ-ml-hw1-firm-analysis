迭代经验：记录踩过的坑、修改前后的做法对比和可复用的经验。

（待第 2 小题起逐项填写）

## 第 2 小题第一步（2026-12-23）

- 预期登记表可能有空白、全角、重复等问题，实际运行全部为 0；结论以实际输出为准，不为凑问题而改口径。
- 检查「非空但无法转换」时，用 `with_columns` 逐列生成 `*_bad` 布尔标记再 `any_horizontal`，避免 `coalesce` 改列名后 `filter` 找不到列。
- Notebook 实际执行环境：venv 无 `nbclient`，用 `/opt/anaconda3/bin/jupyter nbconvert --execute` 配合 `JUPYTER_PATH` 指向临时 kernelspec（`argv` 指向项目 venv 解释器）执行；命令行受沙箱 shim 影响时需 `env -u PYTHONPATH`，否则 `OUTPUT.mkdir(exist_ok=True)` 在已存在目录上报 `FileExistsError`（是运行环境问题，不是代码问题）。
