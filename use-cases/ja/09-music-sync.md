🌐 [English](../en/09-music-sync.md) | [简体中文](../zh-CN/09-music-sync.md) | [繁體中文](../zh-TW/09-music-sync.md) | [Español](../es/09-music-sync.md) | **[日本語](../ja/09-music-sync.md)** | [한국어](../ko/09-music-sync.md) | [Türkçe](../tr/09-music-sync.md) | [Français](../fr/09-music-sync.md) | [Deutsch](../de/09-music-sync.md)

---

# 09 · 音楽同期

> リファレンスビデオの音楽リズムを参照し、画像/シーンはビートで切り替わり、強いリズム感

> **機能インデックス:** [01 一貫性](01-consistency.md) · [02 カメラ移動](02-camera-movement.md) · [03 クリエイティブエフェクト](03-creative-effects.md) · [04 ストーリー完成](04-story-completion.md) · [05 ビデオ拡張](05-video-extension.md) · [06 オーディオボイス](06-audio-voice.md) · [07 連続性](07-continuity.md) · [08 ビデオ編集](08-video-editing.md) · [09 音楽同期](09-music-sync.md) · [10 感情](10-emotion.md)

---

<a id="case-2-3-9-1"></a>

## ケース 2-3-9-1 · ファッション衣装変更同期

**入力:** 4つの画像 + 1つのリファレンスビデオ（リズム）

### プロンプト

```
ポスターの女の子は衣装を変え続けます。衣装スタイルは@image1 @image2を参照します。彼女は@image3からバッグを持っています。ビデオリズムは@videoを参照します。
```

| ref1 | ref2 | ref3 | ref4 | ▶ リファレンスリズム | ▶ 生成結果 |
|:---:|:---:|:---:|:---:|:---:|:---:|
| <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/05c4333100fc4244b649f35b321d8ec8~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/b608f4369a054dbca43ef8b2c5e9660a~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/9a81275fc09347e2907a347ad67a1d3b~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/81f5d0e78b7e4b1fbf0c102c233d3b79~tplv-e844mpvzdi-image.image" width="120"> | [![▶ ref1](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/df4d50fc107f42cea6d92cae97725c39~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/c0f7677bc9ea40b6877d19822e877b9b~tplv-e844mpvzdi-image.image) | [![▶ クリックして再生](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/b4d0903b4be34e2abf569b0ff7dd745c~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/32500bb099c84b9f8f21f695043b6b27~tplv-e844mpvzdi-image.image) |

---

> **コア技術:**
> - リファレンスビデオの音楽リズムが明らかなほど、同期効果が良くなります
> - モデルに「必要に応じてショット構成を調整できます」と言うことで、より自然な同期のための調整スペースを与えることができます
> - 複数の画像を予想される出現順序で渡します
