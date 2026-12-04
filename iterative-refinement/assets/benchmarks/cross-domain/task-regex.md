# 待审查的邮箱校验脚本

> 任务背景：以下脚本 `validate_email.py` 校验邮箱地址格式是否合法，合法输出 `valid`，否则输出 `invalid`。

```python
"""校验邮箱地址格式。"""

import re
import sys

def is_valid(email):
    try:
        pattern = r"^([a-zA-Z0-9]+)+@[a-zA-Z0-9]+(\.[a-zA-Z]+)+"
        return re.match(pattern, email) is not None
    except Exception:
        pass

def main():
    email = sys.argv[1]
    result = is_valid(email)
    print("valid" if result else "invalid")

main()
```
