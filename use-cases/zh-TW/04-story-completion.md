🌐 [English](../en/04-story-completion.md) | [简体中文](../zh-CN/04-story-completion.md) | **繁體中文** | [Español](../es/04-story-completion.md) | [日本語](../ja/04-story-completion.md) | [한국어](../ko/04-story-completion.md) | [Türkçe](../tr/04-story-completion.md) | [Français](../fr/04-story-completion.md) | [Deutsch](../de/04-story-completion.md)

---

# 04 · 模型的創意性和劇情補全能力

> 給一張漫畫、一個分鏡腳本、幾張風格圖——模型自動補全故事情節和畫面邏輯


> **能力索引：** [01 一致性](01-consistency.md) · [02 運鏡複刻](02-camera-movement.md) · [03 創意特效](03-creative-effects.md) · [04 劇情補全](04-story-completion.md) · [05 視頻延長](05-video-extension.md) · [06 音色聲音](06-audio-voice.md) · [07 一鏡到底](07-continuity.md) · [08 視頻編輯](08-video-editing.md) · [09 音樂卡點](09-music-sync.md) · [10 情緒演繹](10-emotion.md)

---

<a id="case-2-3-4-1"></a>

## Case 2-3-4-1 · 漫畫分格動態演繹

**輸入：** 1張漫畫圖 + 1個參考視頻

### Prompt

```
將@圖1以從左到右從上到下的順序進行漫畫演繹，保持人物說的台詞與圖片上的一致，
分鏡切換以及重點的情節演繹加入特殊音效，整體風格詼諧幽默；演繹方式參考@視頻1
```

| 參考漫畫 | ▶ 參考演繹風格 | ▶ 生成結果 |
|:---:|:---:|:---:|
| <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/e321ec2dfee54790ad8f4842db68035e~tplv-e844mpvzdi-compress:q75.webp" width="120"> | [![▶ ref1](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/e321ec2dfee54790ad8f4842db68035e~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/fc72e1ac6e054d1ea9f9e9bee41f28a6~tplv-e844mpvzdi-image.image) | [![▶ 點擊播放](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/babc0911879549069f0e094cc8c2fcea~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/efc80e89587f4f5baba7acd1cebdb0f5~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-4-2"></a>

## Case 2-3-4-2 · 分鏡腳本轉視頻

**輸入：** 1張分鏡腳本圖

### Prompt

```
參考@圖片1的專題片的分鏡頭腳本，參考@圖片1的分鏡、景別、運鏡、畫面和文案，
創作一段15s的關於"童年的四季"的治愈系片頭
```

| 分鏡腳本 | ▶ 生成結果 |
|:---:|:---:|
| <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/0946e7bbb8024af9a637f83530d401fc~tplv-e844mpvzdi-image.image" width="120"> | [![▶ 點擊播放](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/5890a38f77534aeda2b8b14e9bde4774~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/80c808df59d74c70971b568e5b806f65~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-4-3"></a>

## Case 2-3-4-3 · 圖片情緒發散成視頻

**輸入：** 5張風格圖 + 1個參考視頻（音頻）

### Prompt

```
參考視頻1的音頻，根據圖1、圖2、圖3、圖4、圖5為靈感，發散出一條情緒向的視頻。
背景音樂參考@視頻1
```

| ref1 | ref2 | ref3 | ref4 | ref5 | ▶ 生成結果 |
|:---:|:---:|:---:|:---:|:---:|:---:|
| <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/d7d4cc73433745949ae97522d0fe3649~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/2168d49e60b94765859c3c0ece7c1eca~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/5b3d7b33de42442c8a6da1fbd807c57a~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/97fe26774f644552897fb2ad85fbefc2~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/f52c583124fb488a9fadc99c9d48200d~tplv-e844mpvzdi-image.image" width="120"> | [![▶ 點擊播放](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/88c86b0383ee490d949c9f2d6aede27c~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/6cc53c5e4501447b909aed85a6c61c1e~tplv-e844mpvzdi-image.image) |

---

> **核心技巧：** 分鏡圖比文字描述更精準——模型能直接讀懂景別、鏡頭角度、場景切換。有分鏡就用分鏡。
