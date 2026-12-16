🌐 **English** | [简体中文](../zh-CN/09-music-sync.md) | [繁體中文](../zh-TW/09-music-sync.md) | [Español](../es/09-music-sync.md) | [日本語](../ja/09-music-sync.md) | [한국어](../ko/09-music-sync.md) | [Türkçe](../tr/09-music-sync.md) | [Français](../fr/09-music-sync.md) | [Deutsch](../de/09-music-sync.md)

# 09 · Music Sync

> Reference video's music rhythm, images/scenes switch on beat, strong sense of rhythm


> **Capability Index:** [01 Consistency](01-consistency.md) · [02 Camera Movement](02-camera-movement.md) · [03 Creative Effects](03-creative-effects.md) · [04 Story Completion](04-story-completion.md) · [05 Video Extension](05-video-extension.md) · [06 Audio Voice](06-audio-voice.md) · [07 Continuity](07-continuity.md) · [08 Video Editing](08-video-editing.md) · [09 Music Sync](09-music-sync.md) · [10 Emotion](10-emotion.md)

---

<a id="case-2-3-9-1"></a>

## Case 2-3-9-1 · Fashion Outfit Change Sync

**Input:** 4 images + 1 reference video (rhythm)

### Prompt

```
The girl in the poster keeps changing outfits. Outfit styles reference @image1 @image2. She's holding the bag from @image3. Video rhythm references @video.
```

| ref1 | ref2 | ref3 | ref4 | ▶ Reference Rhythm | ▶ Generated Result |
|:---:|:---:|:---:|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/0de1f48fe728523d737c5c9b5aec30f9c3379cd2f6897a0db64f178a2a3128f2.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/f86a583708425c0bebbd04335a54036566192a16088f5513cbb98f9595a1dd09.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/d2b32f59a576e77dde6bb35b3bd6ca83cf97b84706f5967a62ff843b1437b5e5.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/ae86af899aaaa22ca1e5ca7469b50c77126369175be6cd76ea14c1e519e01b8f.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/632f21b927452267f649a72062aae727c67823c255516f11e3837315f919b3d2.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/c0f7677bc9ea40b6877d19822e877b9b~tplv-e844mpvzdi-image.image) | [![▶ Click to Play](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/d82b3938c6acffaea8675c795c7fe99df97ca8fb38078258ad9d1a5794958830.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/32500bb099c84b9f8f21f695043b6b27~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-9-2"></a>

## Case 2-3-9-2 · Multi-Style Image Sync Montage

**Input:** 6 style images + 1 reference video (rhythm)

### Prompt

```
@image1 @image2 @image3 @image4 @image5 @image6 @image7 images sync to the keyframe positions and overall rhythm in @video. Characters in the frame have more dynamic feel. Overall visual style is more dreamlike. Strong visual tension. Can adjust shot composition as needed based on music and visual requirements, and add lighting changes to supplement the frame.
```

| ref1 | ref2 | ref3 | ref4 | ref5 | ref6 | ▶ Reference Rhythm | ▶ Generated Result |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/63ca5b122f00694e7eb4f1fccf87a11c9aeed7c3f189c808110ca8c0cdcdc395.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/e1c95fb1e4f074e9d50b6c8e0f22e88295f3f224f7712bb73c2dc71ad8fa3a12.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/213a9f4eb6d28ab422f87005017eb4c6dc36bbb928ddb740999fb425100a8bd0.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/7e3746fdc35d222d4b624d91accd86ea1e6fc4030e9f8952f836d30db7a24dbc.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/fc5645e42812b1255656915b7b5a86996682ae2307b24de0757297c9c4dcd3e9.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/6c3762ea6a8fb71f45e63c32381c5fb1c2b923817c5eda0699ddc89da2413e91.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/73c4cf9b6a35091949487dde075fd9f379cd751b2faa2421c7003b90dcdcd929.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/e81c731b3f6a4a18bd594179ab19ade1~tplv-e844mpvzdi-image.image) | [![▶ Click to Play](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/85a38d4f0635e6ead5a903fdb83800dfa5ebb5b1796e985568331b73bd7bebfe.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/dcee21859a754964aae54f8c43cd4e7c~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-9-3"></a>

## Case 2-3-9-3 · Landscape Epic Sync Transition

**Input:** 6 landscape images + 1 reference video (rhythm)

### Prompt

```
@image1 @image2 @image3 @image4 @image5 @image6 landscape scenes. Reference the frame rhythm in @video. Transitions between scenes sync to visual style and music rhythm.
```

| ref1 | ref2 | ref3 | ref4 | ref5 | ref6 | ▶ Reference Rhythm | ▶ Generated Result |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/10519ca56713e5160345be7548f47bcaaeb0dc1d8d6eecc519f20fcd77a97950.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/2881f62b11ebe7f570c3084b1e6029376c662ec300921cfad7487e6265d11bd0.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/3328aa5c11bae2bfff3403aa0869cc84c5c37b59930e47107f1527146ffb4d6a.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/3c20b749244ba2d179ee07594b404e59c0fae776a92b83c1a1491eef7ca6082b.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/0152a2beda172a079f8f6a53248bed846b4810e1f78fdce460390e4fa226065b.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/60a734362b5eb54215a691ae3de4136007d63916158fdde2a096b353f533849d.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/f6ed382161d51534b537c30cd3d0da101a702b46d6ed48ced6f1fb835a5aadb4.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/d4be330a627b4316b09412ea4ef4dff8~tplv-e844mpvzdi-image.image) | [![▶ Click to Play](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/845acffa59beaf9ffe543eeddddf9a6864e76f0c1f3709195f4fa81f2215ae7d.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/84ae61d7ea2e40648990343e3c11c3f9~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-9-4"></a>

## Case 2-3-9-4 · Anime Storyboard + Battle Sync

**Input:** Pure text (detailed storyboard script)

### Prompt

```
8-second intelligent strategic battle anime segment, aligned with revenge theme.
0-3 seconds: Female lead turns and sits down, camera turns, female lead makes a chess move and says "You lost."
3-4 seconds: Quick camera pan, turn to close-up of the man's face opposite. The man grits his teeth, very dissatisfied with the result.
4-6 seconds: Cut to overhead shot. The woman makes a chess move, people opposite express amazement.
6-8 seconds: Camera quickly pans down, frame goes black transition, then frame gradually brightens. Dim interior, the woman looks out the window at the moonlight and quietly says "We'll see."
```

| ▶ Generated Result |
|:---:|
| [![▶ Click to Play](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/09a2a615cb13083e565d8317a9468ab826ca247212bf7aefe9e52cf865e6bd9b.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/8ec671b6a72844a38339233d50713248~tplv-e844mpvzdi-image.image) |

---

> **Core Technique:**
> - The more obvious the reference video's music rhythm, the better the sync effect
> - You can tell the model "can adjust shot composition as needed," giving it adjustment space for more natural sync
> - Pass multiple images in expected appearance order
