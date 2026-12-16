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
| <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/e16ee46ee8d4489b8f5f6c5136b2fb00~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/06dbe42effdc4eed8fabe6b2f2e3d465~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/5b2669027357498b948cd7037dda9ed5~tplv-e844mpvzdi-image.image" width="120"> | [![▶ ref1](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/f36edb60ae94471280ed56ffdd48d050~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/e112cd4ab47442269a3ff13a92c6a6b6~tplv-e844mpvzdi-image.image) | [![▶ 点击播放](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/6d57d8e22d7d4d6e9917446362c4259f~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/2157b84cfea5489fa7174dd3258d8304~tplv-e844mpvzdi-image.image) |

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
| <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/e16ee46ee8d4489b8f5f6c5136b2fb00~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/3bbd3c4bee5c49a3a02a11201d64685c~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/e84a70b38f2d48cf8dbd42f987b99cb9~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/00752d9d28bb40d5a74285575a74920a~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/f5a3fc2df0ee4092bee4a01668698f44~tplv-e844mpvzdi-image.image" width="120"> | [![▶ ref1](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/c230dee170ed4938b87f33a34e087a2c~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/e0633b13a25f4ce5a3ce987978f88805~tplv-e844mpvzdi-image.image) | [![▶ 点击播放](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/3530162c525349239ac7b6ab3d15fced~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/b41c26c09a8e4cb8822fb269149cde47~tplv-e844mpvzdi-image.image) |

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
| <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/b20b2b68097f4115a5c6c9a985df0bd9~tplv-e844mpvzdi-image.image" width="120"> | [![▶ ref1](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/380712ed2ac84756bcab702baa9744cb~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/94baed3c2b594fcaaf352764b8a27241~tplv-e844mpvzdi-image.image) | [![▶ 点击播放](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/c2a4f9223af44f40a9c2893da3f239d0~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/c10f7743da3d41f1a74e9397f327f100~tplv-e844mpvzdi-image.image) |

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
| <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/106ad053b3e343fba8a28cffc84ec68f~tplv-e844mpvzdi-image.image" width="120"> | [![▶ ref1](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/6383801ead634383aec76a7f0c59c6f8~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/3cc1bdf1899e4ef9808dd702a0769d52~tplv-e844mpvzdi-image.image) | [![▶ 点击播放](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/daf14f4522b24bad865a136423962304~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/d1f328b1c8de47c3b32e8bc8689a498a~tplv-e844mpvzdi-image.image) |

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
| <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/a9d9dbc81e1a477b9f4ba5af8abbd6d8~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/4657dfed00214fa68e0e24c4bef18ca8~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/1d6df8ba661f43a6b3405cdc97ada26a~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/dd287b533558436cb9d5353073847333~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/ce0c1c36fa864818833b8612364736bc~tplv-e844mpvzdi-image.image" width="120"> | [![▶ ref1](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/3b9381991f8e474a8c6ea9267f9ff7fb~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/24da551247cb462fad3217fade0139c0~tplv-e844mpvzdi-image.image) | [![▶ 点击播放](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/01d0ac229a4b4d80b02da9041904d6cf~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/b355b23d500d4ad59e988cff45a20db8~tplv-e844mpvzdi-image.image) |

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
| <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/3a3b1147ee8546ceb85c7ff06d9b14b7~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/52dfd086a3084879ac3470603050c06b~tplv-e844mpvzdi-image.image" width="120"> | [![▶ ref1](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/7c574fce22da439fa766e8a13dd29520~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/e335c9c45b9344b7be93c00c840749a8~tplv-e844mpvzdi-image.image) | [![▶ ref2](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/435ea8e1d0e44844bc248c38a9a1b9bc~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/a72a4da028d643658eea2bfc41c6cd8e~tplv-e844mpvzdi-image.image) | [![▶ 点击播放](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/b0ea575e95d946eb8f94c2b41faf0602~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/525d65ee15b544239b4d367136fc3c1b~tplv-e844mpvzdi-image.image) |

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
| <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/4d1f4ca8622a4eecbe8ac61efeecf946~tplv-e844mpvzdi-image.image" width="120"> | [![▶ ref1](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/de2b1889cc16429abb91d77396ad54ef~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/747a5921482f4d4399e4953046781da0~tplv-e844mpvzdi-image.image) | [![▶ 点击播放](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/2d0cb90472d745b7ab15e9ba927aa9f4~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/d9685df118ff425f83d1052fed65fe43~tplv-e844mpvzdi-image.image) |

---

> **核心技巧：** 动作参考和运镜参考可以来自不同视频，分开说清楚——`参考@视频1的动作` + `参考@视频2的运镜` 各司其职。
