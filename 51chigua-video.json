[
  {
    "bookSourceComment": "51吃瓜 订阅/书源 v1（2026-12-23 实测制作）\n━━━━━━━━━━━━━━━━━━━━━━━━━━━━\n【站点】51吃瓜，Typecho/Mirages 旧版 HTML，不是 SPA。文章页 /archives/<id>/，主体是照片+配文，视频帖才带 m3u8。\n【地址】当前最新地址 https://peitkd.ywkcoyas.cc（2026-12-23 19:20 发布页 www.sqmxdkuv.cc 核对：线路已轮换，老地址 peitkd.nmokbqch.cc 301 到新地址；主站 51cg1.com，备用 https://nqyyfgdg.dukqtqpl.cc，最新 https://peitkd.ywkcoyas.cc）。\n线路会轮换，失效时去发布页 https://www.sqmxdkuv.cc/ 查新的“最新地址”，把 bookSourceUrl / sourceUrl 改成新地址即可，规则不用改。\n【图片加密】站上所有图片（封面+正文图，pic.ksfwni.cn）都是 AES-128-CBC/NoPadding 加密，key/iv 已内置，用 coverDecodeJs / imageDecode 在 App 内解密，直链在浏览器里打不开是正常的。\n【正文】去掉了顶部广告块 txt-apps、第一段“51吃瓜最新地址”提示段和空的 dplayer 占位；图片的 z/x-image-loader-url 已换成 src；有视频的帖子末尾会附一条 m3u8 播放地址链接。\n【分类】发现页是站上完整分类（2026-12-23 19:20 实测）：首页、今日吃瓜、AI成人短剧，6 组子分类（吃瓜热门 6、娱乐天地 4、黑料事件 8、吃瓜百科 5、51原创 2、官方活动 1），另有路由表里的 51品茶（/category/51by/，站上菜单里没分组显示，单列）；官方活动里的原创招募/分享领现金/百万现金扶持和官方信息那组都不是文章分类，没放。\n【限制】列表里有 2 篇是纯图卡片（无标题），会显示为空标题；详情页站上没有播放量和时长，这两项不编；题材是站上全部标签。\n【未在真机验证】选择器、正文 JS、AES 解密已在 2026-12-23 用真站首页/详情页（288790、289806）本地跑通过，手机上第一次用请先搜一篇、打开看图能不能出，图出不来先在书籍详情里刷新一下。",
    "bookSourceGroup": "51吃瓜,成人",
    "bookSourceName": "51吃瓜",
    "bookSourceType": 0,
    "bookSourceUrl": "https://peitkd.ywkcoyas.cc",
    "bookUrlPattern": "https?://peitkd\\.ywkcoyas\\.cc/archives/\\d+/?",
    "concurrentRate": "1000",
    "coverDecodeJs": "(function(){try{\nfunction mg(b){var x=(b[0]+256)%256;var y=(b[1]+256)%256;var z=(b[2]+256)%256;return (x===255&&y===216)||(x===137&&y===80&&z===78)||(x===71&&y===73&&z===70)||(x===82&&y===73&&z===70);}\nvar enc=null;var isStream=false;\ntry{isStream=(typeof result.read==='function');}catch(e0){}\nif(isStream){\n  var baos=new Packages.java.io.ByteArrayOutputStream();\n  var buf=new Packages.java.lang.String('00000000000000000000000000000000').getBytes();\n  var n=result.read(buf);\n  while(n>0){baos.write(buf,0,n);n=result.read(buf);}\n  enc=baos.toByteArray();\n}else{enc=result;}\nif(!enc||enc.length<8){return enc;}\nif(mg(enc)){return enc;}\nif(enc.length%16!==0){return enc;}\nvar Cipher=Packages.javax.crypto.Cipher;\nvar SKS=Packages.javax.crypto.spec.SecretKeySpec;\nvar IVS=Packages.javax.crypto.spec.IvParameterSpec;\nvar kb=java.base64DecodeToByteArray('ZjVkOTY1ZGY3NTMzNjI3MA==');\nvar vb=java.base64DecodeToByteArray('OTdiNjAzOTRhYmMyZmJlMQ==');\nif(!kb||kb.length!==16||!vb||vb.length!==16){return enc;}\nvar c=Cipher.getInstance('AES/CBC/NoPadding');\nc.init(2,new SKS(kb,'AES'),new IVS(vb));\nvar out=c.doFinal(enc);\nif(out&&mg(out)){return out;}\nreturn enc;\n}catch(e){return result;}})()",
    "customOrder": 1,
    "enabled": true,
    "enabledExplore": true,
    "exploreUrl": "首页::/page/{{page}}/\n今日吃瓜::/category/wpcz/{{page}}/\nAI成人短剧::/category/cbdj/{{page}}/\n吃瓜热门-每日大赛::/category/mrds/{{page}}/\n吃瓜热门-网黄合集::/category/whhj/{{page}}/\n吃瓜热门-吃瓜榜单::/category/mrdg/{{page}}/\n吃瓜热门-瓜友点播::/category/qghj/{{page}}/\n吃瓜热门-热门大瓜::/category/rdsj/{{page}}/\n吃瓜热门-必看大瓜::/category/bkdg/{{page}}/\n娱乐天地-成人视频::/category/ysyl/{{page}}/\n娱乐天地-伦理道德::/category/lldd/{{page}}/\n娱乐天地-精品动漫::/category/jpdm/{{page}}/\n娱乐天地-探花精选::/category/thjx/{{page}}/\n黑料事件-学生校园::/category/xsxy/{{page}}/\n黑料事件-网红黑料::/category/whhl/{{page}}/\n黑料事件-骚男骚女::/category/snsn/{{page}}/\n黑料事件-明星爆料::/category/whmx/{{page}}/\n黑料事件-海外吃瓜::/category/hwcg/{{page}}/\n黑料事件-人人吃瓜::/category/rrcg/{{page}}/\n黑料事件-领导干部::/category/ldcg/{{page}}/\n黑料事件-软萌甜妹::/category/jpll/{{page}}/\n吃瓜百科-竞技吃瓜::/category/sjb/{{page}}/\n吃瓜百科-吃瓜看戏::/category/qubk/{{page}}/\n吃瓜百科-擦边撩骚::/category/dcbq/{{page}}/\n吃瓜百科-性爱技巧::/category/zzs/{{page}}/\n吃瓜百科-吃瓜新闻::/category/cgxw/{{page}}/\n51品茶::/category/51by/{{page}}/\n51原创-原创博主::/category/yczq/{{page}}/\n51原创-51原创短剧::/category/51djc/{{page}}/\n官方活动-往期活动::/category/51hd/{{page}}/",
    "header": "{\"User-Agent\": \"Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/145.0.0.0 Safari/537.36 Edg/145.0.0.0\", \"Accept\": \"text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8\", \"Accept-Language\": \"zh-CN,zh;q=0.9\", \"Referer\": \"https://peitkd.ywkcoyas.cc/\"}",
    "ruleBookInfo": {
      "author": "meta[itemprop=name]@content",
      "coverUrl": "meta[itemprop=image]@content",
      "intro": "@js:(function(){var h=String(result||'');var ps=h.match(/<p[^>]*>([\\s\\S]*?)<\\/p>/gi)||[];for(var i=0;i<ps.length;i++){var tx=ps[i].replace(/<[^>]+>/g,'').replace(/&[^;]+;/g,'').replace(/^\\s+|\\s+$/g,'');if(!tx){continue;}if(tx.indexOf('51吃瓜最新地址')>=0||tx.charCodeAt(0)===55357){continue;}return tx.slice(0,200);}return '';})()",
      "kind": ".dplayer@data-video_type_name",
      "name": "h1@text",
      "tocUrl": ""
    },
    "ruleContent": {
      "content": "@js:(function(){\nvar html=String(result||'');\nfunction removeDiv(h,cls){\n  var re=new RegExp('<div[^>]+class=\"[^\"]*'+cls+'[^\"]*\"[^>]*>','i');\n  var mm=h.match(re);\n  while(mm){\n    var s=mm.index;var i=s+mm[0].length;var depth=1;var end=-1;\n    while(i<h.length){\n      var o=h.indexOf('<div',i);var c=h.indexOf('</div>',i);\n      if(c<0){break;}\n      if(o>=0&&o<c){depth++;i=o+4;}else{depth--;if(depth===0){end=c+6;break;}i=c+6;}\n    }\n    if(end<0){break;}\n    h=h.substring(0,s)+h.substring(end);\n    mm=h.match(re);\n  }\n  return h;\n}\nfunction postContent(h){\n  var m=h.match(/<div[^>]+class=\"[^\"]*\\bpost-content\\b[^\"]*\"[^>]*>/i);\n  if(!m){return '';}\n  var start=m.index+m[0].length;var depth=1;var i=start;var end=-1;\n  while(i<h.length){\n    var o=h.indexOf('<div',i);var c=h.indexOf('</div>',i);\n    if(c<0){break;}\n    if(o>=0&&o<c){depth++;i=o+4;}else{depth--;if(depth===0){end=c;break;}i=c+6;}\n  }\n  if(end<0){return '';}\n  return h.substring(start,end);\n}\nvar pc=postContent(html);\nif(!pc){return '';}\nvar pa=pc.search(/<div[^>]+class=\"[^\"]*post-actions[^\"]*\"[^>]*>/i);\nif(pa>=0){pc=pc.substring(0,pa);}\npc=removeDiv(pc,'txt-apps');\npc=removeDiv(pc,'dplayer');\npc=pc.replace(/<p[^>]*>[\\s\\S]*?51吃瓜最新地址[\\s\\S]*?<\\/p>/i,'');\npc=pc.replace(/<img([^>]*?)\\s(?:z|x)-image-loader-url=\"([^\"]+)\"([^>]*?)>/gi,'<img$1 src=\"$2\"$3>');\npc=pc.replace(/<img([^>]*?)\\sdata-original=\"([^\"]+)\"([^>]*?)>/gi,'<img$1 src=\"$2\"$3>');\npc=pc.replace(/<img([^>]*?)\\sdata-src=\"([^\"]+)\"([^>]*?)>/gi,'<img$1 src=\"$2\"$3>');\nvar mm=html.match(/\"url\":\"(https?:\\\\\\/\\\\\\/[^\"]+\\.m3u8[^\"]*)\"/);\nif(mm){\n  var u=mm[1].replace(/\\\\\\//g,'/');\n  pc=pc+'<p>视频播放地址：<a href=\"'+u+'\">'+u+'</a></p>';\n}\nreturn pc;\n})()",
      "imageDecode": "(function(){try{\nfunction mg(b){var x=(b[0]+256)%256;var y=(b[1]+256)%256;var z=(b[2]+256)%256;return (x===255&&y===216)||(x===137&&y===80&&z===78)||(x===71&&y===73&&z===70)||(x===82&&y===73&&z===70);}\nvar enc=null;var isStream=false;\ntry{isStream=(typeof result.read==='function');}catch(e0){}\nif(isStream){\n  var baos=new Packages.java.io.ByteArrayOutputStream();\n  var buf=new Packages.java.lang.String('00000000000000000000000000000000').getBytes();\n  var n=result.read(buf);\n  while(n>0){baos.write(buf,0,n);n=result.read(buf);}\n  enc=baos.toByteArray();\n}else{enc=result;}\nif(!enc||enc.length<8){return enc;}\nif(mg(enc)){return enc;}\nif(enc.length%16!==0){return enc;}\nvar Cipher=Packages.javax.crypto.Cipher;\nvar SKS=Packages.javax.crypto.spec.SecretKeySpec;\nvar IVS=Packages.javax.crypto.spec.IvParameterSpec;\nvar kb=java.base64DecodeToByteArray('ZjVkOTY1ZGY3NTMzNjI3MA==');\nvar vb=java.base64DecodeToByteArray('OTdiNjAzOTRhYmMyZmJlMQ==');\nif(!kb||kb.length!==16||!vb||vb.length!==16){return enc;}\nvar c=Cipher.getInstance('AES/CBC/NoPadding');\nc.init(2,new SKS(kb,'AES'),new IVS(vb));\nvar out=c.doFinal(enc);\nif(out&&mg(out)){return out;}\nreturn enc;\n}catch(e){return result;}})()",
      "imageStyle": "FULL",
      "nextContentUrl": "",
      "replaceRegex": ""
    },
    "ruleExplore": {
      "author": "meta[itemprop=name]@content",
      "bookList": "article[itemscope]",
      "bookUrl": "a@href",
      "coverUrl": ".blog-background@x-bg-loader-url||.blog-background@z-bg-loader-url",
      "intro": ".post-card-title@text",
      "kind": "",
      "name": ".post-card-title@text"
    },
    "ruleSearch": {
      "author": "meta[itemprop=name]@content",
      "bookList": "article[itemscope]",
      "bookUrl": "a@href",
      "coverUrl": ".blog-background@x-bg-loader-url||.blog-background@z-bg-loader-url",
      "intro": ".post-card-title@text",
      "kind": "",
      "name": ".post-card-title@text"
    },
    "ruleToc": {
      "chapterList": "@js:(function(){\nvar html=String(result||'');\nvar m=html.match(/itemprop=\"url mainEntityOfPage\" content=\"([^\"]+)\"/);\nvar path=m?m[1]:'';\nvar base='';\ntry{base=String(source.bookSourceUrl||'').replace(/\\/+$/,'');}catch(e){}\nvar url='';\nif(path){\n  if(path.indexOf('http')===0){url=path;}\n  else{url=base+path;}\n}else{\n  try{url=String(baseUrl||'');}catch(e){url='';}\n}\nif(!url){return [];}\nreturn [{title:'正文',url:url}];\n})()",
      "chapterName": "title",
      "chapterUrl": "url"
    },
    "searchUrl": "/search/{{key}}/{{page}}/"
  }
]