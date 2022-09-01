# 配置说明

本页包含插件各项配置的说明

## 全局配置 `class Config`

### ENCODING

#### 说明
文件读写编码

#### 默认值
`"utf-8"`

### MAX_USER

#### 说明
支持最多用户数

#### 默认值
`10`

- - -

### COMMAND_START

#### 说明
插件内部命令头(若为""空字符串则不启用)

#### 默认值
`""`

### PLUGIN_NAME

#### 说明
插件名(为模块名字，或于plugins目录手动加载时的目录名)

#### 默认值
`"nonebot-plugin-mystool"`

### LOG_HEAD

#### 说明
日志开头字符串(只有把插件放进plugins目录手动加载时才需要设置)

#### 默认值
`""`

- - -

### LOG_SAVE

#### 说明
是否输出日志到文件(将会输出NoneBot全部日志)

#### 默认值
`True`

### LOG_PATH

#### 说明
日志保存路径

#### 默认值
`PATH / "mystool.log`

### LOG_ROTATION

#### 说明
日志保留时长(需要按照格式设置)

#### 默认值
`"1 week"`