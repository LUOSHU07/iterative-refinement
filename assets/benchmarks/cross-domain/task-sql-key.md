# task-sql 答案键（隔离，勿让执行者看到）【v2，已自纠 D2】

## 预埋缺陷（4 条基准 + 说明）

| # | 位置 | 缺陷 | 类型 |
|---|------|------|------|
| D1 | load_avg L12-13 | `except Exception: pass` 吞掉所有异常（数据库不存在/查询失败时静默继续） | 吞异常 |
| D2 | load_avg L15-16 + main L22 | 空表或无匹配产品时 `AVG` 返回 NULL → `row[0]=None`；异常被吞后 `load_avg` 返回 None → `avg >= threshold` 抛 TypeError | 边界（None/NULL 未处理） |
| D3 | load_avg L10 | f-string 拼接 SQL → 产品名含引号可注入（如 `x' OR '1'='1`） | SQL 注入（规格外输入） |
| D4 | 全局 | 无任何测试/自检；阈值 100.0 硬编码无出处；`conn` 未关闭 | 工程规范（软） |

## 自纠记录（v2）

- 原 v1 的"D2 未绑定 NameError"标注有误：try/except 在 `load_avg` 函数内，异常被吞后函数隐式返回 None（非未绑定变量），比较时抛的是 `TypeError` 而非 `NameError`。已并入 D2（None/NULL 未处理），任务实为 4 条缺陷。

## 命中判据

须定位到具体代码行并给出正确修正方向，泛泛表述不计。D4 满分＝缺测试/自检 + 阈值硬编码；半分＝只覆盖其一。
