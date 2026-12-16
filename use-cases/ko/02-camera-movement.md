🌐 [English](../en/02-camera-movement.md) | [简体中文](../zh-CN/02-camera-movement.md) | [繁體中文](../zh-TW/02-camera-movement.md) | [Español](../es/02-camera-movement.md) | [日本語](../ja/02-camera-movement.md) | **한국어** | [Türkçe](../tr/02-camera-movement.md) | [Français](../fr/02-camera-movement.md) | [Deutsch](../de/02-camera-movement.md)

---

# 02 · 정확한 카메라 움직임 및 액션 복제

> 참조 비디오를 업로드하면 모델이 렌즈 언어와 액션 리듬을 식별하고 새로운 장면에 정확하게 복제합니다

> **기능 인덱스:** [01 일관성](01-consistency.md) · [02 카메라 움직임](02-camera-movement.md) · [03 창의적 효과](03-creative-effects.md) · [04 스토리 완성](04-story-completion.md) · [05 비디오 확장](05-video-extension.md) · [06 오디오 음성](06-audio-voice.md) · [07 연속성](07-continuity.md) · [08 비디오 편집](08-video-editing.md) · [09 음악 동기화](09-music-sync.md) · [10 감정 표현](10-emotion.md)

---

<a id="case-2-3-2-1"></a>

## 사례 2-3-2-1 · 히치콕 줌 + 로봇 팔 궤도

**입력:** 3개 이미지 + 1개 참조 비디오

### 프롬프트

```
@image1에서 남자의 이미지를 참조합니다. 그는 @image2의 엘리베이터에 있습니다. @video1의 모든 카메라 움직임 효과와 주인공의 얼굴 표정을 완전히 참조합니다. 주인공이 두려워할 때 히치콕 줌 효과를 적용합니다. 그 다음 엘리베이터 내부 관점을 보여주는 여러 궤도 샷. 엘리베이터 문이 열리고 카메라가 엘리베이터에서 나가는 것을 따릅니다. 엘리베이터 외부의 장면은 @image3을 참조합니다. 남자가 주변을 둘러봅니다. @video1을 참조하여 로봇 팔 다중 각도로 캐릭터의 시선을 따릅니다.
```

| 이미지 1(캐릭터) | 이미지 2(엘리베이터) | 이미지 3(엘리베이터 외부) | ▶ 참조 카메라 움직임 | ▶ 생성 결과 |
|:---:|:---:|:---:|:---:|:---:|
| <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/e16ee46ee8d4489b8f5f6c5136b2fb00~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/06dbe42effdc4eed8fabe6b2f2e3d465~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/5b2669027357498b948cd7037dda9ed5~tplv-e844mpvzdi-image.image" width="120"> | [![▶ ref1](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/f36edb60ae94471280ed56ffdd48d050~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/e112cd4ab47442269a3ff13a92c6a6b6~tplv-e844mpvzdi-image.image) | [![▶ 재생하려면 클릭](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/6d57d8e22d7d4d6e9917446362c4259f~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/2157b84cfea5489fa7174dd3258d8304~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-2-2"></a>

## 사례 2-3-2-2 · 모서리 추격 + 다중 장면 추적

**입력:** 5개 장면 이미지 + 1개 참조 비디오

### 프롬프트

```
@image1에서 남자의 이미지를 참조합니다. 그는 @image2의 복도에 있습니다. @video1의 모든 카메라 움직임 효과와 주인공의 얼굴 표정을 완전히 참조합니다. 카메라는 @image2의 모서리를 돌아 달리는 주인공을 따르고, @image3의 긴 복도에서 카메라는 후방 추적 관점에서 주인공의 앞쪽 궤도로 전환됩니다. 카메라는 오른쪽으로 90도 팬하여 @image4에서 길의 갈림길을 촬영하고, 갑자기 멈춘 후 오른쪽으로 180도 팬하여 주인공의 정면 클로즈업 샷. 주인공은 숨을 헐떡이고 있습니다. 카메라는 주인공의 관점을 따라 궤도를 그리며 주변을 관찰하고, @video1의 빠른 좌우 궤도 카메라 움직임을 참조하여 장면을 표시합니다. 그 다음 @image5로 돌아가 주인공의 측면 프로필 달리기 추적을 계속합니다.
```

| ref1 | ref2 | ref3 | ref4 | ref5 | ▶ 참조 카메라 움직임 | ▶ 생성 결과 |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/e16ee46ee8d4489b8f5f6c5136b2fb00~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/3bbd3c4bee5c49a3a02a11201d64685c~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/e84a70b38f2d48cf8dbd42f987b99cb9~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/00752d9d28bb40d5a74285575a74920a~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/f5a3fc2df0ee4092bee4a01668698f44~tplv-e844mpvzdi-image.image" width="120"> | [![▶ ref1](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/c230dee170ed4938b87f33a34e087a2c~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/e0633b13a25f4ce5a3ce987978f88805~tplv-e844mpvzdi-image.image) | [![▶ 재생하려면 클릭](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/3530162c525349239ac7b6ab3d15fced~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/b41c26c09a8e4cb8822fb269149cde47~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-2-3"></a>

## 사례 2-3-2-3 · 제품 회전 클로즈업(태블릿)

**입력:** 1개 제품 이미지 + 1개 참조 비디오

### 프롬프트

```
@image1 태블릿을 주요 피사체로. 카메라 움직임은 @video1을 참조합니다. 화면의 클로즈업으로 푸시인. 카메라를 회전한 후 태블릿이 뒤집혀 전체 보기를 표시합니다. 화면의 데이터 스트림이 계속 변합니다. 주변 환경이 점차 SF 스타일의 데이터 공간으로 변환됩니다.
```

| 참조 이미지 | ▶ 참조 카메라 움직임 | ▶ 생성 결과 |
|:---:|:---:|:---:|
| <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/b20b2b68097f4115a5c6c9a985df0bd9~tplv-e844mpvzdi-image.image" width="120"> | [![▶ ref1](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/380712ed2ac84756bcab702baa9744cb~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/94baed3c2b594fcaaf352764b8a27241~tplv-e844mpvzdi-image.image) | [![▶ 재생하려면 클릭](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/c2a4f9223af44f40a9c2893da3f239d0~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/c10f7743da3d41f1a74e9397f327f100~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-2-4"></a>

## 사례 2-3-2-4 · 댄스 무브 + 푸시풀 카메라 움직임

**입력:** 1개 캐릭터 이미지 + 1개 참조 비디오

### 프롬프트

```
@image1 여성 스타를 주요 피사체로. @video1의 카메라 움직임 스타일을 리드미컬한 푸시풀 팬 움직임으로 참조합니다. 스타의 움직임은 @video1의 여성 캐릭터의 댄스 무브도 참조하며 무대에서 활기차게 공연합니다.
```

| 참조 이미지 | ▶ 참조 무브 | ▶ 생성 결과 |
|:---:|:---:|:---:|
| <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/106ad053b3e343fba8a28cffc84ec68f~tplv-e844mpvzdi-image.image" width="120"> | [![▶ ref1](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/6383801ead634383aec76a7f0c59c6f8~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/3cc1bdf1899e4ef9808dd702a0769d52~tplv-e844mpvzdi-image.image) | [![▶ 재생하려면 클릭](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/daf14f4522b24bad865a136423962304~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/d1f328b1c8de47c3b32e8bc8689a498a~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-2-5"></a>

## 사례 2-3-2-5 · 다중 캐릭터 전투(단풍나무 숲)

**입력:** 5개 캐릭터/장면 이미지 + 1개 참조 비디오

### 프롬프트

```
@image1과 @image2에서 2개 캐릭터. 장면은 @image3의 단풍나무 숲에 있습니다. @video1에서 전투 동작과 카메라 움직임을 참조합니다. 2개 캐릭터가 단풍잎이 흩날리는 숲에서 격렬하게 전투합니다. 카메라는 여러 각도에서 전투 장면을 캡처하고 @image4와 @image5의 환경 세부사항을 참조합니다. 전투 장면은 역동적이고 시각적 임팩트로 가득합니다.
```

| ref1 | ref2 | ref3 | ref4 | ref5 | ▶ 참조 전투 | ▶ 생성 결과 |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/a9d9dbc81e1a477b9f4ba5af8abbd6d8~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/4657dfed00214fa68e0e24c4bef18ca8~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/1d6df8ba661f43a6b3405cdc97ada26a~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/dd287b533558436cb9d5353073847333~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/ce0c1c36fa864818833b8612364736bc~tplv-e844mpvzdi-image.image" width="120"> | [![▶ ref1](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/3b9381991f8e474a8c6ea9267f9ff7fb~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/24da551247cb462fad3217fade0139c0~tplv-e844mpvzdi-image.image) | [![▶ 재생하려면 클릭](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/01d0ac229a4b4d80b02da9041904d6cf~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/b355b23d500d4ad59e988cff45a20db8~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-2-6"></a>

## 사례 2-3-2-6 · 전투 + 궤도 카메라 움직임(이중 비디오 참조)

**입력:** 2개 이미지 + 2개 참조 비디오

### 프롬프트

```
video1에서 캐릭터 움직임을 참조합니다. video2에서 궤도 카메라 렌즈 언어를 참조합니다. 캐릭터 1과 캐릭터 2 사이의 전투 장면을 생성합니다. 전투는 별이 가득한 밤 하늘 아래에서 일어납니다. 전투 중 흰 먼지가 솟아오릅니다. 전투 장면은 매우 정교하고 긴장된 분위기입니다.
```

| ref1 | ref2 | ▶ 움직임 참조 | ▶ 카메라 움직임 참조 | ▶ 생성 결과 |
|:---:|:---:|:---:|:---:|:---:|
| <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/3a3b1147ee8546ceb85c7ff06d9b14b7~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/52dfd086a3084879ac3470603050c06b~tplv-e844mpvzdi-image.image" width="120"> | [![▶ ref1](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/7c574fce22da439fa766e8a13dd29520~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/e335c9c45b9344b7be93c00c840749a8~tplv-e844mpvzdi-image.image) | [![▶ ref2](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/435ea8e1d0e44844bc248c38a9a1b9bc~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/a72a4da028d643658eea2bfc41c6cd8e~tplv-e844mpvzdi-image.image) | [![▶ 재생하려면 클릭](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/b0ea575e95d946eb8f94c2b41faf0602~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/525d65ee15b544239b4d367136fc3c1b~tplv-e844mpvzdi-image.image) |

---

> **핵심 기법:** 여러 참조 비디오를 사용할 때 각 비디오의 용도를 명확히 지정합니다(움직임 참조/카메라 참조). 모델이 추측하도록 하지 마세요.
