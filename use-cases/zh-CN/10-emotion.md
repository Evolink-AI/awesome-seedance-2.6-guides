🌐 [English](../en/10-emotion.md) | **简体中文** | [繁體中文](../zh-TW/10-emotion.md) | [Español](../es/10-emotion.md) | [日本語](../ja/10-emotion.md) | [한국어](../ko/10-emotion.md) | [Türkçe](../tr/10-emotion.md) | [Français](../fr/10-emotion.md) | [Deutsch](../de/10-emotion.md)

# 10 · 情绪演绎更好

> 细腻的情感表达、夸张的喜剧反应、复杂的情绪转变——模型都能理解并生成


> **能力索引：** [01 一致性](01-consistency.md) · [02 运镜复刻](02-camera-movement.md) · [03 创意特效](03-creative-effects.md) · [04 剧情补全](04-story-completion.md) · [05 视频延长](05-video-extension.md) · [06 音色声音](06-audio-voice.md) · [07 一镜到底](07-continuity.md) · [08 视频编辑](08-video-editing.md) · [09 音乐卡点](09-music-sync.md) · [10 情绪演绎](10-emotion.md)

---

<a id="case-2-3-10-1"></a>

## Case 2-3-10-1 · 崩溃大叫（镜子前）

**输入：** 2张图 + 1个参考视频（情绪/动作）

### Prompt

```
@图片1的女子走到镜子前，看着镜子里面的自己，姿势参考@图片2，沉思了一会突然开始
崩溃大叫，抓镜子的动作崩溃大叫的情绪和表情完全参考@视频1。
```

| ref1（角色） | ref2（姿势参考） | ▶ 参考情绪视频 | ▶ 生成结果 |
|:---:|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/4bd33cd1620562d05955771aaede59cc0d3057ab70a57938dbac8cd7b55005e1.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/f34ed14c1c2adf339470a71f7b196fa35c97f4f34322e4b7405418370c191a0f.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/308add8a1bda65e1d56b448059f064dccad905df9a576414c954d3836d3f90bc.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/fcc502d6e355479b823da15179fdfd57~tplv-e844mpvzdi-image.image) | [![▶ 点击播放](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/f8de1b02d6db06af9a5f5da89fbd32d3059ac29e72bdb5944175744faf40a724.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/0a89eaa67e484b369d0793ee315c707f~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-10-2"></a>

## Case 2-3-10-2 · 油烟机广告（情绪对比）

**输入：** 3张图（2角色 + 1产品）

### Prompt

```
这是一个油烟机广告，@图片1作为首帧画面，女人在优雅的做饭，没有烟雾，镜头快速向右边
摇动，拍摄@图片2男人满头大汗面红耳赤在做饭，浓烟滚滚，镜头向左边摇动推进拍摄@图片1
桌面上的一个油烟机，油烟机参考@图片3，油烟机在疯狂抽烟。
```

| ref1（优雅女） | ref2（狼狈男） | ref3（油烟机） | ▶ 生成结果 |
|:---:|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/0e6312cb06ffe31e7cf4dd776b4cc2b9c44130e5db48fc50950f84c4a5119c7e.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/5c903d496ea9660d2c8d427791463b0cb4212fefffc01d57d217b6a899d13355.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/b340e32a86ae5b3bfdaa00348fa423e6ba1689a324d89a9077c9abf76aa91bd1.webp" width="120"> | [![▶ 点击播放](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/9b3ac1f9fc9d55a967cfe7df4dd21636e7d3d4b507112e02445471d81251ff7f.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/a917ba867f4e49abbe52ccbcd5109bea~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-10-3"></a>

## Case 2-3-10-3 · 人物变熊（喜剧爆发）

**输入：** 4张图

### Prompt

```
@图片1作为画面的首帧图，镜头旋转推近，人物突然抬头，人物面部长相参考@图片2，
开始大声咆哮，激动带有一些喜剧色彩，参考@图片3的表情神态。然后人物身体变身成为
一只熊，参考@图片4.
```

| ref1（首帧） | ref2（面部） | ref3（表情） | ref4（熊） | ▶ 生成结果 |
|:---:|:---:|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/25206d88746030d696a70036a1f1bc70041bba688deb8f1142b03934c807678f.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/dbfe33364208154f81fec8651f3720ab1c71a94188b45e2aec17e527c8d4ad30.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/b093b276f9f782be91802a990e10a165b9c7bb6ed28227e05bc18d77bde1a98d.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/c3d60d50fce3929ad5bdab984f70f6d1604d330217b936a68962aba449bfd6e1.webp" width="120"> | [![▶ 点击播放](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/a3e804a3f01168a02647fbea5f1e0ffe9f2bb6bfdcea0dcee0fca18c02adc6b6.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/75dfafd888034850a78ef5c1ead75b16~tplv-e844mpvzdi-image.image) |

---

> **核心技巧：**
> - 情绪描述要具体：不说"很伤心"，而是"泪水沿脸颊滑落，嘴角微微颤抖"
> - 表情参考图比文字描述更准确
> - 情绪转变要有触发点："沉思了一会**突然**开始崩溃"——"突然"是关键词
