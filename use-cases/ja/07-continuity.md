🌐 [English](../en/07-continuity.md) | [简体中文](../zh-CN/07-continuity.md) | [繁體中文](../zh-TW/07-continuity.md) | [Español](../es/07-continuity.md) | **[日本語](../ja/07-continuity.md)** | [한국어](../ko/07-continuity.md) | [Türkçe](../tr/07-continuity.md) | [Français](../fr/07-continuity.md) | [Deutsch](../de/07-continuity.md)

---

# 07 · ショット連続性（1つの連続ショット）

> 複数のシーン、複数のスペース、カメラカットなし、スムーズな視覚的遷移

> **機能インデックス:** [01 一貫性](01-consistency.md) · [02 カメラ移動](02-camera-movement.md) · [03 クリエイティブエフェクト](03-creative-effects.md) · [04 ストーリー完成](04-story-completion.md) · [05 ビデオ拡張](05-video-extension.md) · [06 オーディオボイス](06-audio-voice.md) · [07 連続性](07-continuity.md) · [08 ビデオ編集](08-video-editing.md) · [09 音楽同期](09-music-sync.md) · [10 感情](10-emotion.md)

---

<a id="case-2-3-7-1"></a>

## ケース 2-3-7-1 · 街から屋上への追跡走行

**入力:** 5つのシーン画像

### プロンプト

```
@image1 @image2 @image3 @image4 @image5、1つの連続ショット追跡カメラ。ランナーを街から階段を上って、廊下を通って、屋上へ、最後に都市を見下ろすまで追跡します。
```

| ref1 | ref2 | ref3 | ref4 | ref5 | ▶ 生成結果 |
|:---:|:---:|:---:|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/7eadc6450322d1a803fc93cfbd0c5c7200977d86222cf23bbd745777ba21ddac.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/1fdf9919629b9f5105049a0dd7d514b8e049501d71da3168dcc5002a14435847.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/04f30b4f6fe78993f5202b351b255237e08a259be2e9d3c3b0e9a3a43a841bb1.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/d44104b2adcdb37a63116c70de9005334264070a10edee4a9e45a255f0ac64f9.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/faf9cd80f343d24db953445417b78fdf1ea7126baff48584cec442fca1e096e3.webp" width="120"> | [![▶ クリックして再生](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/acc9ddd316bca955c0623e70295bebb7fd6e2587b25d49d212ff9124da7d4720.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/440fe65f08a545929818b296012f34f4~tplv-e844mpvzdi-image.image) |

---

> **コア技術:**
> - プロンプトの最後に「**カット全体なし、1つの連続ショット**」を追加して明示的に宣言します
> - 複数の画像を空間順序で配置します（外から内へ、低から高へ）より滑らかな遷移のために
