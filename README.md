# 码艺字体集 · 维吾尔语字体包

本仓库收录 **86 款维吾尔语（阿拉伯字母）字体**，全部来自 **UKIJ** 字体项目，按 **LGPL** 分发。
字体文件为原样副本（未修改），效果图（`images/`，420×180）由脚本用对应字体渲染生成。

## 目录

```
fonts/       字体文件（86 个 ttf）
images/      效果图（<字体名>-poster.jpg，86 张）
data.json    清单（文件名 / 显示名 / 授权 / 效果图）
```

## 授权

字体内部的 `name` 表把许可证标注为 **LGPL**，许可地址：<http://www.gnu.org/licenses/lgpl.html>。
本仓库据此分发，并附上 [LGPL-3.0 许可证全文](./LICENSE-LGPL-3.0.txt)。字体版权归 UKIJ 原作者所有。

> 如果你要再分发或修改这些字体，请遵守 LGPL 的相应条款；商用前请自行确认授权。

## 用法

本仓库是「码艺字体集」页面的字体来源之一，页面通过下面这样的配置接入：

```json
{
  "repo": "Ali520Z/mayi-fonts",
  "branch": "main",
  "dir": "fonts",
  "label": "维吾尔语",
  "license": "LGPL",
  "images": "images",
  "home": "https://github.com/Ali520Z/mayi-fonts"
}
```

也可以直接按 `data.json` 里的文件名取用：`https://raw.githubusercontent.com/Ali520Z/mayi-fonts/main/fonts/<文件名>`。
