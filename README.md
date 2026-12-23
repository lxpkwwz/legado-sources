# Legado 阅读源

Legado 3.0（LegadoTeam/legado）用的书源 / 订阅源，网络导入链接长期有效，更新只改文件，链接不变。

## 51吃瓜

| 文件 | 类型 | 导入方式 | 链接 |
| --- | --- | --- | --- |
| `51chigua-book.json` | 书源（主力） | 阅读 → 我的 → 书源管理 → 网络导入 | https://raw.githubusercontent.com/lxpkwwz/legado-sources/main/51chigua-book.json |
| `51chigua-rss.json` | 订阅源（仅文字） | 阅读 → 订阅源 → 导入 | https://raw.githubusercontent.com/lxpkwwz/legado-sources/main/51chigua-rss.json |

51吃瓜是文章/论坛站，照片+配文是主体，视频只是部分帖子带 m3u8，更适合阅读而不是视频 App。

站上所有图片（封面+正文图，pic.ksfwni.cn）都是 AES-128-CBC/NoPadding 加密，直链在浏览器里也打不开。书源用 `coverDecodeJs` / `imageDecode` 在 App 内解密。订阅源没有图片解密字段，所以订阅源版只能看文字和标题，图片打不开，别当主力用。

当前源地址是 2026-12-23 核对的最新地址 https://peitkd.nmokbqch.cc（备用 https://nqyyfgdg.dukqtqpl.cc）。线路会轮换，失效时去发布页 https://www.sqmxdkuv.cc/ 查新的“最新地址”，只改源地址即可，规则不用改。

正文已去掉顶部广告块、第一段“最新地址”提示段和空的播放器占位，图片懒加载地址已换成 src，有视频的帖子末尾附一条 m3u8 播放地址链接。列表里有 2 篇纯图卡片无标题，详情页站上没有播放量和时长。
