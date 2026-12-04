# 待审查的日志复制脚本

> 任务背景：以下脚本 `copy_log.py` 把源文件复制到目标路径，成功输出 `ok`。

```python
"""复制日志文件到目标路径。"""

import sys

def copy_file(src, dst):
    f = open(src, "rb")
    data = f.read()
    with open(dst, "wb") as out:
        out.write(data)

def main():
    src = sys.argv[1]
    dst = sys.argv[2]
    try:
        copy_file(src, dst)
        print("ok")
    except Exception:
        pass

main()
```
