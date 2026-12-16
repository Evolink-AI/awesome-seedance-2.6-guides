🌐 **English** | [简体中文](../zh-CN/10-emotion.md) | [繁體中文](../zh-TW/10-emotion.md) | [Español](../es/10-emotion.md) | [日本語](../ja/10-emotion.md) | [한국어](../ko/10-emotion.md) | [Türkçe](../tr/10-emotion.md) | [Français](../fr/10-emotion.md) | [Deutsch](../de/10-emotion.md)

# 10 · Better Emotion Expression

> Delicate emotional expression, exaggerated comedic reactions, complex emotional shifts — the model understands and generates them all


> **Capability Index:** [01 Consistency](01-consistency.md) · [02 Camera Movement](02-camera-movement.md) · [03 Creative Effects](03-creative-effects.md) · [04 Story Completion](04-story-completion.md) · [05 Video Extension](05-video-extension.md) · [06 Audio Voice](06-audio-voice.md) · [07 Continuity](07-continuity.md) · [08 Video Editing](08-video-editing.md) · [09 Music Sync](09-music-sync.md) · [10 Emotion](10-emotion.md)

---

<a id="case-2-3-10-1"></a>

## Case 2-3-10-1 · Breakdown Scream (In Front of Mirror)

**Input:** 2 images + 1 reference video (emotion/movement)

### Prompt

```
@image1 woman walks to the mirror, looks at herself in the mirror. Posture references @image2. After contemplating for a moment, suddenly starts screaming in breakdown. The action of grabbing the mirror, the emotion of breakdown scream, and facial expression completely reference @video1.
```

| ref1 (Character) | ref2 (Posture Reference) | ▶ Reference Emotion Video | ▶ Generated Result |
|:---:|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/4bd33cd1620562d05955771aaede59cc0d3057ab70a57938dbac8cd7b55005e1.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/f34ed14c1c2adf339470a71f7b196fa35c97f4f34322e4b7405418370c191a0f.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/308add8a1bda65e1d56b448059f064dccad905df9a576414c954d3836d3f90bc.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/fcc502d6e355479b823da15179fdfd57~tplv-e844mpvzdi-image.image) | [![▶ Click to Play](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/f8de1b02d6db06af9a5f5da89fbd32d3059ac29e72bdb5944175744faf40a724.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/0a89eaa67e484b369d0793ee315c707f~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-10-2"></a>

## Case 2-3-10-2 · Range Hood Ad (Emotion Contrast)

**Input:** 3 images (2 characters + 1 product)

### Prompt

```
This is a range hood advertisement. @image1 as the first frame. A woman elegantly cooks with no smoke. Camera quickly pans right, shooting @image2 a man sweating profusely, face flushed, cooking with heavy smoke. Camera pans left and pushes forward to shoot @image1 the range hood on the table. The range hood references @image3, frantically extracting smoke.
```

| ref1 (Elegant Woman) | ref2 (Disheveled Man) | ref3 (Range Hood) | ▶ Generated Result |
|:---:|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/0e6312cb06ffe31e7cf4dd776b4cc2b9c44130e5db48fc50950f84c4a5119c7e.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/5c903d496ea9660d2c8d427791463b0cb4212fefffc01d57d217b6a899d13355.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/b340e32a86ae5b3bfdaa00348fa423e6ba1689a324d89a9077c9abf76aa91bd1.webp" width="120"> | [![▶ Click to Play](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/9b3ac1f9fc9d55a967cfe7df4dd21636e7d3d4b507112e02445471d81251ff7f.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/a917ba867f4e49abbe52ccbcd5109bea~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-10-3"></a>

## Case 2-3-10-3 · Person Transforms to Bear (Comedy Burst)

**Input:** 4 images

### Prompt

```
@image1 as the first frame. Camera rotates and pushes in. Person suddenly looks up. Person's facial features reference @image2. Starts roaring loudly, excited with some comedic flair, referencing the expression and demeanor from @image3. Then the person's body transforms into a bear, referencing @image4.
```

| ref1 (First Frame) | ref2 (Face) | ref3 (Expression) | ref4 (Bear) | ▶ Generated Result |
|:---:|:---:|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/25206d88746030d696a70036a1f1bc70041bba688deb8f1142b03934c807678f.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/dbfe33364208154f81fec8651f3720ab1c71a94188b45e2aec17e527c8d4ad30.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/b093b276f9f782be91802a990e10a165b9c7bb6ed28227e05bc18d77bde1a98d.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/c3d60d50fce3929ad5bdab984f70f6d1604d330217b936a68962aba449bfd6e1.webp" width="120"> | [![▶ Click to Play](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/a3e804a3f01168a02647fbea5f1e0ffe9f2bb6bfdcea0dcee0fca18c02adc6b6.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/75dfafd888034850a78ef5c1ead75b16~tplv-e844mpvzdi-image.image) |

---

> **Core Technique:**
> - Emotion descriptions should be specific: don't say "very sad," instead say "tears slide down cheeks, mouth corners tremble slightly"
> - Expression reference images are more accurate than text descriptions
> - Emotional transitions need a trigger point: "contemplated for a moment **then suddenly** started screaming" — "suddenly" is the key word
