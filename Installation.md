# 🛠️ 部署与安装

> 如果您已经配置好 NoneBot2，可跳过前面的安装步骤

## 1. 部署 NoneBot2 机器人

📖 查阅官方文档:
- https://v2.nonebot.dev
- https://v2.nonebot.dev/docs/quick-start

## 2. 部署 go-cqhttp

📖 查阅官方文档: https://docs.go-cqhttp.org/guide/quick_start.html#基础教程

## 3. 安装 OneBot V11 协议适配器 以及配置连接

📖 查阅官方文档:
- https://onebot.adapters.nonebot.dev/docs/guide/installation
- https://onebot.adapters.nonebot.dev/docs/guide/setup

## 4. 安装本插件

关于插件名 `nonebot-plugin-mystool` 中的下划线 `_` 与 `-` 的区别：  
安装命令可以使用下划线 `_` 或者 `-`，例如 `nonebot-plugin-mystool`  
但是在配置文件中需要使用下划线 `_`，例如 `nonebot_plugin_mystool`

### 方法一、通过脚手架

#### 安装

```bash
nb plugin install nonebot-plugin-mystool
```

#### 卸载

```bash
nb plugin uninstall nonebot-plugin-mystool
```

### 方法二、通过 PyPI

#### 安装

1. 终端使用命令

    ```bash
    pip install nonebot-plugin-mystool
    ```

2. 修改机器人目录的 `pyproject.toml` 文件

    ```toml
    # ...
    [tool.nonebot]
    # ...
    plugins = []
    # ...
    ```
    
    ⬇️ 在 `[tool.nonebot] plugins` 中添加 `"nonebot_plugin_mystool"` ⬇️
    
    ```toml
    # ...
    [tool.nonebot]
    # ...
    plugins = ["nonebot_plugin_mystool"]
    # ...
    ```

#### 卸载

1. 终端使用命令

    ```bash
    pip uninstall nonebot-plugin-mystool
    ```

2. 修改机器人目录的 `pyproject.toml` 文件

    ```toml
    # toml
    [tool.nonebot]
    plugins = ["nonebot_plugin_mystool"]
    ```

    ⬇️ 在 `[tool.nonebot] plugins` 中删除 `"nonebot_plugin_mystool"` ⬇️
    
    ```toml
    # toml
    [tool.nonebot]
    plugins = []
    ```
   
### 方法三、下载源代码放入指定目录

#### 安装

##### 1. 下载源代码

- 可通过GitHub项目页面的 Code 按钮可下载主分支（一般情况下和发行版差别不大）源代码的压缩包，或使用以下链接下载：  
    https://github.com/Ljzd-PRO/nonebot-plugin-mystool/archive/refs/heads/stable.zip  
    下载 `dev` 分支的源代码压缩包（一般情况下是处于开发状态的分支，有最新修改但不稳定）：  
    https://github.com/Ljzd-PRO/nonebot-plugin-mystool/archive/refs/heads/dev.zip

- 可通过 git 命令克隆仓库：
    ```bash
    git clone https://github.com/Ljzd-PRO/nonebot-plugin-mystool.git
    ```
    切换至 dev 分支（一般情况下是处于开发状态的分支，有最新修改但不稳定）：
    ```bash
    git checkout dev
    ```

- 可在 [release](https://github.com/Ljzd-PRO/nonebot-plugin-mystool/releases) 页面下载发行版源代码压缩包（与 PyPI 代码相同）   
    找到你需要的版本，在 Assets 下点击 `Source code (zip)` 下载

##### 2. 修改机器人目录的 `pyproject.toml` 文件  

设置好 `[tool.nonebot] plugin_dirs`，如果默认已经指定了目录，可跳过此步骤

```toml
# toml
[tool.nonebot]
plugins = []
plugin_dirs = ["src/plugins"]
```

在 `[tool.nonebot] plugins` 中添加 `"nonebot_plugin_mystool"`

```toml
# toml
[tool.nonebot]
plugins = ["nonebot_plugin_mystool"]
plugin_dirs = ["src/plugins"]
```

##### 3. 将源代码放入指定目录

将插件项目目录下的 `src/nonebot_plugin_mystool` 源代码目录放入机器人工作目录下的 `src/plugins` 目录中

如果你在上一步指定了其他目录，请放入相应的目录

#### 卸载

1. 撤销安装操作的第 2 步，即在机器人目录的 `pyproject.toml` 文件中删除 `"nonebot_plugin_mystool"`，并保存  
    修改机器人目录的 `pyproject.toml` 文件

    ```toml
    # toml
    [tool.nonebot]
    plugins = ["nonebot_plugin_mystool"]
    ```

    ⬇️ 在 `[tool.nonebot] plugins` 中删除 `"nonebot_plugin_mystool"` ⬇️
    
    ```toml
    # toml
    [tool.nonebot]
    plugins = []
    ```
2. 删除机器人工作目录下的 `src/plugins/nonebot_plugin_mystool` 目录

## 6. 启动机器人

在机器人工作目录下，执行

```bash
nb run
```
