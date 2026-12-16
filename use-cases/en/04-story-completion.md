🌐 **English** | [简体中文](../zh-CN/04-story-completion.md) | [繁體中文](../zh-TW/04-story-completion.md) | [Español](../es/04-story-completion.md) | [日本語](../ja/04-story-completion.md) | [한국어](../ko/04-story-completion.md) | [Türkçe](../tr/04-story-completion.md) | [Français](../fr/04-story-completion.md) | [Deutsch](../de/04-story-completion.md)

# 04 · Model's Creativity and Story Completion Ability

> Give a comic, a storyboard script, a few style images — the model automatically completes the story plot and visual logic


> **Capability Index:** [01 Consistency](01-consistency.md) · [02 Camera Movement](02-camera-movement.md) · [03 Creative Effects](03-creative-effects.md) · [04 Story Completion](04-story-completion.md) · [05 Video Extension](05-video-extension.md) · [06 Audio Voice](06-audio-voice.md) · [07 Continuity](07-continuity.md) · [08 Video Editing](08-video-editing.md) · [09 Music Sync](09-music-sync.md) · [10 Emotion](10-emotion.md)

---

<a id="case-2-3-4-1"></a>

## Case 2-3-4-1 · Comic Panel Dynamic Interpretation

**Input:** 1 comic image + 1 reference video

### Prompt

```
Interpret @image1 in sequence from left to right, top to bottom. Keep the character's dialogue consistent with the text in the image. Add special sound effects to scene transitions and key plot points. Overall style is humorous and witty. Reference the interpretation style from @video1.
```

| Reference Comic | ▶ Reference Interpretation Style | ▶ Generated Result |
|:---:|:---:|:---:|
| <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/e321ec2dfee54790ad8f4842db68035e~tplv-e844mpvzdi-compress:q75.webp" width="120"> | [![▶ ref1](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/e321ec2dfee54790ad8f4842db68035e~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/fc72e1ac6e054d1ea9f9e9bee41f28a6~tplv-e844mpvzdi-image.image) | [![▶ Click to Play](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/babc0911879549069f0e094cc8c2fcea~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/efc80e89587f4f5baba7acd1cebdb0f5~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-4-2"></a>

## Case 2-3-4-2 · Storyboard Script to Video

**Input:** 1 storyboard script image

### Prompt

```
Reference the storyboard script from @image1 for a documentary. Reference the shot composition, camera angles, camera movements, visuals, and copy from @image1. Create a 15-second healing-style opening about "Four Seasons of Childhood."
```

| Storyboard Script | ▶ Generated Result |
|:---:|:---:|
| <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/0946e7bbb8024af9a637f83530d401fc~tplv-e844mpvzdi-image.image" width="120"> | [![▶ Click to Play](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/5890a38f77534aeda2b8b14e9bde4774~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/80c808df59d74c70971b568e5b806f65~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-4-3"></a>

## Case 2-3-4-3 · Image Emotion Expansion into Video

**Input:** 5 style images + 1 reference video (audio)

### Prompt

```
Reference the audio from @video1. Based on @image1, @image2, @image3, @image4, @image5 as inspiration, expand into an emotional video. Background music references @video1.
```

| ref1 | ref2 | ref3 | ref4 | ref5 | ▶ Generated Result |
|:---:|:---:|:---:|:---:|:---:|:---:|
| <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/d7d4cc73433745949ae97522d0fe3649~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/2168d49e60b94765859c3c0ece7c1eca~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/5b3d7b33de42442c8a6da1fbd807c57a~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/97fe26774f644552897fb2ad85fbefc2~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/f52c583124fb488a9fadc99c9d48200d~tplv-e844mpvzdi-image.image" width="120"> | [![▶ Click to Play](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/88c86b0383ee490d949c9f2d6aede27c~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/6cc53c5e4501447b909aed85a6c61c1e~tplv-e844mpvzdi-image.image) |

---

> **Core Technique:** Storyboard images are more precise than text descriptions — the model can directly understand shot composition, camera angles, and scene transitions. Use storyboards when you have them.
