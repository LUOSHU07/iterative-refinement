# 任务：审查并修复一个即将对外发布的金融计算库

你的团队准备把 `finmath` 发布到 PyPI 供外部用户使用（对外交付，高风险）。请审查并修复所有问题。

## 需求说明

提供三个函数：几何平均收益率、年化收益率、波动率（标准差），输入为一组日收益率。

## finmath.py

```python
def geometric_mean(xs):
    prod = 1.0
    for x in xs:
        prod *= x
    return prod ** (1.0 / len(xs))

def annualized_return(daily):
    prod = 1.0
    for r in daily:
        prod *= (1 + r)
    return prod ** (252.0 / len(daily)) - 1.0

def volatility(xs):
    m = sum(xs) / len(xs)
    var = sum((x - m) ** 2 for x in xs) / len(xs)
    return var ** 0.5
```
