# 码艺字体集 · 维吾尔语字体包

本仓库收录 **107 款维吾尔语（阿拉伯字母）字体**，按来源分三组：

| 组 | 数量 | 授权 | 说明 |
| --- | --- | --- | --- |
| UKIJ 系列 | 86 | **LGPL** | 字体 `name` 表标注 LGPL，<http://www.gnu.org/licenses/lgpl.html> |
| ALKATIP 系列 | 20 | **未附授权说明** | 字体元数据里 `license` 为 `not included.` 或空 |
| Noto Kufi Arabic | 1 | **OFL-1.1** | Google Fonts 开源字体 |

字体文件为原样副本（未修改），效果图（`images/`，420×180）由脚本以文本
`ياخشىلىققا سەۋەب كەتمەس` 用对应字体渲染生成。

## 目录

```
fonts/       字体文件（107 个 ttf）
images/      效果图（<字体名>-poster.jpg，107 张）
data.json    清单（文件名 / 显示名 / 授权 / 效果图）
```

## 授权说明

- **UKIJ**：字体内部标注 LGPL，本仓库附 [LGPL-3.0 全文](./LICENSE-LGPL-3.0.txt)，按 LGPL 分发。
- **Noto Kufi Arabic**：SIL Open Font License 1.1。
- **ALKATIP**：字体文件内**没有附带许可证文本**。本仓库按仓库所有者（字体收集者）的要求收录，
  仅用于其个人字体站展示与下载；**如权利人提出异议，将立即移除**。使用前请自行确认授权。

字体版权归各原作者所有。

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

也可以直接取用：`https://raw.githubusercontent.com/Ali520Z/mayi-fonts/main/fonts/<文件名>`。
