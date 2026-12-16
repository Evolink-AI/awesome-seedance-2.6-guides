🌐 [English](../en/07-continuity.md) | [简体中文](../zh-CN/07-continuity.md) | [繁體中文](../zh-TW/07-continuity.md) | [Español](../es/07-continuity.md) | [日本語](../ja/07-continuity.md) | **[한국어](../ko/07-continuity.md)** | [Türkçe](../tr/07-continuity.md) | [Français](../fr/07-continuity.md) | [Deutsch](../de/07-continuity.md)

---

# 07 · 샷 연속성 (하나의 연속 샷)

> 여러 장면, 여러 공간, 카메라 컷 없음, 부드러운 시각적 전환

> **기능 인덱스:** [01 일관성](01-consistency.md) · [02 카메라 이동](02-camera-movement.md) · [03 창의적 효과](03-creative-effects.md) · [04 스토리 완성](04-story-completion.md) · [05 비디오 확장](05-video-extension.md) · [06 오디오 음성](06-audio-voice.md) · [07 연속성](07-continuity.md) · [08 비디오 편집](08-video-editing.md) · [09 음악 동기화](09-music-sync.md) · [10 감정](10-emotion.md)

---

<a id="case-2-3-7-1"></a>

## 사례 2-3-7-1 · 거리에서 옥상까지 추적 달리기

**입력:** 5개의 장면 이미지

### 프롬프트

```
@image1 @image2 @image3 @image4 @image5, 하나의 연속 샷 추적 카메라. 러너를 거리에서 계단을 올라가고, 복도를 통해, 옥상으로, 마지막으로 도시를 내려다보는 곳까지 추적합니다.
```

| ref1 | ref2 | ref3 | ref4 | ref5 | ▶ 생성 결과 |
|:---:|:---:|:---:|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/7eadc6450322d1a803fc93cfbd0c5c7200977d86222cf23bbd745777ba21ddac.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/1fdf9919629b9f5105049a0dd7d514b8e049501d71da3168dcc5002a14435847.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/04f30b4f6fe78993f5202b351b255237e08a259be2e9d3c3b0e9a3a43a841bb1.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/d44104b2adcdb37a63116c70de9005334264070a10edee4a9e45a255f0ac64f9.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/faf9cd80f343d24db953445417b78fdf1ea7126baff48584cec442fca1e096e3.webp" width="120"> | [![▶ 재생하려면 클릭](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/acc9ddd316bca955c0623e70295bebb7fd6e2587b25d49d212ff9124da7d4720.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/440fe65f08a545929818b296012f34f4~tplv-e844mpvzdi-image.image) |

---

> **핵심 기술:**
> - 명시적 선언을 위해 프롬프트 끝에 "**전체 컷 없음, 하나의 연속 샷**" 추가
> - 여러 이미지를 공간 순서로 배열 (외부에서 내부로, 낮음에서 높음으로) 더 부드러운 전환을 위해
