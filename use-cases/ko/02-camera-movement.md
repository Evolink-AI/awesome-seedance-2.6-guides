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
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/a5e4b872d2f6375d179218c12143d0ed198f06144e6628db20952d2a9d1f0d2d.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/6b83e9e3c937feb9dac9603c41ad02432255fe0b95c433adbfa6a70870160f1c.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/9218e45a1dcb749e60b87b4353a7a448883a09c549dbb1fa8e9fcc94e1c5e82c.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/8f1d9354327d1f154dbf0d1a032e04d77f26c1727271caebf8080f9d4d58d6e0.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/e112cd4ab47442269a3ff13a92c6a6b6~tplv-e844mpvzdi-image.image) | [![▶ 재생하려면 클릭](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/b89f2d33c459c8815aac7b4eff8038f12d8a27d8c4c3d99488e4d10e61bb45bb.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/2157b84cfea5489fa7174dd3258d8304~tplv-e844mpvzdi-image.image) |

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
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/a5e4b872d2f6375d179218c12143d0ed198f06144e6628db20952d2a9d1f0d2d.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/1d9f367fe4becc3f7474bcfb27750ccfbd899253f7e31fb4736e03f29b484dcb.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/99626db0ba7b1c05360e8dcce8e08e6d3b4c09dce66dae7407b95e1b80ec2a28.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/c56723387038d5be36c73d2c443298afa89187c903897c4daf4978c92afd0efe.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/fb5658a730394df94c96a3e1a69be21fef074811936483a26a484dde80a846a2.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/641b9205ae867b9b878e78c4600c775c1d018a7b191343afc12708ebc1ea86c7.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/e0633b13a25f4ce5a3ce987978f88805~tplv-e844mpvzdi-image.image) | [![▶ 재생하려면 클릭](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/9c595054db0cb8ba15a1431a3868c8a934abdf27c67d96d4a06c8c76144fb13c.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/b41c26c09a8e4cb8822fb269149cde47~tplv-e844mpvzdi-image.image) |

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
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/ed89d11bcd85e4ef671c0b53c284a40ba40fd16a2d0ed82b5c1ebfb6e5428cbb.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/09603d8bd80d49f18f4d3064dc0cdc6aad215cf0df0760bdeb1bba0a54c957de.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/94baed3c2b594fcaaf352764b8a27241~tplv-e844mpvzdi-image.image) | [![▶ 재생하려면 클릭](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/58436acdf25cd17c6235a2fa08adc1d97e6d6b0551c3df242abda9219b51f7b0.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/c10f7743da3d41f1a74e9397f327f100~tplv-e844mpvzdi-image.image) |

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
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/8b5f8df568c9bc97a0a13a1a5717ea1a72b2dc28fc2b96dd3a4a9b4b99f54fed.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/3f8756ffb8fa500a074c1135a1d254ac00e4a8dc03f76f599c6d9faa190c3b62.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/3cc1bdf1899e4ef9808dd702a0769d52~tplv-e844mpvzdi-image.image) | [![▶ 재생하려면 클릭](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/53e17b0c768967b9832c6e6f5aacf6db168aae658adc07619971e1c4ea2df6df.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/d1f328b1c8de47c3b32e8bc8689a498a~tplv-e844mpvzdi-image.image) |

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
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/e461daef2a7148350ea90e207e162c47e64ad7c94ddd6f74aee1a97be34a481c.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/ff540e5ed109fddb580a5c482d7523343de73297ec3ac9779301d285e6022553.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/ae8523c97bc7f3abab685f5d2d92dd26538be4ab1bddfefa353dc638e0aa43c4.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/15df12e1b590bbffca4594f0bd337863b8ff4e35815c97edee22dfe9148e5c69.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/7ae92fd7a8cb5982731dd0f35bd7e6183df5690b4128fbd824cd1f3603a1c017.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/39e689afd96c6e35755ce69b91d81b621bb780159f1673b0ca3d73039d2072d4.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/24da551247cb462fad3217fade0139c0~tplv-e844mpvzdi-image.image) | [![▶ 재생하려면 클릭](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/27a177fd35216ee2d4966b49f9ec9d3b947323c5a2715e766770dbde3ffb72b5.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/b355b23d500d4ad59e988cff45a20db8~tplv-e844mpvzdi-image.image) |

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
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/5abde80f621a62b6afe72c12d40e814deed6c2e67a32cc33790ee9df5fe80daa.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/b62a862bfaa6c22fc20402ea2f772011f29c9e36f83a6d73b6832ea68f1360da.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/12f3a6a11103ea74afe543ece88653ad0cd9ac80474273c509b12394c1c43857.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/e335c9c45b9344b7be93c00c840749a8~tplv-e844mpvzdi-image.image) | [![▶ ref2](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/2b4044446da404aeff937093fd6fff0ac6f1dda0950100acdd49dbddc9ef24a9.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/a72a4da028d643658eea2bfc41c6cd8e~tplv-e844mpvzdi-image.image) | [![▶ 재생하려면 클릭](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/5232cf658bd73f99f928dc5f3ecc0b52eb3090976ff5652e842a2202d38dce59.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/525d65ee15b544239b4d367136fc3c1b~tplv-e844mpvzdi-image.image) |

---

> **핵심 기법:** 여러 참조 비디오를 사용할 때 각 비디오의 용도를 명확히 지정합니다(움직임 참조/카메라 참조). 모델이 추측하도록 하지 마세요.
