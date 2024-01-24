# 📲 网络请求设备信息 `class DeviceConfig`

将你要修改的字段增加到 nonebot 目录下的 `data/nonebot-plugin-mystool/.env` 或环境变量中

> [!NOTE]
> `>=v1.0.0, <v2.0.0` 插件配置包含于 `plugin_data.json` \
> `< v1.0.0` 插件配置文件为 `pluginConfig.json`

> [!WARNING]
> `.env` 文件内容为 dotenv 格式，参考如下：
> - 为 `<KEY>=<VALUE>` 的键值对格式，中间没有空格
> - 以 `MYSTOOL_` 开头
> - 键 `<KEY>` 的所有字符都需要是大写
> - 用 `__` 来指定子选项, 例如 `MYSTOOL_SALT_CONFIG__SALT_IOS` 相当于 `salt_config.SALT_IOS`
> - `.env` 文件内可能还有 nonebot 配置项或其他插件/适配器配置项，它们并不冲突
> - 通常 nonebot 目录下的 `.env` 还导入了 `.env.prod` 或 `.env.dev`，你也可以写入这些文件
> - 所有配置选项都是可选的

参考样例：

```dotenv
MYSTOOL_SALT_CONFIG__SALT_IOS=9ttJY72HxbjwWRNHJvn0n2AYue47nYsK
MYSTOOL_SALT_CONFIG__SALT_ANDROID=BIPaooxbWZW02fGHZL1If26mYCljPgst
```

---

除了以下项:

- `X_RPC_DEVICE_NAME_MOBILE`
- `X_RPC_DEVICE_NAME_PC`
- `X_RPC_DEVICE_NAME_ANDROID`
- `X_RPC_DEVICE_MODEL_MOBILE`
- `X_RPC_DEVICE_MODEL_PC`
- `X_RPC_DEVICE_MODEL_ANDROID`

> [!WARNING]
> 一般**不建议更改**本类设置，会影响各项功能，具体说明请看 [🔗源码](https://github.com/Ljzd-PRO/nonebot-plugin-mystool/blob/v2.0.0-beta.1/src/nonebot_plugin_mystool/model/config.py) 注释。
