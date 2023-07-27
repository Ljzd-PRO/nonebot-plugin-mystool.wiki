# 📲 网络请求设备信息 `class DeviceConfig`

1. 在 nonebot 目录下的插件数据文件 `data/nonebot-plugin-mystool/plugin_data.json` 中的 `device_config` 更改

2. **修改后需要把上面的插件数据文件中 `preference`.`override_device_and_salt` 设置为 `true` 以覆盖默认值，使其生效**

---

除了以下项:

- `X_RPC_DEVICE_NAME_MOBILE`
- `X_RPC_DEVICE_NAME_PC`
- `X_RPC_DEVICE_NAME_ANDROID`
- `X_RPC_DEVICE_MODEL_MOBILE`
- `X_RPC_DEVICE_MODEL_PC`
- `X_RPC_DEVICE_MODEL_ANDROID`

一般**不建议更改**本类设置，会影响各项功能，具体说明请看 [🔗源码](https://github.com/Ljzd-PRO/nonebot-plugin-mystool/blob/v1.2.0-beta.1/src/nonebot_plugin_mystool/plugin_data.py) 注释。
