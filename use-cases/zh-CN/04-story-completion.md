🌐 [English](../en/04-story-completion.md) | **简体中文** | [繁體中文](../zh-TW/04-story-completion.md) | [Español](../es/04-story-completion.md) | [日本語](../ja/04-story-completion.md) | [한국어](../ko/04-story-completion.md) | [Türkçe](../tr/04-story-completion.md) | [Français](../fr/04-story-completion.md) | [Deutsch](../de/04-story-completion.md)

# 04 · 模型的创意性和剧情补全能力

> 给一张漫画、一个分镜脚本、几张风格图——模型自动补全故事情节和画面逻辑


> **能力索引：** [01 一致性](01-consistency.md) · [02 运镜复刻](02-camera-movement.md) · [03 创意特效](03-creative-effects.md) · [04 剧情补全](04-story-completion.md) · [05 视频延长](05-video-extension.md) · [06 音色声音](06-audio-voice.md) · [07 一镜到底](07-continuity.md) · [08 视频编辑](08-video-editing.md) · [09 音乐卡点](09-music-sync.md) · [10 情绪演绎](10-emotion.md)

---

<a id="case-2-3-4-1"></a>

## Case 2-3-4-1 · 漫画分格动态演绎

**输入：** 1张漫画图 + 1个参考视频

### Prompt

```
将@图1以从左到右从上到下的顺序进行漫画演绎，保持人物说的台词与图片上的一致，
分镜切换以及重点的情节演绎加入特殊音效，整体风格诙谐幽默；演绎方式参考@视频1
```

| 参考漫画 | ▶ 参考演绎风格 | ▶ 生成结果 |
|:---:|:---:|:---:|
| <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/e321ec2dfee54790ad8f4842db68035e~tplv-e844mpvzdi-compress:q75.webp" width="120"> | [![▶ ref1](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/e321ec2dfee54790ad8f4842db68035e~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/fc72e1ac6e054d1ea9f9e9bee41f28a6~tplv-e844mpvzdi-image.image) | [![▶ 点击播放](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/babc0911879549069f0e094cc8c2fcea~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/efc80e89587f4f5baba7acd1cebdb0f5~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-4-2"></a>

## Case 2-3-4-2 · 分镜脚本转视频

**输入：** 1张分镜脚本图

### Prompt

```
参考@图片1的专题片的分镜头脚本，参考@图片1的分镜、景别、运镜、画面和文案，
创作一段15s的关于"童年的四季"的治愈系片头
```

| 分镜脚本 | ▶ 生成结果 |
|:---:|:---:|
| <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/0946e7bbb8024af9a637f83530d401fc~tplv-e844mpvzdi-image.image" width="120"> | [![▶ 点击播放](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/5890a38f77534aeda2b8b14e9bde4774~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/80c808df59d74c70971b568e5b806f65~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-4-3"></a>

## Case 2-3-4-3 · 图片情绪发散成视频

**输入：** 5张风格图 + 1个参考视频（音频）

### Prompt

```
参考视频1的音频，根据图1、图2、图3、图4、图5为灵感，发散出一条情绪向的视频。
背景音乐参考@视频1
```

| ref1 | ref2 | ref3 | ref4 | ref5 | ▶ 生成结果 |
|:---:|:---:|:---:|:---:|:---:|:---:|
| <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/d7d4cc73433745949ae97522d0fe3649~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/2168d49e60b94765859c3c0ece7c1eca~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/5b3d7b33de42442c8a6da1fbd807c57a~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/97fe26774f644552897fb2ad85fbefc2~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/f52c583124fb488a9fadc99c9d48200d~tplv-e844mpvzdi-image.image" width="120"> | [![▶ 点击播放](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/88c86b0383ee490d949c9f2d6aede27c~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/6cc53c5e4501447b909aed85a6c61c1e~tplv-e844mpvzdi-image.image) |

---

> **核心技巧：** 分镜图比文字描述更精准——模型能直接读懂景别、镜头角度、场景切换。有分镜就用分镜。
