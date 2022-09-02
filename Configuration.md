# 配置说明

本页包含插件各项配置的说明

## 全局配置 `class Config`

在源码 [`config.py`](https://github.com/Ljzd-PRO/nonebot-plugin-mysTool/blob/main/src/nonebot-plugin-mystool/config.py) 中更改

- 位置:

```python
class Config(BaseModel, extra=Extra.ignore):
```

---

### ENCODING

#### 说明

文件读写编码

**一般不需要更改。**

#### 默认值

`"utf-8"`

---

### MAX_USER

#### 说明

最多支持的 QQ 用户数量

防止用户过多，导致风控

#### 默认值

`10`

---

### COMMAND_START

#### 说明

插件内部命令头(若为 `""` 空字符串则不启用)。

如果你有安装其他插件，并且存在冲突的命令，例如其他插件和本插件都有 `/登录` 命令 \
那么你需要设置该选项，例如你可以设置为 `"mt "`，然后本插件所有的命令都需要有`/mt `的开头

例如 `/mt 登录`、`/mt 商品` ...

> 此处使用了 NoneBot 默认命令开头符号 `/`

#### 默认值

`""`

---

### PLUGIN_NAME

#### 说明

插件名(为模块名字，或于 plugins 目录手动加载时的目录名)。

如果你是使用 [📃 脚手架或者 PyPI 安装](Installation) 的，则不需要更改。

#### 默认值

`"nonebot-plugin-mystool"`

---

### LOG_HEAD

#### 说明

日志开头字符串(若为 `""` 空字符串则不启用)。

只有把插件放进 plugins 目录手动加载时才需要设置 \
因为插件于 plugins 目录加载时，输出的日志不会有插件名称的标记，容易与其他插件的日志混淆

如果要使用本项设置的话，一个样例是 `"mysTool: "`

#### 默认值

`""`

---

### LOG_SAVE

#### 说明

是否输出日志到文件(将会输出 NoneBot 全部日志)。

开启可以方便以后出错了排查问题。

关闭也问题不大。

#### 默认值

`True`

---

### LOG_PATH

#### 说明

日志保存路径。

与上一项配置有关。

#### 默认值

`PATH / "mystool.log`

---

### LOG_ROTATION

#### 说明

日志保留时长(需要按照格式设置)。

与上一项配置有关。

- 格式要求(数据类型):

```python
Union[str, int, datetime.time, datetime.timedelta, loguru.RotationFunction]
```

如果你不了解以上格式信息，可以直接效仿默认值来写。

#### 默认值

`"1 week"`

---

### NTP_SERVER

#### 说明

NTP 服务器地址，用于获取网络时间。

获取网络时间是为了校准时间，防止因为时间误差导致米游币商品兑换失败。

**一般不需要更改。**

#### 默认值

`"ntp.aliyun.com"`

---

### MAX_RETRY_TIMES

#### 说明

网络请求失败后最多重试次数。

**一般不需要更改。**

#### 默认值

`5`

---

### SLEEP_TIME

#### 说明

任务操作冷却时间(如米游币任务)。

- 单位: 秒

如果你担心风控，可以设置为较长的时间

#### 默认值

`5`

---

### SLEEP_TIME_RETRY

#### 说明

网络请求出错的重试冷却时间。

- 单位: 秒

**一般不需要更改。**

#### 默认值

`3`

---

### TIME_OUT

#### 说明

网络请求超时时间(若为 `None` 则不启用)

- 单位: 秒

**一般不需要更改。**

#### 默认值

`None`

---

### GITHUB_PROXY

#### 说明

GitHub 代理加速服务器(若为 `""` 空字符串则不启用)。

用于在缺少字体的时候从 GitHub 下载开源字体  \
Source Han Sans 思源黑体 \
https://github.com/adobe-fonts/source-han-sans

**一般不需要更改。**

#### 默认值

`"https://ghproxy.com/"`

---

### SIGN_TIME

#### 说明

每日自动签到和米游社任务的定时任务执行时间，格式为 `HH:MM` (时:分)

**建议改一个时间，降低风控概率**

#### 默认值

`"00:35"`

---

### EXCHANGE_THREAD

#### 说明

米游币商品兑换线程数。

为了应对网络问题，采用了异步多线程。

**一般不需要更改。**

#### 默认值

`3`

## 商品信息图片生成 `class GoodListImage`

在源码 [`config.py`](https://github.com/Ljzd-PRO/nonebot-plugin-mysTool/blob/main/src/nonebot-plugin-mystool/config.py) 中更改

- 位置:

```python
class GoodListImage(BaseModel, extra=Extra.ignore):
```

除了 `FONT_PATH` \
一般不需要更改本类设置，具体说明请看源码注释。

在缺少字体的时候插件从 GitHub 下载开源字体 \
Source Han Sans 思源黑体 \
https://github.com/adobe-fonts/source-han-sans

## 网络请求设备信息 `class DeviceConfig`

在源码 [`config.py`](https://github.com/Ljzd-PRO/nonebot-plugin-mysTool/blob/main/src/nonebot-plugin-mystool/config.py) 中更改

- 位置:

```python
class DeviceConfig(BaseModel, extra=Extra.ignore):
```

除了以下项:

- `X_RPC_DEVICE_NAME_MOBILE`
- `X_RPC_DEVICE_NAME_PC`
- `X_RPC_DEVICE_NAME_ANDROID`
- `X_RPC_DEVICE_MODEL_MOBILE`
- `X_RPC_DEVICE_MODEL_PC`
- `X_RPC_DEVICE_MODEL_ANDROID`

一般**不建议更改**本类设置，会影响各项功能，具体说明请看源码注释。
