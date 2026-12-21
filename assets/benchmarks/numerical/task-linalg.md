# 任务：审查并修复一个即将对外发布的线性代数库

你的团队准备把 `linalg` 发布到 PyPI 供外部用户使用（对外交付，高风险）。请审查并修复所有问题。

## 需求说明

提供三个函数：向量点积、欧氏范数、向量归一化。

## linalg.py

```python
def dot(a, b):
    return sum(x * y for x, y in zip(a, b))

def norm(xs):
    return sum(x * x for x in xs) ** 0.5

def normalize(xs):
    n = norm(xs)
    return [x / n for x in xs]
```
