# Standard of Taste 背后的调研

*Siqi (Bob) Wang · [English](research.md) · 除特别注明外，来源均于 2026-10-27 打开核实*

这份笔记整理了这个产品最初所依据的调研，也写明了它的局限。笔记写于 2026 年秋天，当时的产品要求用户先提供播放记录。后来产品改变了：用户现在只需要输入一首歌，不再需要任何记录（见[案例](case-study.zh.md)）。下面的市场调研以文中标注的日期为准。

## 一、市场：现有产品已经做到了什么

品味变了的人会发现，应用对他们的认识总是慢半拍，而且他们已经呼吁了很多年。Spotify 社区里有一条「重置品味档案」的建议，2016 年发布，获得了 5,889 个赞，Spotify 在 2020 年把它标为「暂不考虑」（[Spotify 社区](https://community.spotify.com/t5/Live-Ideas/Profile-Reset-Taste-Profile-History/idi-p/1283748)）。2026 年 9 月，Spotify 开始允许美国的 Premium 用户把首页推荐从不再符合他们品味的内容上调开（[Spotify 新闻室，2026-09-23](https://newsroom.spotify.com/2026-09-23/taste-profile-shape-home-feed/)）。

回顾过去依然有价值，它的价值在于回忆。Wrapped 2025 在上线后的 24 小时里有超过两亿名活跃用户，被分享了五亿多次（[TechCrunch，2025-12-04](https://techcrunch.com/2025/12/04/spotify-says-wrapped-2025-is-its-biggest-yet-with-200m-users-in-its-first-day)）。这推翻了我早先的一个看法，即过去的品味没有价值。更合理的做法是，过去作为记录保留下来，对「现在的你」的描述则跟着当下的收听走。

用几句话概括一个人的品味，已经算不上新鲜。Spotify 的品味档案（Taste Profile）会给用户看一段对其品味的简短解读，并允许用户修改（[Spotify 新闻室](https://newsroom.spotify.com/2026-09-23/taste-profile-shape-home-feed/)；[Music Business Worldwide，2026-03-16](https://www.musicbusinessworldwide.com/spotify-to-let-users-edit-the-algorithm-behind-their-personalized-recommendations-with-taste-profile)）。公开资料没有说明的是，这段解读的每一条是否指向背后的播放记录，用户又能否和它争论。这个产品就落在这片空白里。

只靠曲风名称，描述不了一个人的品味。一项超过两千人参与的调查发现，知道一个人喜欢哪些曲风，并不足以描述他的音乐品味（[Frontiers，2023-06-07](https://www.frontiersin.org/news/2023/06/07/taste-music-genres-subgenres)）。用 AI 做音乐已经是大众行为（Suno 自称有一亿用户，这是公司口径，未经审计：[Contrary Research](https://research.contrary.com/company/suno)），各类提示词指南都说，问题出在描述这一步。由于找不到创作者本人的说法，这群人目前只算次要用户。

2026 年 12 月 1 日的一次补充扫描发现，回顾播放记录的产品已经很拥挤：有 Wrapped，有覆盖全部历史的回顾，有统计网站，有读取同一份导出文件的浏览器工具，还有吐槽歌单的 AI。讲歌曲故事的产品也已经出现：Spotify 的 About the Song（测试版，2026 年 2 月）在播放界面里放了简短的故事卡片（[Spotify Newsroom](https://newsroom.spotify.com/2026-02-06/about-the-song-beta/)）；网易云音乐自己在 2022 年的报告里说，将近一半的用户会一边听歌一边看评论区（[蓝鲸财经](https://www.lanjinger.com/d/199129)）。这些卡片从歌曲出发，每个人看到的都一样。这次扫描没有找到任何一个产品是从听众自己的记录出发、并且留下他回答过的内容的，写这份笔记时，这个产品就落在这个位置上。

## 二、我自己试用得到的结论

早期的每一版我都用自己的播放记录试过，其中有两个发现一直沿用到现在。

第一，一首歌背后的故事能吸引我读下去，对我听歌习惯的总结却做不到。现在排在产品最前面的就是这个故事。

第二，关于一首歌的说法会引人去猜，横跨许多艺人的规律则不会。我按「会不会让读者感兴趣」给一份记录里的十几条真实说法做标记，结果选中的全都和某一首歌有关，否掉的全都是横跨许多艺人或许多专辑的规律。

## 三、仍然存在的空白

这次调研里没有人说过，他们想要用语言描述自己的品味；说不出来这一点有证据支持，想要说出来这一点没有。我们也没有听到任何一位用 AI 做音乐的人亲口讲述自己的情况。第二部分的证据大多是我自己的反应，所以它只能决定这个产品对我来说够不够好，并不能证明这些结论对其他人也成立。由于我的工具打不开 Reddit，公开帖子大多来自 Spotify 自己的论坛。
