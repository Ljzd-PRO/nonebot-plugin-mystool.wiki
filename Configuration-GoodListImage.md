# 📂 商品信息图片生成 `class GoodListImage`

在源码 [`config.py`](https://github.com/Ljzd-PRO/nonebot-plugin-mystool/blob/100a7f5e8ab965bed4624e2866bc88730c79013d/src/nonebot_plugin_mystool/config.py#L72) 中更改

- 位置:

```python
class GoodListImage(BaseModel, extra=Extra.ignore):
```

---

除了 `FONT_PATH` \
一般不需要更改本类设置，具体说明请看源码注释。

在缺少字体的时候插件从 GitHub 下载开源字体 \
Source Han Sans 思源黑体 \
https://github.com/adobe-fonts/source-han-sans
