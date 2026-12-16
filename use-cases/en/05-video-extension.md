🌐 **English** | [简体中文](../zh-CN/05-video-extension.md) | [繁體中文](../zh-TW/05-video-extension.md) | [Español](../es/05-video-extension.md) | [日本語](../ja/05-video-extension.md) | [한국어](../ko/05-video-extension.md) | [Türkçe](../tr/05-video-extension.md) | [Français](../fr/05-video-extension.md) | [Deutsch](../de/05-video-extension.md)

# 05 · Video Extension

> Use existing video as foundation, smoothly extend per prompt, shoot the sequel


**Note:** The selected "generation duration" = the duration of the **new section**, not the total duration.


> **Capability Index:** [01 Consistency](01-consistency.md) · [02 Camera Movement](02-camera-movement.md) · [03 Creative Effects](03-creative-effects.md) · [04 Story Completion](04-story-completion.md) · [05 Video Extension](05-video-extension.md) · [06 Audio Voice](06-audio-voice.md) · [07 Continuity](07-continuity.md) · [08 Video Editing](08-video-editing.md) · [09 Music Sync](09-music-sync.md) · [10 Emotion](10-emotion.md)

---

<a id="case-2-3-5-1"></a>

## Case 2-3-5-1 · Donkey Riding Motorcycle Brain-Hole Ad (Extend 15s)

**Input:** 2 character reference images + 1 original video

### Prompt

```
Extend the video by 15 seconds. Reference @image1 and @image2 for the image of a donkey riding a motorcycle. Add a brain-hole advertisement segment.
Scene 1: Side fixed camera shot. Donkey rides motorcycle bursting out of the fence. Nearby chickens are startled.
Scene 2: Donkey rides motorcycle spinning in sand. First close-up of motorcycle tires, then cut to aerial overhead shot of donkey riding motorcycle doing spinning stunts, kicking up dust.
Scene 3: Background is snowy mountain shot. Donkey rides motorcycle flying over the mountain slope. Advertisement text appears behind the subject, appearing through masking in the middle: "Inspire Creativity, Enrich Life." Finally, as the motorcycle flies past, dust is kicked up.
```

| ref1 | ref2 | ▶ Original Video | ▶ Generated Result |
|:---:|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/8b877c9e2222a2a8d6f6190599b8712668112ee5f76b115aa17573339faa73f3.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/fa0f689247e4b2f9fbe595189e602e90af399b0751efbb7e5c324da4c5b2cbe5.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/961d74c5acfd59100edc337b0a4849eec5c314de31031bdefec183b3b8a1e65e.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/1f6cf5efa5b84b13b87b5e1064bc74b3~tplv-e844mpvzdi-image.image) | [![▶ Click to Play](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/02f04afb49b052ba239a65f3e8c7705dd9f3d45ce3030494560485e00d239525.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/a0267e9b373144d399673c912420a079~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-5-2"></a>

## Case 2-3-5-2 · Fitness Ad (Extend 6s)

**Input:** 2 product images + 1 original video

### Prompt

```
6s
Extend the video by 6 seconds. Electric guitar energetic music appears. "JUST DO IT" advertisement text appears in the middle of the video then gradually fades. Camera pans up to the ceiling. A muscular man pulls on rings. Upper body wearing @image1 tight fitness clothing with @image2 "Fitness" logo printed on the back. The man uses his muscular upper body to pull up on the rings. Then "DO SOME SPORT" advertisement ending text appears in the middle of the video.
```

| ref1 (Fitness Clothing) | ref2 (Logo) | ▶ Original Video | ▶ Generated Result |
|:---:|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/937c03478f59521c3a2d63eda576a5e68a34cdca8ee7031f8e2a00fcbf4d28bb.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/4b145f0ea10e50550115298c0398167f3f53975dace8d853bdb5822689f196fb.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/b578b7b958620482014a3acc6950ddb48ee8ed85755daa8b78a715bcdc7b4add.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/b0ec4c068bb447be8b0c61163faa7e43~tplv-e844mpvzdi-image.image) | [![▶ Click to Play](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/ae0b77c5e0aba380bcad6902e56c891bdeb8141a75c4271f3deac7ccc35b89ad.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/91713bfcd377453eb9d2bc9e3dd49345~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-5-3"></a>

## Case 2-3-5-3 · Coffee Brand Ending (Extend 15s)

**Input:** 1 original video

### Prompt

```
15s
Extend @video1 by 15 seconds. 1-5 seconds: Light and shadow pass slowly through venetian blinds onto the wooden table and cup. Tree branches sway gently with subtle breathing motion. 6-10 seconds: A coffee bean gently drifts down from the top of the frame. Camera pushes toward the coffee bean until the frame goes black. 11-15 seconds: English text gradually appears. First line "Lucky Coffee," second line "Breakfast," third line "AM 7:00-10:00."
```

| ▶ Original Video | ▶ Generated Result |
|:---:|:---:|
| [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/09cb3e38a2f5ba0f7e9dcdb6800cd6c130fd4135c84eae66dd8fd0497573c0b5.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/45491c93c03b4ff0a56e8a86e3e05a6a~tplv-e844mpvzdi-image.image) | [![▶ Click to Play](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/094739d3147b39681dc1faca7157c011e9405758c068821e1b8d49fabe68e7f0.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/e24d176f7cfb4ddd971a5546a157ccce~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-5-4"></a>

## Case 2-3-5-4 · Street Sunflowers (Extend Forward 10s)

**Input:** 1 original video

### Prompt

```
10s
Extend forward by 10 seconds. In warm afternoon light, the camera starts from the street corner with a row of swaying awnings, slowly pans down to a few small daisies poking out at the base of the wall. Then the protagonist's red sneakers appear in the frame. He is crouching at a street flower stall, smiling as he gathers a large bouquet of sunflowers into his arms. Flower petals brush against his white T-shirt. As he turns to step on his skateboard, the flower stall owner smiles and shouts "Watch out for the petals flying!" He waves to the owner, then starts riding. Several golden petals have already escaped from the bouquet, falling onto the skateboard surface.
```

| ▶ Original Video | ▶ Generated Result |
|:---:|:---:|
| [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/d3a469c56c1b0aef94794fd411dc4b6112b56ba5b31f90bca3cffb5307cf7064.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/861ab54a460c48b4bb65ee894e4058fe~tplv-e844mpvzdi-image.image) | [![▶ Click to Play](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/2a4b16214dfee79954706f9ddf1e41b5811cef378df5df80ce0fcf525751ff28.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/0d65a10a16b1471e8f0691149162a0ae~tplv-e844mpvzdi-image.image) |

---

> **Core Technique:**
> - Specify "extend forward" or "extend backward"
> - Generation duration = the number of new seconds (not total duration)
> - Use time markers to segment ("1-5 seconds/6-10 seconds") for smoother transitions
