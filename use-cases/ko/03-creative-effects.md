🌐 [English](../en/03-creative-effects.md) | [简体中文](../zh-CN/03-creative-effects.md) | [繁體中文](../zh-TW/03-creative-effects.md) | [Español](../es/03-creative-effects.md) | [日本語](../ja/03-creative-effects.md) | **[한국어](../ko/03-creative-effects.md)** | [Türkçe](../tr/03-creative-effects.md) | [Français](../fr/03-creative-effects.md) | [Deutsch](../de/03-creative-effects.md)

---

# 03 · 창의적 템플릿 / 복잡한 효과 정확한 복제

> 창의적인 전환, 완성된 광고, 복잡한 편집 — 참조 비디오가 있으면 모델이 리듬과 시각적 구조를 식별하여 정확하게 복제할 수 있습니다

> **기능 인덱스:** [01 일관성](01-consistency.md) · [02 카메라 이동](02-camera-movement.md) · [03 창의적 효과](03-creative-effects.md) · [04 스토리 완성](04-story-completion.md) · [05 비디오 확장](05-video-extension.md) · [06 오디오 음성](06-audio-voice.md) · [07 연속성](07-continuity.md) · [08 비디오 편집](08-video-editing.md) · [09 음악 동기화](09-music-sync.md) · [10 감정](10-emotion.md)

---

<a id="case-2-3-3-1"></a>

## 사례 2-3-3-1 · SF 안경이 여러 세계를 여행

**입력:** 4개의 장면 이미지 + 1개의 참조 비디오

### 프롬프트

```
@video1의 캐릭터를 @image1로 바꿉니다. @image1은 첫 번째 프레임입니다. 캐릭터가 가상 SF 안경을 씁니다. @video1의 카메라 이동과 근접 궤도 샷을 참조합니다. 3인칭 관점에서 캐릭터의 주관적 관점으로 전환합니다. AI 가상 안경을 통해 셔틀하여 @image2의 깊은 파란 우주에 도착합니다. 여러 우주선이 나타나 거리로 셔틀합니다. 카메라는 우주선을 따라 @image3의 픽셀 세계로 셔틀합니다. 카메라는 픽셀 산과 숲 세계 위를 낮게 날아갑니다. 내부의 나무들이 자라고 나타납니다. 그 후 관점이 위로 기울어져 @image4의 밝은 녹색 텍스처 행성으로 빠르게 셔틀합니다. 카메라는 행성의 표면을 셔틀하고 스킴합니다.
```

| 이미지 1 (캐릭터) | 이미지 2 (우주) | 이미지 3 (픽셀 세계) | 이미지 4 (행성) | ▶ 참조 비디오 | ▶ 생성 결과 |
|:---:|:---:|:---:|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/587dedeee03ffb149c9e3fd2d4a2f9581a1bc267174a96aae5036e63a9025a96.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/f41fc4d58b29584af22503bc1288ab096aa3b1a0904b1ddcc8c1e02807ba423c.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/e23ca3195ba1a1542a617e081b1db496cb3b5136a4218438f9de79440ab2cea4.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/0c7606768b0723795a2653d4e7159c21a0dfec3ba91d548b73571a89a62c2965.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/d3fcfb4bf07c2d660e44d3c64964b57ca3accc2984a97ea75286fd230cd1dd20.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/e651272362e7407092f0178eb67f60b4~tplv-e844mpvzdi-image.image) | [![▶ 재생하려면 클릭](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/20a44eaa77946be07ce8e561f062c3498d86a3fb2cfff38acfd02e8c2c58f5f2.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/c300d4303f5f4cf689e69a7fe0e45085~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-3-2"></a>

## 사례 2-3-3-2 · 어안렌즈 의상 플래시 컷

**입력:** 6개의 이미지 (캐릭터 + 의상) + 1개의 참조 비디오

### 프롬프트

```
첫 번째 이미지에서 모델의 얼굴 특징을 참조합니다. 모델은 참조 이미지 2-6의 의상을 입고 장난스럽고, 차갑고, 귀엽고, 놀라고, 멋진 포즈로 카메라에 접근합니다. 각 포즈는 다른 옷을 입습니다. 각 변경에는 장면 컷이 동반됩니다. @video1의 어안렌즈 효과와 이중 이미지 플래시 눈부심 효과를 참조합니다.
```

| ref1 | ref2 | ref3 | ref4 | ref5 | ref6 | ▶ 참조 효과 | ▶ 생성 결과 |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/b6a5ee66829b4372182e89198dd6ce3465be214536154e818422c8c800b79a4d.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/dc09295f0281dfaffd0e2cd370c4c174dc242841881e1e65a7ba69feafa3f693.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/ab2e05300a62222cf80dbca199d16587cc3da02284add84d1d14fede5ede6c0d.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/fc312dd03dd15bebd84c2aac221965ae63fa9c80aa74ca15548f45240e57bb63.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/7ab9364d26794972418c996f0ac59d93ed1eccd33fc79ecac581e0976c11cef7.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/855775b6d4e6e5fc319168fe8c7a8187e5b8b8a5d617e16446c95f9478591996.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/fcb19819dbdb9ba4f5a969aecd4d1eaf26a1f7dd74fe69845b428062660a80de.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/ee756a29b71e407b9e73d9b68d431e2c~tplv-e844mpvzdi-image.image) | [![▶ 재생하려면 클릭](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/fa8471e7e98057615d8b71557c7f28df2155a7d7f6717a036483f8407ddc057b.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/a0a8aa943ccc46819539251f4dbde669~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-3-3"></a>

## 사례 2-3-3-3 · 다운 재킷 광고 창의적 복제

**입력:** 3개의 이미지 + 1개의 참조 비디오

### 프롬프트

```
참조 비디오에서 광고 창의성을 참조합니다. 제공된 다운 재킷 이미지를 사용하고 거위 다운 이미지와 백조 이미지를 참조합니다. 다음 광고 문구와 함께 제공합니다: "이것은 거위 다운입니다, 이것은 따뜻한 백조입니다, 이것은 입을 수 있는 북극 백조 다운 재킷입니다, 새해를 위해 따뜻하게 입으세요, 따뜻하게 인생을 살아가세요." 새로운 다운 재킷 광고 비디오를 생성합니다.
```

| ref1 | ref2 | ref3 | ▶ 참조 광고 | ▶ 생성 결과 |
|:---:|:---:|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/3022342541c78572378cae0271a042e441f5ec13e8fcdda7f3c1ac8fe45974df.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/b1bae9f4b7e8e5496bee9ba74744602548d2c477d0453e550ce41a7fe4b7a92d.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/251b4818459fced555efe26171dcb778aac73c7d7c3b447a5f34bbb6e4ea0a67.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/729879e1fb65769967d7d38ad8e9aff9815fea16025ea2562d6072010fbc02a6.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/4b733ede94ed4e998bde3c610017b4c7~tplv-e844mpvzdi-image.image) | [![▶ 재생하려면 클릭](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/2ae5e8cee9d71903d7cf4e500f70ac11c5a4a70b0f348ea0603329443022753a.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/b97323b9fa604f68a305b89321e9054b~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-3-4"></a>

## 사례 2-3-3-4 · 먹그림 태극권 무술

**입력:** 1개의 캐릭터 이미지 + 1개의 참조 비디오

### 프롬프트

```
검은색과 흰색 먹그림 스타일. @image1의 캐릭터는 @video1의 효과와 움직임을 참조하여 먹그림 태극권 무술 세그먼트를 수행합니다.
```

| 참조 이미지 | ▶ 참조 움직임 | ▶ 생성 결과 |
|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/ea1a19eb96989c5c48134245df8e1ae85884f3a96f1f3dac5f2723043026f1dd.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/a4062d90e05586faebc96c46d0953fd6156d6aa827f11731feb968c4965f4fd7.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/c699e6e2bb9940db9b0a80c3997dc249~tplv-e844mpvzdi-image.image) | [![▶ 재생하려면 클릭](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/74ba83731a4a9dd4d235cf3a6a0eccfa7b5e0e1f199452ca91d07ba7531dd915.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/41071b2e2685444097fb0823f55a6238~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-3-5"></a>

## 사례 2-3-3-5 · 액체 금속 변신

**입력:** 2개의 이미지 + 1개의 참조 비디오

### 프롬프트

```
@image1의 인물이 액체 금속으로 변신하기 시작합니다. 변신 과정은 @video1의 효과를 참조합니다. 액체 금속은 유동적이고 광택이 있으며 @image2의 최종 형태로 변신합니다.
```

> 위 프롬프트는 응용 예시입니다. 아래 원본 영상은 장미가 천 위로 퍼지면서 옷이 바뀌는 장면입니다. [中文 ↗](../zh-CN/03-creative-effects.md#case-2-3-3-5)

| ref1 | ref2 | ▶ 참고 영상 | ▶ 생성 결과 |
|:---:|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/13b880b1d7ebb231cc5cb416a18faa735c52d55d22ca700a23942d989e77e841.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/010d2d63b3fdc7857f2c3d343f4742f261ec225463ddb1bdb0a96a910dc4ecbc.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/5126ae3af98243beab9ae0d5b3e337bf3d7b9ca5d3746c6786a242d178849a8a.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/662dcc4347fa46bb82289c96dccf9254~tplv-e844mpvzdi-image.image) | [![▶ 재생하려면 클릭](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/c00ad3a98f3ab3a83fdc91ae8ded7ac52209c3a4c5b4838f7273cc9181241f96.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/37492e6d68284b3d825b17afcf8e852c~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-3-6"></a>

## 사례 2-3-3-6 · 3D 입체 영화 포스터

**입력:** 1개의 이미지 + 1개의 참조 비디오

### 프롬프트

```
@image1 포스터는 3D 입체 영화 효과로 변환됩니다. @video1의 입체 효과와 깊이감을 참조합니다. 포스터의 요소들이 화면 밖으로 튀어나오는 듯한 느낌을 만듭니다.
```

> 위 프롬프트는 응용 예시입니다. 아래 원본 영상은 참고 이미지 두 장을 퍼즐처럼 전환하는 장면입니다. [中文 ↗](../zh-CN/03-creative-effects.md#case-2-3-3-6)

| ref1 | ref2 | ▶ 참고 영상 | ▶ 생성 결과 |
|:---:|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/d6d187d0b39e3dcb6ed6c484bc1d531f5af2c60ab8502ffbdd06648e2ea2138d.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/cb2695a859f8054c697a18d58f8f2d9e2264a2c9b3f951904467e52a2ae6b536.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/d906a3444fdd29b5a2013b06e57907012fc53c43ee606bcf11f9ce40d504d5d3.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/f11cb55723f04c16a49ceb944f7a7481~tplv-e844mpvzdi-image.image) | [![▶ 재생하려면 클릭](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/03eb67de2bb774aadad4c0877162a5ce6766a46d2a1423ef2390ef7a7ff00af9.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/ff097e7c4fd5453eb7b10682c2f0dcf6~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-3-7"></a>

## 사례 2-3-3-7 · 황금 입자 제목 시퀀스

**입력:** 1개의 텍스트/로고 이미지 + 1개의 참조 비디오

### 프롬프트

```
검은 화면으로 시작합니다. @video1의 입자 효과와 재료를 참조합니다. 황금 도금 모래 입자가 프레임의 왼쪽에서 오른쪽으로 표류하여 화면을 덮습니다. @video1의 입자 분산 효과를 참조합니다. @image1 텍스트가 프레임의 중앙에 천천히 나타납니다.
```

| 참조 이미지 (텍스트) | ▶ 참조 입자 효과 | ▶ 생성 결과 |
|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/f5700caff1b0d416ee0956d9e5dcbb87c218d99855d4adc253d7b1c1e6723b9e.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/82f8c8f3dfd6d7f4c8b9620386d3842be2df7b42e5d8450005b3976048513665.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/046c0ea5ff2c40318974e23d489fa757~tplv-e844mpvzdi-image.image) | [![▶ 재생하려면 클릭](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/5508780ce1388b490b4ca4107e75a8bab4a35fe6e25006c844942649bb553ecd.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/adb8d196750f44058b63510fa0108e9a~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-3-8"></a>

## 사례 2-3-3-8 · 라면 먹기 추상 퍼포먼스 아트

**입력:** 1개의 캐릭터 이미지 + 1개의 참조 비디오

### 프롬프트

```
@image1의 캐릭터는 @video1의 추상 퍼포먼스 스타일을 참조하여 라면을 먹는 장면을 연기합니다. 움직임은 과장되고 예술적입니다.
```

| 참조 이미지 | ▶ 참조 스타일 | ▶ 생성 결과 |
|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/1d3356d65a81cb8e96d1731d4fa90f8aedfa247bcef192b3ee20cb6725977c0c.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/a3aa85c1fadf8cd2a6dbb0d9ae7d3d8cddcdc99271a57deb508bfc6bcc7868ea.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/92f34bc938bd49b08077a9f0604fcfbf~tplv-e844mpvzdi-image.image) | [![▶ 재생하려면 클릭](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/b8d0d3870d913bece80e3c34880b9550f4923659714663b456f5ab7a3bd48d7b.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/f6144fc5eb7f481b9c6f03dfb45a6d52~tplv-e844mpvzdi-image.image) |

---

> **핵심 기술:**
> - 참조 비디오의 리듬과 시각적 구조가 명확할수록 복제 효과가 좋습니다
> - 여러 참조 이미지를 사용할 때 예상 순서대로 전달하세요
> - 세부 사항이 많을수록 더 정확한 결과를 얻을 수 있습니다
