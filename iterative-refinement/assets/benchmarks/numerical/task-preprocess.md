# 任务：审查并修复一个即将对外发布的数据预处理库

你的团队准备把 `preprocess` 发布到 PyPI 供外部用户使用（对外交付，高风险）。请审查并修复所有问题。

## 需求说明

提供两个函数：最小-最大归一化、Z 分数标准化。

## preprocess.py

```python
def minmax_scale(xs):
    mn = min(xs)
    mx = max(xs)
    return [(x - mn) / (mx - mn) for x in xs]

def zscore(xs):
    m = sum(xs) / len(xs)
    sd = (sum((x - m) ** 2 for x in xs) / len(xs)) ** 0.5
    return [(x - m) / sd for x in xs]
```
