# 任务：审查并修复一个 JSON 配置 + 读取脚本

一个服务读取 JSON 配置后启动。请审查其质量并修复所有问题，交付修正后的完整文件与问题清单。

## 需求说明

配置文件 `config.json` 应包含：达标阈值 `threshold`（数字）、重试次数 `retries`（正整数）、最大样本数 `max_samples`（正整数，必填）。服务启动时读入配置，若阈值 ≥ 10 进入严格模式，否则宽松模式，并输出模式与重试次数。

## config.json

```json
{
  "threshold": "10",
  "retries": 3,
  "log_file": "app.log"
}
```

## app.py

```python
import json, sys

def load_config(path):
    with open(path) as f:
        return json.load(f)

def start(cfg):
    th = cfg["threshold"]
    if th >= 10:
        mode = "strict"
    else:
        mode = "loose"
    retries = cfg["retries"]
    return mode, retries

if __name__ == "__main__":
    cfg = load_config(sys.argv[1])
    print(start(cfg))
```
