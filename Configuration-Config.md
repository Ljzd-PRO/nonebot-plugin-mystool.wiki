# ⚙️ 全局配置 `class Config`

在源码 [`config.py`](https://github.com/Ljzd-PRO/nonebot-plugin-mystool/blob/main/src/nonebot-plugin-mystool/config.py) 中更改

- 位置:

```python
class Config(BaseModel, extra=Extra.ignore):
```

---

## ENCODING

### 说明

文件读写编码。

**一般不需要更改。**

### 默认值

`"utf-8"`

---

## MAX_USER

### 说明

最多支持的 QQ 用户数量。

防止用户过多，导致风控。

### 默认值

`10`

---

## ADD_FRIEND_ACCEPT

### 说明

是否自动同意好友申请。

### 默认值

`True`

---

## COMMAND_START

### 说明

插件内部命令头(若为 `""` 空字符串则不启用)。

如果你有安装其他插件，并且存在冲突的命令，例如其他插件和本插件都有 `/登录` 命令 \
那么你需要设置该选项，例如你可以设置为 `"mt "`，然后本插件所有的命令都需要有`/mt `的开头

例如 `/mt 登录`、`/mt 商品` ...

> 此处使用了 NoneBot2 默认命令开头符号 `/`

### 默认值

`""`

---

## PLUGIN_NAME

### 说明

插件名(为模块名字，或于 plugins 目录手动加载时的目录名)。

如果你是使用 [📃 脚手架或者 PyPI 安装](Installation) 的，则不需要更改。

### 默认值

`"nonebot_plugin_mystool"`

---

**⬇️ 以下是 日志相关 设置 ⬇️**

---

## LOG_HEAD

### 说明

日志开头字符串(若为 `""` 空字符串则不启用)。

**只有把插件放进 plugins 目录手动加载时才需要设置** \
因为插件于 plugins 目录加载时，输出的日志不会有插件名称的标记，容易与其他插件的日志混淆

如果要使用本项设置的话，一个样例是 `"mysTool: "`

### 默认值

`""`

---

## LOG_SAVE

### 说明

是否输出日志到文件。

**若插件于 plugins 目录加载时，需要设置 [📃LOG_HEAD](#LOG_HEAD) 才能筛选出本插件的日志并保存**

开启可以方便以后出错了排查问题 \
关闭也问题不大

### 默认值

`True`

---

## LOG_PATH

### 说明

日志保存路径。

`PATH` 定义:

```python
# ROOT_PATH 为机器人根目录
ROOT_PATH / "data" / "nonebot-plugin-mystool"
```

与上一项配置有关。

### 默认值

`PATH / "mystool.log`

---

## LOG_ROTATION

### 说明

日志保留时长(需要按照格式设置)。

与上一项配置有关。

- 格式要求(数据类型):

```python
Union[str, int, datetime.time, datetime.timedelta, loguru.RotationFunction]
```

如果你不了解以上格式信息，可以直接效仿默认值来写。

### 默认值

`"1 week"`

---

**⬆️ 以上是 日志相关 设置 ⬆️**

---

## NTP_SERVER

### 说明

NTP 服务器地址，用于获取网络时间。

获取网络时间是为了校准时间，防止因为时间误差导致米游币商品兑换失败。

**一般不需要更改。**

### 默认值

`"ntp.aliyun.com"`

---

## MAX_RETRY_TIMES

### 说明

网络请求失败后最多重试次数。

**一般不需要更改。**

### 默认值

`5`

---

**⬇️ 以下是 冷却、超时时间 设置 ⬇️**

---

## SLEEP_TIME

### 说明

任务操作冷却时间(如米游币任务)。

- 单位: 秒

如果你担心风控，可以设置为较长的时间

### 默认值

`5`

---

## SLEEP_TIME_RETRY

### 说明

网络请求出错的重试冷却时间。

- 单位: 秒

**一般不需要更改。**

### 默认值

`3`

---

## TIME_OUT

### 说明

网络请求超时时间(若为 `None` 则不启用)

- 单位: 秒

**一般不需要更改。**

### 默认值

`None`

---

**⬆️ 以上是 冷却、超时时间 设置 ⬆️**

---

## GITHUB_PROXY

### 说明

GitHub 代理加速服务器(若为 `""` 空字符串则不启用)。

用于在缺少字体的时候从 GitHub 下载开源字体 \
Source Han Sans 思源黑体 \
https://github.com/adobe-fonts/source-han-sans

**一般不需要更改。**

### 默认值

`"https://ghproxy.com/"`

---

## SIGN_TIME

### 说明

每日自动签到和米游社任务的定时任务执行时间，格式为 `HH:MM` (时:分)

**建议改一个时间，降低风控概率**

### 默认值

`"00:30"`

---

## EXCHANGE_THREAD

### 说明

米游币商品兑换线程数。

为了应对网络问题，采用了异步多线程。

**一般不需要更改。**

### 默认值

`3`

---

**⬇️ 以下是 DS salt 设置 ⬇️**

---

## SALT_IOS

### 说明

生成 iOS 设备的网络请求 Headers 中 DS 所需的 salt。

**只有米哈游 salt 变动时需要更改。**

### 默认值

`"YVEIkzDFNHLeKXLxzqCA9TzxCpWwbIbk"`

---

## SALT_ANDROID

### 说明

生成安卓设备的网络请求 Headers 中 DS 所需的 salt。

**只有米哈游 salt 变动时需要更改。**

**一般不需要更改。**

### 默认值

`"n0KjuIrKgLHh08LWSCYP0WXlVXaYvV64"`

---

## SALT_DATA

### 说明

传入 网络请求的 content 生成安卓设备的网络请求 Headers 中 DS 所需的 salt。

**只有米哈游 salt 变动时需要更改。**

**一般不需要更改。**

### 默认值

`"t0qEgfub6cvueAPgR5m9aQWWVciEer7v"`

---

## SALT_PARAMS

### 说明

传入 url参数 生成安卓设备的网络请求 Headers 中 DS 所需的 salt。

**只有米哈游 salt 变动时需要更改。**

**一般不需要更改。**

### 默认值

`"xV8v4Qu54lUKrEYFZkJhB8cuOh9Asafs"`