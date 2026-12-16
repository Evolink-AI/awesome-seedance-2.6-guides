🌐 [English](../en/02-camera-movement.md) | **简体中文** | [繁體中文](../zh-TW/02-camera-movement.md) | [Español](../es/02-camera-movement.md) | [日本語](../ja/02-camera-movement.md) | [한국어](../ko/02-camera-movement.md) | [Türkçe](../tr/02-camera-movement.md) | [Français](../fr/02-camera-movement.md) | [Deutsch](../de/02-camera-movement.md)

# 02 · 运镜和动作精准复刻

> 上传一段参考视频，模型识别镜头语言、动作节奏，精准复刻到新场景


> **能力索引：** [01 一致性](01-consistency.md) · [02 运镜复刻](02-camera-movement.md) · [03 创意特效](03-creative-effects.md) · [04 剧情补全](04-story-completion.md) · [05 视频延长](05-video-extension.md) · [06 音色声音](06-audio-voice.md) · [07 一镜到底](07-continuity.md) · [08 视频编辑](08-video-editing.md) · [09 音乐卡点](09-music-sync.md) · [10 情绪演绎](10-emotion.md)

---

<a id="case-2-3-2-1"></a>

## Case 2-3-2-1 · 希区柯克变焦 + 机械臂环绕

**输入：** 3张图 + 1个参考视频

### Prompt

```
参考@图1的男人形象，他在@图2的电梯中，完全参考@视频1的所有运镜效果还有主角的
面部表情，主角在惊恐时希区柯克变焦，然后几个环绕镜头展示电梯内视角，电梯门打开，
跟随镜头走出电梯，电梯外场景参考@图片3，男人环顾四周，参考@视频1用机械臂多角度
跟随人物的视线
```

| 图1（角色） | 图2（电梯） | 图3（电梯外） | ▶ 参考运镜 | ▶ 生成结果 |
|:---:|:---:|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/a5e4b872d2f6375d179218c12143d0ed198f06144e6628db20952d2a9d1f0d2d.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/6b83e9e3c937feb9dac9603c41ad02432255fe0b95c433adbfa6a70870160f1c.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/9218e45a1dcb749e60b87b4353a7a448883a09c549dbb1fa8e9fcc94e1c5e82c.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/8f1d9354327d1f154dbf0d1a032e04d77f26c1727271caebf8080f9d4d58d6e0.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/e112cd4ab47442269a3ff13a92c6a6b6~tplv-e844mpvzdi-image.image) | [![▶ 点击播放](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/b89f2d33c459c8815aac7b4eff8038f12d8a27d8c4c3d99488e4d10e61bb45bb.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/2157b84cfea5489fa7174dd3258d8304~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-2-2"></a>

## Case 2-3-2-2 · 拐角追逐 + 多场景跟拍

**输入：** 5张场景图 + 1个参考视频

### Prompt

```
参考@图1的男人形象，他在@图2的走廊中，完全参考@视频1的所有运镜效果，还有主角的
面部表情，镜头跟随主角在@图2拐角奔跑，然后在@图3的长廊里，镜头从背面的跟随视角，
通过低视角环绕到主角正面；镜头再右摇90度拍摄@图片4的分叉路口，急停后右摇180度，
怼脸拍摄主角正面：主角气喘吁吁，镜头跟随主角的视角环顾四周，参考@视频1里急速的
左右环绕运镜展示场景，后拉到@图片5的场景，继续跟拍主角奔跑的侧面视角
```

| ref1 | ref2 | ref3 | ref4 | ref5 | ▶ 参考运镜 | ▶ 生成结果 |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/a5e4b872d2f6375d179218c12143d0ed198f06144e6628db20952d2a9d1f0d2d.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/1d9f367fe4becc3f7474bcfb27750ccfbd899253f7e31fb4736e03f29b484dcb.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/99626db0ba7b1c05360e8dcce8e08e6d3b4c09dce66dae7407b95e1b80ec2a28.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/c56723387038d5be36c73d2c443298afa89187c903897c4daf4978c92afd0efe.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/fb5658a730394df94c96a3e1a69be21fef074811936483a26a484dde80a846a2.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/641b9205ae867b9b878e78c4600c775c1d018a7b191343afc12708ebc1ea86c7.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/e0633b13a25f4ce5a3ce987978f88805~tplv-e844mpvzdi-image.image) | [![▶ 点击播放](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/9c595054db0cb8ba15a1431a3868c8a934abdf27c67d96d4a06c8c76144fb13c.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/b41c26c09a8e4cb8822fb269149cde47~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-2-3"></a>

## Case 2-3-2-3 · 产品旋转特写（平板电脑）

**输入：** 1张产品图 + 1个参考视频

### Prompt

```
@图片1的平板电脑作为主体，运镜参考@视频1，推近到屏幕的特写，镜头旋转后平板
反转展示全貌，屏幕中的数据流一直在变化，周围的环境逐渐变成科幻风格的数据空间
```

| 参考图 | ▶ 参考运镜 | ▶ 生成结果 |
|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/ed89d11bcd85e4ef671c0b53c284a40ba40fd16a2d0ed82b5c1ebfb6e5428cbb.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/09603d8bd80d49f18f4d3064dc0cdc6aad215cf0df0760bdeb1bba0a54c957de.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/94baed3c2b594fcaaf352764b8a27241~tplv-e844mpvzdi-image.image) | [![▶ 点击播放](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/58436acdf25cd17c6235a2fa08adc1d97e6d6b0551c3df242abda9219b51f7b0.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/c10f7743da3d41f1a74e9397f327f100~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-2-4"></a>

## Case 2-3-2-4 · 舞蹈动作 + 推拉运镜

**输入：** 1张人物图 + 1个参考视频

### Prompt

```
@图片1的女星作为主体，参考@视频1的运镜方式进行有节奏的推拉摇移，女星的动作
也参考@视频1中女子的舞蹈动作，在舞台上活力十足地表演
```

| 参考图 | ▶ 参考动作 | ▶ 生成结果 |
|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/8b5f8df568c9bc97a0a13a1a5717ea1a72b2dc28fc2b96dd3a4a9b4b99f54fed.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/3f8756ffb8fa500a074c1135a1d254ac00e4a8dc03f76f599c6d9faa190c3b62.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/3cc1bdf1899e4ef9808dd702a0769d52~tplv-e844mpvzdi-image.image) | [![▶ 点击播放](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/53e17b0c768967b9832c6e6f5aacf6db168aae658adc07619971e1c4ea2df6df.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/d1f328b1c8de47c3b32e8bc8689a498a~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-2-5"></a>

## Case 2-3-2-5 · 多角色打斗（枫叶林）

**输入：** 5张角色/场景图 + 1个参考视频

### Prompt

```
参考@图1@图2长枪角色，@图3@图4双刀角色，模仿@视频1的动作，在@图5的枫叶林中打斗
```

| ref1 | ref2 | ref3 | ref4 | ref5 | ▶ 参考动作 | ▶ 生成结果 |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/e461daef2a7148350ea90e207e162c47e64ad7c94ddd6f74aee1a97be34a481c.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/ff540e5ed109fddb580a5c482d7523343de73297ec3ac9779301d285e6022553.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/ae8523c97bc7f3abab685f5d2d92dd26538be4ab1bddfefa353dc638e0aa43c4.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/15df12e1b590bbffca4594f0bd337863b8ff4e35815c97edee22dfe9148e5c69.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/7ae92fd7a8cb5982731dd0f35bd7e6183df5690b4128fbd824cd1f3603a1c017.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/39e689afd96c6e35755ce69b91d81b621bb780159f1673b0ca3d73039d2072d4.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/24da551247cb462fad3217fade0139c0~tplv-e844mpvzdi-image.image) | [![▶ 点击播放](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/27a177fd35216ee2d4966b49f9ec9d3b947323c5a2715e766770dbde3ffb72b5.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/b355b23d500d4ad59e988cff45a20db8~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-2-6"></a>

## Case 2-3-2-6 · 打斗 + 环绕运镜（双视频参考）

**输入：** 2张图 + 2个参考视频

### Prompt

```
参考视频1的人物动作，参考视频2的环绕运镜镜头语言，生成角色1和角色2的打斗场面，
打斗发生在星夜中，打斗的过程中有白色灰尘扬起，打斗场面非常华丽，气氛十分紧张。
```

| ref1 | ref2 | ▶ 动作参考 | ▶ 运镜参考 | ▶ 生成结果 |
|:---:|:---:|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/5abde80f621a62b6afe72c12d40e814deed6c2e67a32cc33790ee9df5fe80daa.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/b62a862bfaa6c22fc20402ea2f772011f29c9e36f83a6d73b6832ea68f1360da.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/12f3a6a11103ea74afe543ece88653ad0cd9ac80474273c509b12394c1c43857.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/e335c9c45b9344b7be93c00c840749a8~tplv-e844mpvzdi-image.image) | [![▶ ref2](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/2b4044446da404aeff937093fd6fff0ac6f1dda0950100acdd49dbddc9ef24a9.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/a72a4da028d643658eea2bfc41c6cd8e~tplv-e844mpvzdi-image.image) | [![▶ 点击播放](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/5232cf658bd73f99f928dc5f3ecc0b52eb3090976ff5652e842a2202d38dce59.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/525d65ee15b544239b4d367136fc3c1b~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-2-7"></a>

## Case 2-3-2-7 · 超跑广告运镜复刻

**输入：** 1张产品图 + 1个参考视频

### Prompt

```
参考视频1的运镜、画面切换节奏，拿图片1的红色超跑进行复刻。
```

| 参考图 | ▶ 参考视频 | ▶ 生成结果 |
|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/4195ddd6d5bada9c308ebca5f5e50cdc4cb511d51d1b4c79b45c0dc724ce0672.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/04f8ce66a74bbb3a999d1065e61f970d6f312029f422552b2672d1fc38cffeb6.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/747a5921482f4d4399e4953046781da0~tplv-e844mpvzdi-image.image) | [![▶ 点击播放](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/03b09c98b31ef148001370cb56b0910fca703c1a33038cf413c8ec48edd74ead.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/d9685df118ff425f83d1052fed65fe43~tplv-e844mpvzdi-image.image) |

---

> **核心技巧：** 动作参考和运镜参考可以来自不同视频，分开说清楚——`参考@视频1的动作` + `参考@视频2的运镜` 各司其职。
