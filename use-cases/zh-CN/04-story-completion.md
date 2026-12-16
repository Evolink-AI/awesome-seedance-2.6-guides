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
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/36f44540c95c14d12de13c2e722389db4a55e91093c8e49727284ec2e418b6ef.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/36f44540c95c14d12de13c2e722389db4a55e91093c8e49727284ec2e418b6ef.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/fc72e1ac6e054d1ea9f9e9bee41f28a6~tplv-e844mpvzdi-image.image) | [![▶ 点击播放](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/de9f9096261f6fe0db3d0dc064ebb23f7dd5eca69b8e5dbd11036838bcb9d150.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/efc80e89587f4f5baba7acd1cebdb0f5~tplv-e844mpvzdi-image.image) |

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
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/21004564d1b6a2baa52e4d12981d184a48bf783c6a058839f23ed8ac761b6f7a.webp" width="120"> | [![▶ 点击播放](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/984699a80498005ddfcda506167d4ab46519b9709d2e5dc718cfff6ccdfab82b.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/80c808df59d74c70971b568e5b806f65~tplv-e844mpvzdi-image.image) |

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
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/e169dc9ed4532847f9dd2e703f19caf4bd27c55b0ca7cee74305dee16a5d8f64.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/599a24e465da5f981b6c30a1e4b74454d23d74941a04ac4f6671f3109c2cdef5.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/bd604374656d5901ae8c4a8cd3b7f8bb9df9fad314762080868f12379daeb43e.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/ee3e1016a331cd9ef701902059466d7d984ba5cfbb4093cb07c64bed4849f1d6.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/a82eb96fefaa706f716164c34794dc174a1861e6fe157ce9699c4e21de84d570.webp" width="120"> | [![▶ 点击播放](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/83708d08c266f93518f1e10a02f6d95d901588b473f14820a4810c9abd289be9.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/6cc53c5e4501447b909aed85a6c61c1e~tplv-e844mpvzdi-image.image) |

---

> **核心技巧：** 分镜图比文字描述更精准——模型能直接读懂景别、镜头角度、场景切换。有分镜就用分镜。
