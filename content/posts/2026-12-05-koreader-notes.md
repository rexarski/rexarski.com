---
title: KOReader 配置备忘
date: 2026-12-05T12:00:00-05:00
slug: koreader-notes
description: 从 Kobo Clara Color 换到 Boox Leaf 5C，顺手把 KOReader 的配置整理成一页。
tags:
  - 日日谈
---

> 出掉了用了两年整的 Kobo Clara Color（$139 买的，$110 卖掉），非常保值。
>
> 还是怀念物理按键和 7 寸的大屏幕，然而又不想折腾 sideloading KOReader，所以选择了海淘一款 Boox Leaf 5C。这样既能看漫画又能看文本。说实话，彩屏的效果还是那样，Kaleidoscope 3 效果还是差强人意。

KOReader 的配置之前零零散散写过几篇（[Kobo KOReader 重装]({{< ref "posts/2025-11-16-kobo-koreader-reset.md" >}})、[字典]({{< ref "posts/2025-10-15-dictionary.md" >}})、[Calibre 与 USB]({{< ref "posts/2025-07-26-weekend-problem-solving-session.md" >}})），一直挂在工具箱里当备忘。趁这次换设备，把它们按一次完整重装的顺序串起来。设备是 Kobo Clara Color，其他机型的安装方式见 [官方 Wiki](https://github.com/koreader/koreader/wiki)，后面字典、字体、插件这些步骤大体通用。

## 1. 先备份

重装最怕的是把自己攒的东西一起抹掉，所以第一步永远是备份：**字典**、**笔记/标注**，以及后面会提到的插件和 user patches。备份完再恢复出厂或者覆盖安装。

如果需要彻底重置机器，Kobo 官方有说明：[Manual reset Kobo Clara Colour & Kobo Clara BW](https://help.kobo.com/hc/en-us/articles/18332008301719-Manual-reset-Kobo-Clara-Colour-Kobo-Clara-BW)。

## 2. 安装 KOReader

Kobo 上的安装方式看官方文档 [Installation on Kobo devices](https://github.com/koreader/koreader/wiki/Installation-on-Kobo-devices)。社区里常用的两个入口：

- [One click install package（MobileRead）](https://www.mobileread.com/forums/showpost.php?p=3797095&postcount=1)
- [Install script（MobileRead）](https://www.mobileread.com/forums/showpost.php?p=3797096&postcount=2)

<mark>装好之后用 **OTA** 跟到当前稳定版就行（升级前同样建议备份）。</mark>新版本发布记录在 [KOReader Releases](https://github.com/koreader/koreader/releases)。

## 3. 连电脑：在 Kobo 原生界面开 USB

这是我踩过最久的坑：**必须在 Kobo 原生首页进入 USB 传输模式**，不要在 KOReader 里开 USB。设备上的 **`KoboReader.sqlite`**（macOS 上一般是 `/Volumes/KOBOeReader/.kobo/KoboReader.sqlite`）只有在 **Kobo 系统界面** 连接时才会正常更新；在 KOReader 下连接，这份库更新不完整，Calibre 就可能认不出刚传进去的书。

后面几步都要进隐藏目录，Finder 里用 <kbd>⌘</kbd> + <kbd>⇧</kbd> + <kbd>.</kbd> 切换显示。挂载后常用的几个路径：

| 用途 | 典型路径（卷名因设备而异） |
|------|---------------------------|
| Kobo 书库数据库 | `/Volumes/KOBOeReader/.kobo/KoboReader.sqlite` |
| KOReader 数据根目录 | `/Volumes/KOBOeReader/.adds/koreader/`（其下含 `data/dict/` 等） |
| KOReader 标注等剪贴板导出 | `/Volumes/KOBOeReader/.adds/koreader/clipboard/` |

## 4. 放字典

词典来源：[reader.dict](https://www.reader-dict.com/)（基于 Wiktionary；单语免费，双语一次性付费），以及社区分享的词典包（比如 Reddit 讨论里的 Oxford，版权和来源自行甄别）。

把词典文件放进 KOReader 数据目录下的 **`data/dict/`**，在 Kobo 上就是 `/Volumes/KOBOeReader/.adds/koreader/data/dict/`。具体层级以设备上的实际路径为准，找不到就在终端里 `find` 一下。官方说明：[Dictionary support](https://github.com/koreader/koreader/wiki/Dictionary-support)。

## 5. 放字体，顺手整理书库

KOReader 的字体放进它的 fonts 目录，同样在 `.adds/koreader/` 下面。最近常用的是 [Libron](https://github.com/nicoverbruggen/libron)，更多字体列在[工具箱](/toolbox/#字体)。

书推到阅读器之前，书库本身的质量也会影响阅读体验，这部分交给 Calibre：

- [Calibre 推荐配置与插件 - 雅余](https://yayu.net/4767.html)
- [Cirn09/calibre-do-not-translate-my-path](https://github.com/Cirn09/calibre-do-not-translate-my-path)
- [fugary/calibre-douban](https://github.com/fugary/calibre-douban)
- [DeACSM](https://github.com/Leseratte10/acsm-calibre-plugin)

## 6. 装插件

常驻的三个：

- [ZenOS](https://zen-labs.org/zen-os)
- [ZenPM](https://zen-labs.org/zen-pm)
- [filebrowserplus](https://github.com/patelneeraj/filebrowserplus.koplugin)

可选：

- [Bookends](https://github.com/AndyHazz/bookends.koplugin)
- [Bookshelf](https://github.com/AndyHazz/bookshelf.koplugin)
- [foot-cream](https://github.com/Fank1/foot-cream)

还试过用 [kobo.koplugin](https://ogkevin.github.io/kobo.koplugin/introduction.html) 接 Kobo 的蓝牙翻页器，后来没再用。

## 7. 打 user patches

User patches 放在 `koreader/patches/` 目录，文件名和优先级规则见 [官方说明](https://koreader.rocks/user_guide/#L2-userpatches)。我在用的是 **[omer-faruq/koreader-user-patches](https://github.com/omer-faruq/koreader-user-patches)** 里的 **Book receipt shortcut and lockscreen**，灵感来自 [r/koreader 的这个展示帖](https://www.reddit.com/r/koreader/comments/1osqlxf/show_your_koreader_ui/)。

> **提示**：大版本升级后如果出现奇怪的黑屏或退出卡顿，先查是不是手滑覆盖错了文件；实在不行就干净重装，再一个个把补丁加回来。

## 8. 换张壁纸

最后一步纯属好玩：[电子墨水屏壁纸合集](https://github.com/dmellok/eink-screens)，里面有初代 Pokédex。

---

下一台是 Boox，跑的是 Android，这套流程大概用不上了，但字典、字体和书库这几样应该还能搬过去。
