🌐 [English](../en/06-audio-voice.md) | [简体中文](../zh-CN/06-audio-voice.md) | [繁體中文](../zh-TW/06-audio-voice.md) | [日本語](../ja/06-audio-voice.md) | [日本語](../ja/06-audio-voice.md) | [한국어](../ko/06-audio-voice.md) | [Türkçe](../tr/06-audio-voice.md) | [Français](../fr/06-audio-voice.md) | [Deutsch](../de/06-audio-voice.md)

---

# 06 · より良いトーン、より本物の音

> オーディオを参照してトーン、アクセント、言語を制御します。生成されたビデオには、ビジュアルと完全に一致する効果音とセリフが付属しています

> **機能インデックス:** [01 一貫性](01-consistency.md) · [02 カメラ移動](02-camera-movement.md) · [03 クリエイティブエフェクト](03-creative-effects.md) · [04 ストーリー完成](04-story-completion.md) · [05 ビデオ拡張](05-video-extension.md) · [06 オーディオボイス](06-audio-voice.md) · [07 連続性](07-continuity.md) · [08 ビデオ編集](08-video-editing.md) · [09 音楽同期](09-music-sync.md) · [10 感情](10-emotion.md)

---

<a id="case-2-3-6-0"></a>

## ケース 2-3-6-0 · 魚眼馬の頭 + マルチビデオ効果音参照

**入力:** 3つのリファレンスビデオ

### プロンプト

```
固定カメラ。円形の穴を通して下を見ている中央の魚眼レンズ。@video1の魚眼レンズを参照します。@video2の馬が魚眼レンズを見るようにします。@video1の話す動きを参照します。背景BGMは@video3の効果音を参照します。
```

| ▶ 魚眼レンズ参照 | ▶ 馬参照 | ▶ 生成結果 |
|:---:|
| [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/b249d1ef4ac465433794c047dfacc37b449e0096de9579fad81f7a2307a345d6.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/7ad0c45bc07f49c1bd170dde4d44f7dd~tplv-e844mpvzdi-image.image) | [![▶ ref2](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/5f0eae2fef5ab9ded68230f50f255bda6f08c7dd7777ebdb5b42ad49586964c1.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/2dd68502ec64427283a0582a236e0a80~tplv-e844mpvzdi-image.image) | [![▶ クリックして再生](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/f200fb7e17a4359241f50e536e436b3283b37377f3318f4e5d0ba3d085ce883d.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/03b056e6e1434456b30ae1a3c037ddb6~tplv-e844mpvzdi-image.image) |

---

> **コア技術:**
> - `トーンと音声参照@video1`は話す方法を正確に制御できます
> - 方言（四川/広東語など）をプロンプトに直接書き込むと、モデルが理解します
> - マルチキャラクター対話の場合、各キャラクター名とアクションを明確にラベル付けして、より正確な生成を行います
