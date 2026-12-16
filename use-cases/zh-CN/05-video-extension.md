🌐 [English](../en/05-video-extension.md) | **简体中文** | [繁體中文](../zh-TW/05-video-extension.md) | [Español](../es/05-video-extension.md) | [日本語](../ja/05-video-extension.md) | [한국어](../ko/05-video-extension.md) | [Türkçe](../tr/05-video-extension.md) | [Français](../fr/05-video-extension.md) | [Deutsch](../de/05-video-extension.md)

# 05 · 视频延长

> 已有视频作为基础，按提示词平滑延长，接着拍续集

**注意：** 选择的"生成时长"= **新增部分**的时长，不是总时长。


> **能力索引：** [01 一致性](01-consistency.md) · [02 运镜复刻](02-camera-movement.md) · [03 创意特效](03-creative-effects.md) · [04 剧情补全](04-story-completion.md) · [05 视频延长](05-video-extension.md) · [06 音色声音](06-audio-voice.md) · [07 一镜到底](07-continuity.md) · [08 视频编辑](08-video-editing.md) · [09 音乐卡点](09-music-sync.md) · [10 情绪演绎](10-emotion.md)

---

<a id="case-2-3-5-1"></a>

## Case 2-3-5-1 · 驴骑摩托车脑洞广告（延长 15s）

**输入：** 2张角色参考图 + 1个原视频

### Prompt

```
延长15s视频，参考@图片1、@图片2的驴骑摩托车的形象，补充一段脑洞广告
画面1：侧面固定镜头，驴骑着摩托车冲出棚栏，旁边的鸡受到惊吓
画面2：驴骑着摩托在沙地盘旋，先特写摩托轮胎，再切到半空中俯拍驴骑着摩托车做着盘旋特技，掀起烟雾
画面3：背景是雪山镜头，驴骑着车从山坡飞越过，广告语在主体背后，通过遮罩的形式
中间出现"Inspire Creativity,Enrich Life"，最后在摩托飞过，扬起一阵尘烟
```

| ref1 | ref2 | ▶ 原视频 | ▶ 生成结果 |
|:---:|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/8b877c9e2222a2a8d6f6190599b8712668112ee5f76b115aa17573339faa73f3.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/fa0f689247e4b2f9fbe595189e602e90af399b0751efbb7e5c324da4c5b2cbe5.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/961d74c5acfd59100edc337b0a4849eec5c314de31031bdefec183b3b8a1e65e.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/1f6cf5efa5b84b13b87b5e1064bc74b3~tplv-e844mpvzdi-image.image) | [![▶ 点击播放](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/02f04afb49b052ba239a65f3e8c7705dd9f3d45ce3030494560485e00d239525.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/a0267e9b373144d399673c912420a079~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-5-2"></a>

## Case 2-3-5-2 · 健身广告（延长 6s）

**输入：** 2张产品图 + 1个原视频

### Prompt

```
6s
将视频延长6s，出现电吉他的激昂音乐，视频中间出现"JUST DO IT"的广告字体后逐渐淡化，
镜头上移到天花板，一个健硕的男人拉着吊环，上半身穿着@图1的紧身健身服，背面印有
@图2的"Fitness"logo，男人用健硕的上肢拉上吊环，随后视频中间出现"DO SOME SPORT"
的广告结束字体。
```

| ref1（健身服） | ref2（Logo） | ▶ 原视频 | ▶ 生成结果 |
|:---:|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/937c03478f59521c3a2d63eda576a5e68a34cdca8ee7031f8e2a00fcbf4d28bb.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/4b145f0ea10e50550115298c0398167f3f53975dace8d853bdb5822689f196fb.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/b578b7b958620482014a3acc6950ddb48ee8ed85755daa8b78a715bcdc7b4add.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/b0ec4c068bb447be8b0c61163faa7e43~tplv-e844mpvzdi-image.image) | [![▶ 点击播放](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/ae0b77c5e0aba380bcad6902e56c891bdeb8141a75c4271f3deac7ccc35b89ad.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/91713bfcd377453eb9d2bc9e3dd49345~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-5-3"></a>

## Case 2-3-5-3 · 咖啡品牌片尾（延长 15s）

**输入：** 1个原视频

### Prompt

```
15s
将@视频1延长15秒。1-5秒：光影透过百叶窗在木桌杯身上缓缓滑过，树枝伴随着轻微呼吸
般的晃动。6-10秒：一粒咖啡豆从画面上方轻轻飘落，镜头向咖啡豆推进至画面黑屏。
11-15秒：英文渐显第一行"Lucky Coffee"，第二行"Breakfast"，第三行"AM 7:00-10:00"。
```

| ▶ 原视频 | ▶ 生成结果 |
|:---:|:---:|
| [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/09cb3e38a2f5ba0f7e9dcdb6800cd6c130fd4135c84eae66dd8fd0497573c0b5.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/45491c93c03b4ff0a56e8a86e3e05a6a~tplv-e844mpvzdi-image.image) | [![▶ 点击播放](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/094739d3147b39681dc1faca7157c011e9405758c068821e1b8d49fabe68e7f0.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/e24d176f7cfb4ddd971a5546a157ccce~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-5-4"></a>

## Case 2-3-5-4 · 街头向日葵（向前延长 10s）

**输入：** 1个原视频

### Prompt

```
10s
向前延长10s，温暖的午后光线里，镜头先从街角那排被微风掀动的遮阳篷开始，慢慢下移到
墙根处几株探出头的小雏菊。紧接着，画面里出现主人公的红色板鞋，他正蹲在街边花摊前，
笑着把一大捧向日葵拢进怀里，花瓣蹭过他的白T恤。他转身踏上滑板时，花摊老板笑着喊了
句"小心花瓣飞啦！"，他冲老板挥了挥手，然后才开始滑行，几片金黄的花瓣已经先一步从
花束里挣脱出来，落在了滑板的板面。
```

| ▶ 原视频 | ▶ 生成结果 |
|:---:|:---:|
| [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/d3a469c56c1b0aef94794fd411dc4b6112b56ba5b31f90bca3cffb5307cf7064.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/861ab54a460c48b4bb65ee894e4058fe~tplv-e844mpvzdi-image.image) | [![▶ 点击播放](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/2a4b16214dfee79954706f9ddf1e41b5811cef378df5df80ce0fcf525751ff28.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/0d65a10a16b1471e8f0691149162a0ae~tplv-e844mpvzdi-image.image) |

---

> **核心技巧：**
> - 说明"向前延长"还是"向后延长"
> - 生成时长 = 新增的秒数（不是总时长）
> - 用时间节点分段（"1-5秒/6-10秒"）让衔接更自然
