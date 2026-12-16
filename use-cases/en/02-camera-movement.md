🌐 **English** | [简体中文](../zh-CN/02-camera-movement.md) | [繁體中文](../zh-TW/02-camera-movement.md) | [Español](../es/02-camera-movement.md) | [日本語](../ja/02-camera-movement.md) | [한국어](../ko/02-camera-movement.md) | [Türkçe](../tr/02-camera-movement.md) | [Français](../fr/02-camera-movement.md) | [Deutsch](../de/02-camera-movement.md)

# 02 · Precise Camera Movement and Action Replication

> Upload a reference video, the model identifies lens language and action rhythm, precisely replicates to new scenes


> **Capability Index:** [01 Consistency](01-consistency.md) · [02 Camera Movement](02-camera-movement.md) · [03 Creative Effects](03-creative-effects.md) · [04 Story Completion](04-story-completion.md) · [05 Video Extension](05-video-extension.md) · [06 Audio Voice](06-audio-voice.md) · [07 Continuity](07-continuity.md) · [08 Video Editing](08-video-editing.md) · [09 Music Sync](09-music-sync.md) · [10 Emotion](10-emotion.md)

---

<a id="case-2-3-2-1"></a>

## Case 2-3-2-1 · Hitchcock Zoom + Robotic Arm Orbit

**Input:** 3 images + 1 reference video

### Prompt

```
Reference the man's image from @image1. He is in the elevator from @image2. Completely reference all camera movement effects and the protagonist's facial expressions from @video1. When the protagonist is frightened, apply Hitchcock zoom effect. Then several orbiting shots showing the elevator interior perspective. The elevator doors open, follow the camera walking out of the elevator. The scene outside the elevator references @image3. The man looks around. Reference @video1 using robotic arm multi-angle following the character's line of sight.
```

| Image 1 (Character) | Image 2 (Elevator) | Image 3 (Outside Elevator) | ▶ Reference Camera Movement | ▶ Generated Result |
|:---:|:---:|:---:|:---:|:---:|
| <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/e16ee46ee8d4489b8f5f6c5136b2fb00~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/06dbe42effdc4eed8fabe6b2f2e3d465~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/5b2669027357498b948cd7037dda9ed5~tplv-e844mpvzdi-image.image" width="120"> | [![▶ ref1](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/f36edb60ae94471280ed56ffdd48d050~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/e112cd4ab47442269a3ff13a92c6a6b6~tplv-e844mpvzdi-image.image) | [![▶ Click to Play](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/6d57d8e22d7d4d6e9917446362c4259f~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/2157b84cfea5489fa7174dd3258d8304~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-2-2"></a>

## Case 2-3-2-2 · Corner Chase + Multi-Scene Tracking

**Input:** 5 scene images + 1 reference video

### Prompt

```
Reference the man's image from @image1. He is in the corridor from @image2. Completely reference all camera movement effects and the protagonist's facial expressions from @video1. The camera follows the protagonist running around the corner in @image2, then in the long corridor of @image3, the camera transitions from a rear tracking perspective to an orbit around the protagonist's front. The camera then pans right 90 degrees to shoot the fork in the road from @image4, stops abruptly then pans right 180 degrees, close-up shot of the protagonist's front face. The protagonist is panting heavily. The camera follows the protagonist's perspective orbiting around to observe the surroundings, referencing the rapid left-right orbiting camera movement from @video1 to showcase the scene. Then pull back to @image5, continue tracking the protagonist's side profile running.
```

| ref1 | ref2 | ref3 | ref4 | ref5 | ▶ Reference Camera Movement | ▶ Generated Result |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/e16ee46ee8d4489b8f5f6c5136b2fb00~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/3bbd3c4bee5c49a3a02a11201d64685c~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/e84a70b38f2d48cf8dbd42f987b99cb9~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/00752d9d28bb40d5a74285575a74920a~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/f5a3fc2df0ee4092bee4a01668698f44~tplv-e844mpvzdi-image.image" width="120"> | [![▶ ref1](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/c230dee170ed4938b87f33a34e087a2c~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/e0633b13a25f4ce5a3ce987978f88805~tplv-e844mpvzdi-image.image) | [![▶ Click to Play](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/3530162c525349239ac7b6ab3d15fced~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/b41c26c09a8e4cb8822fb269149cde47~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-2-3"></a>

## Case 2-3-2-3 · Product Rotation Close-up (Tablet)

**Input:** 1 product image + 1 reference video

### Prompt

```
@image1 tablet as the main subject. Camera movement references @video1. Push in to a close-up of the screen. After rotating the camera, the tablet flips to show its full view. The data stream on the screen continuously changes. The surrounding environment gradually transforms into a sci-fi style data space.
```

| Reference Image | ▶ Reference Camera Movement | ▶ Generated Result |
|:---:|:---:|:---:|
| <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/b20b2b68097f4115a5c6c9a985df0bd9~tplv-e844mpvzdi-image.image" width="120"> | [![▶ ref1](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/380712ed2ac84756bcab702baa9744cb~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/94baed3c2b594fcaaf352764b8a27241~tplv-e844mpvzdi-image.image) | [![▶ Click to Play](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/c2a4f9223af44f40a9c2893da3f239d0~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/c10f7743da3d41f1a74e9397f327f100~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-2-4"></a>

## Case 2-3-2-4 · Dance Moves + Push-Pull Camera Movement

**Input:** 1 character image + 1 reference video

### Prompt

```
@image1 female star as the main subject. Reference the camera movement style from @video1 with rhythmic push-pull pan movements. The star's movements also reference the dance moves from the female character in @video1, performing energetically on stage.
```

| Reference Image | ▶ Reference Movement | ▶ Generated Result |
|:---:|:---:|:---:|
| <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/106ad053b3e343fba8a28cffc84ec68f~tplv-e844mpvzdi-image.image" width="120"> | [![▶ ref1](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/6383801ead634383aec76a7f0c59c6f8~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/3cc1bdf1899e4ef9808dd702a0769d52~tplv-e844mpvzdi-image.image) | [![▶ Click to Play](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/daf14f4522b24bad865a136423962304~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/d1f328b1c8de47c3b32e8bc8689a498a~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-2-5"></a>

## Case 2-3-2-5 · Multi-Character Combat (Maple Leaf Forest)

**Input:** 5 character/scene images + 1 reference video

### Prompt

```
Reference @image1 @image2 long spear character, @image3 @image4 dual sword character. Mimic the movements from @video1. Combat takes place in the maple leaf forest from @image5.
```

| ref1 | ref2 | ref3 | ref4 | ref5 | ▶ Reference Movement | ▶ Generated Result |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/a9d9dbc81e1a477b9f4ba5af8abbd6d8~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/4657dfed00214fa68e0e24c4bef18ca8~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/1d6df8ba661f43a6b3405cdc97ada26a~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/dd287b533558436cb9d5353073847333~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/ce0c1c36fa864818833b8612364736bc~tplv-e844mpvzdi-image.image" width="120"> | [![▶ ref1](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/3b9381991f8e474a8c6ea9267f9ff7fb~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/24da551247cb462fad3217fade0139c0~tplv-e844mpvzdi-image.image) | [![▶ Click to Play](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/01d0ac229a4b4d80b02da9041904d6cf~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/b355b23d500d4ad59e988cff45a20db8~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-2-6"></a>

## Case 2-3-2-6 · Combat + Orbiting Camera Movement (Dual Video Reference)

**Input:** 2 images + 2 reference videos

### Prompt

```
Reference the character movements from video1. Reference the orbiting camera lens language from video2. Generate a combat scene between character 1 and character 2. The combat takes place under a starry night. White dust rises during the combat. The combat scene is very elaborate with a tense atmosphere.
```

| ref1 | ref2 | ▶ Movement Reference | ▶ Camera Movement Reference | ▶ Generated Result |
|:---:|:---:|:---:|:---:|:---:|
| <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/3a3b1147ee8546ceb85c7ff06d9b14b7~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/52dfd086a3084879ac3470603050c06b~tplv-e844mpvzdi-image.image" width="120"> | [![▶ ref1](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/7c574fce22da439fa766e8a13dd29520~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/e335c9c45b9344b7be93c00c840749a8~tplv-e844mpvzdi-image.image) | [![▶ ref2](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/435ea8e1d0e44844bc248c38a9a1b9bc~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/a72a4da028d643658eea2bfc41c6cd8e~tplv-e844mpvzdi-image.image) | [![▶ Click to Play](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/b0ea575e95d946eb8f94c2b41faf0602~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/525d65ee15b544239b4d367136fc3c1b~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-2-7"></a>

## Case 2-3-2-7 · Supercar Advertisement Camera Movement Replication

**Input:** 1 product image + 1 reference video

### Prompt

```
Reference the camera movement and scene transition rhythm from video1. Replicate with the red supercar from image1.
```

| Reference Image | ▶ Reference Video | ▶ Generated Result |
|:---:|:---:|:---:|
| <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/4d1f4ca8622a4eecbe8ac61efeecf946~tplv-e844mpvzdi-image.image" width="120"> | [![▶ ref1](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/de2b1889cc16429abb91d77396ad54ef~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/747a5921482f4d4399e4953046781da0~tplv-e844mpvzdi-image.image) | [![▶ Click to Play](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/2d0cb90472d745b7ab15e9ba927aa9f4~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/d9685df118ff425f83d1052fed65fe43~tplv-e844mpvzdi-image.image) |

---

> **Core Technique:** Action reference and camera movement reference can come from different videos. Separate them clearly — `reference @video1 for movement` + `reference @video2 for camera movement` each serves its purpose.
