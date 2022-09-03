# 📲 网络请求设备信息 `class DeviceConfig`

在源码 [`config.py`](https://github.com/Ljzd-PRO/nonebot-plugin-mystool/blob/main/src/nonebot-plugin-mystool/config.py) 中更改

- 位置:

```python
class DeviceConfig(BaseModel, extra=Extra.ignore):
```

---

除了以下项:

- `X_RPC_DEVICE_NAME_MOBILE`
- `X_RPC_DEVICE_NAME_PC`
- `X_RPC_DEVICE_NAME_ANDROID`
- `X_RPC_DEVICE_MODEL_MOBILE`
- `X_RPC_DEVICE_MODEL_PC`
- `X_RPC_DEVICE_MODEL_ANDROID`

一般**不建议更改**本类设置，会影响各项功能，具体说明请看源码注释。
