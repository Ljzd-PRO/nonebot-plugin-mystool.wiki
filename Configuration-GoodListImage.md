# 📂 商品信息图片生成 `class GoodListImageConfig`

在 nonebot 目录下 `data/nonebot-plugin-mystool/configV2.json` 中的 `good_list_image_config` 更改

> [!NOTE]
> `>=v1.0.0, <v2.0.0` 插件配置包含于 `plugin_data.json` \
> `< v1.0.0` 插件配置文件为 `pluginConfig.json`

---

## `FONT_PATH`
一般不需要更改本类设置，具体说明请看 [🔗源码](https://github.com/Ljzd-PRO/nonebot-plugin-mystool/blob/v2.0.0-beta.1/src/nonebot_plugin_mystool/model/config.py) 注释。

在缺少字体的时候插件从 GitHub 下载开源字体 \
Source Han Sans 思源黑体 \
https://github.com/adobe-fonts/source-han-sans

## `MULTI_PROCESS`
是否用多进程生成商品图片，以充分利用 CPU 资源。

默认值为 `true`，即使用多进程。

如果插件在生成图片的时候崩溃或者生成失败，可以尝试关闭该选项，即设为 `false`。