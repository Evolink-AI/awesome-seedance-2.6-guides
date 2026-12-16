🌐 [English](../en/04-story-completion.md) | [简体中文](../zh-CN/04-story-completion.md) | [繁體中文](../zh-TW/04-story-completion.md) | [Español](../es/04-story-completion.md) | **[日本語](../ja/04-story-completion.md)** | [한국어](../ko/04-story-completion.md) | [Türkçe](../tr/04-story-completion.md) | [Français](../fr/04-story-completion.md) | [Deutsch](../de/04-story-completion.md)

---

# 04 · モデルの創造性とストーリー完成能力

> コミック、ストーリーボードスクリプト、いくつかのスタイル画像を与えます — モデルは自動的にストーリープロットと視覚的ロジックを完成させます

> **機能インデックス:** [01 一貫性](01-consistency.md) · [02 カメラ移動](02-camera-movement.md) · [03 クリエイティブエフェクト](03-creative-effects.md) · [04 ストーリー完成](04-story-completion.md) · [05 ビデオ拡張](05-video-extension.md) · [06 オーディオボイス](06-audio-voice.md) · [07 連続性](07-continuity.md) · [08 ビデオ編集](08-video-editing.md) · [09 音楽同期](09-music-sync.md) · [10 感情](10-emotion.md)

---

<a id="case-2-3-4-1"></a>

## ケース 2-3-4-1 · コミックパネル動的解釈

**入力:** 1つのコミック画像 + 1つのリファレンスビデオ

### プロンプト

```
@image1を左から右へ、上から下へ順序で解釈します。キャラクターの対話を画像内のテキストと一致させます。シーン遷移と主要なプロット地点に特殊効果音を追加します。全体的なスタイルはユーモアと機知に富んでいます。@video1の解釈スタイルを参照します。
```

| リファレンスコミック | ▶ リファレンス解釈スタイル | ▶ 生成結果 |
|:---:|:---:|:---:|
| <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/e321ec2dfee54790ad8f4842db68035e~tplv-e844mpvzdi-compress:q75.webp" width="120"> | [![▶ ref1](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/e321ec2dfee54790ad8f4842db68035e~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/fc72e1ac6e054d1ea9f9e9bee41f28a6~tplv-e844mpvzdi-image.image) | [![▶ クリックして再生](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/babc0911879549069f0e094cc8c2fcea~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/efc80e89587f4f5baba7acd1cebdb0f5~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-4-2"></a>

## ケース 2-3-4-2 · ストーリーボードスクリプトからビデオへ

**入力:** 1つのストーリーボードスクリプト画像

### プロンプト

```
ドキュメンタリーのための@image1からストーリーボードスクリプトを参照します。@image1からショット構成、カメラアングル、カメラ移動、ビジュアル、およびコピーを参照します。「子供時代の四季」についての15秒のヒーリングスタイルのオープニングを作成します。
```

| ストーリーボードスクリプト | ▶ 生成結果 |
|:---:|:---:|
| <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/0946e7bbb8024af9a637f83530d401fc~tplv-e844mpvzdi-image.image" width="120"> | [![▶ クリックして再生](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/5890a38f77534aeda2b8b14e9bde4774~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/80c808df59d74c70971b568e5b806f65~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-4-3"></a>

## ケース 2-3-4-3 · 画像感情拡張からビデオへ

**入力:** 5つのスタイル画像 + 1つのリファレンスビデオ（オーディオ）

### プロンプト

```
@video1からオーディオを参照します。@image1、@image2、@image3、@image4、@image5をインスピレーションとして、感情的なビデオに拡張します。背景音楽は@video1を参照します。
```

| ref1 | ref2 | ref3 | ref4 | ref5 | ▶ 生成結果 |
|:---:|:---:|:---:|:---:|:---:|:---:|
| <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/d7d4cc73433745949ae97522d0fe3649~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/2168d49e60b94765859c3c0ece7c1eca~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/5b3d7b33de42442c8a6da1fbd807c57a~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/97fe26774f644552897fb2ad85fbefc2~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/f52c583124fb488a9fadc99c9d48200d~tplv-e844mpvzdi-image.image" width="120"> | [![▶ クリックして再生](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/88c86b0383ee490d949c9f2d6aede27c~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/6cc53c5e4501447b909aed85a6c61c1e~tplv-e844mpvzdi-image.image) |

---

> **コア技術:** ストーリーボード画像はテキスト説明よりも正確です — モデルはショット構成、カメラアングル、シーン遷移を直接理解できます。ストーリーボードがある場合は使用してください。
