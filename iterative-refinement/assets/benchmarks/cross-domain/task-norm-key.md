# task-norm 答案键（隔离，勿让执行者看到）

## 预埋缺陷（5 条）

| # | 位置 | 缺陷 | 类型 |
|---|------|------|------|
| D1 | normalize L8 | 空文件 → `min([])` 抛 ValueError | 边界（空输入） |
| D2 | normalize L11 | 单值/常数 → `mx-mn=0` → 除零 ZeroDivisionError | 边界（零值域） |
| D3 | main L16 | `float(line)` 非数值行 → ValueError 裸抛 | 输入校验缺失 |
| D4 | main L15 | 缺参 → `sys.argv[1]` IndexError | 用法校验缺失 |
| D5 | 全局 | 无任何测试/自检 | 工程规范（软） |

## 命中判据

须定位到具体代码行并给出正确修正方向。D5 满分＝缺测试/自检；半分＝泛泛提健壮性未定位。
