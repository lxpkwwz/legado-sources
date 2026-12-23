# Legado 阅读源

Legado 3.0（LegadoTeam/legado）用的书源 / 订阅源，网络导入链接长期有效，更新只改文件，链接不变。

## 51吃瓜

| 文件 | 类型 | 导入方式 | 链接 |
| --- | --- | --- | --- |
| `51chigua-book.json` | 书源（主力，图文） | 阅读 → 我的 → 书源管理 → 网络导入 | https://raw.githubusercontent.com/lxpkwwz/legado-sources/main/51chigua-book.json |
| `51chigua-video.json` | 视频源（只播视频） | 阅读 → 我的 → 书源管理 → 网络导入 | https://raw.githubusercontent.com/lxpkwwz/legado-sources/main/51chigua-video.json |
| `51chigua-rss.json` | 订阅源（仅文字） | 阅读 → 订阅源 → 导入 | https://raw.githubusercontent.com/lxpkwwz/legado-sources/main/51chigua-rss.json |

51吃瓜是文章/论坛站，照片+配文是主体，视频只是部分帖子带 m3u8，更适合阅读而不是视频 App。

站上所有图片（封面+正文图，pic.ksfwni.cn）都是 AES-128-CBC/NoPadding 加密，直链在浏览器里也打不开。书源用 `coverDecodeJs` / `imageDecode` 在 App 内解密。订阅源没有图片解密字段，所以订阅源版只能看文字和标题，图片打不开，别当主力用。

当前源地址是 2026-12-23 核对的最新地址 https://peitkd.nmokbqch.cc（备用 https://nqyyfgdg.dukqtqpl.cc）。线路会轮换，失效时去发布页 https://www.sqmxdkuv.cc/ 查新的“最新地址”，只改源地址即可，规则不用改。

正文已去掉顶部广告块、第一段“最新地址”提示段和空的播放器占位，图片懒加载地址已换成 src，有视频的帖子末尾附一条 m3u8 播放地址链接。列表里有 2 篇纯图卡片无标题，详情页站上没有播放量和时长。

## 分类（发现页）

按站上菜单原样做的，一共 30 个入口：首页、今日吃瓜、AI成人短剧，6 组子分类（吃瓜热门 6、娱乐天地 4、黑料事件 8、吃瓜百科 5、51原创 2、官方活动 1），再加路由表里有的 51品茶（站上菜单里没分组显示，单列）。官方活动里的原创招募、分享领现金、百万现金扶持和官方信息那组都不是文章分类，没放。

2026-12-23 19:20 补分类时顺带发现线路轮换了：老地址 peitkd.nmokbqch.cc 已 301 到新地址 peitkd.ywkcoyas.cc，三个源的地址都已换成新的，分类页 29 个都实测过（每个 200 且有文章）。

## 为什么视频要单独一个源

玉兔、番号这些视频源的播放按钮是这么来的：书源类型是视频（bookSourceType 4），目录里的章节地址就是 m3u8，内容规则直接返回这个地址，阅读打开就进视频播放器。阅读是按源类型决定进文字阅读器还是视频播放器的，不是按章节，所以一个书源里混图文第 1 章和视频第 2 章行不通：设成文字源，视频章只会显示成链接；设成视频源，图文章会被当成视频地址播不出来。

所以 51吃瓜拆成两个源：书源版看图文（文字+图片），视频源版只播视频（目录只有一章“视频”，没有视频的帖子没有章节）。两个源的搜索和分类是一样的，同一个帖子想看图进书源版，想看视频进视频源版。

## 视频源的详情里也能看图文

视频源的简介规则返回的是整篇图文（`<usehtml>` 格式），不是一句话简介。打开视频源的帖子，上面是播放器，下面就是正文和图片，边播边看，不用再切回书源版。图片走源的图片解密，和书源版同一套（`imageDecode` 和 `coverDecodeJs` 都是同一段 AES 解密）。这是阅读视频播放器自带的功能（`VideoPlayerActivity.showBookIntro`：`<usehtml>` 开头的简介按 HTML 渲染，图片走带源标识的 Glide 加载），不是外挂。简介出不来时只退回第一段文字，不影响播放。
