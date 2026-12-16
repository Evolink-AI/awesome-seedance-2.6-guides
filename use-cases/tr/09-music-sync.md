🌐 [English](../en/09-music-sync.md) | [简体中文](../zh-CN/09-music-sync.md) | [繁體中文](../zh-TW/09-music-sync.md) | [Español](../es/09-music-sync.md) | [日本語](../ja/09-music-sync.md) | [한국어](../ko/09-music-sync.md) | **[Türkçe](../tr/09-music-sync.md)** | [Français](../fr/09-music-sync.md) | [Deutsch](../de/09-music-sync.md)

---

# 09 · Müzik Senkronizasyonu

> Referans videonun müzik ritmine başvurun, görüntüler/sahneler ritimde değişir, güçlü ritim hissi

> **Yetenek İndeksi:** [01 Tutarlılık](01-consistency.md) · [02 Kamera Hareketi](02-camera-movement.md) · [03 Yaratıcı Efektler](03-creative-effects.md) · [04 Hikaye Tamamlama](04-story-completion.md) · [05 Video Uzantısı](05-video-extension.md) · [06 Ses Sesi](06-audio-voice.md) · [07 Süreklilik](07-continuity.md) · [08 Video Düzenleme](08-video-editing.md) · [09 Müzik Senkronizasyonu](09-music-sync.md) · [10 Duygu](10-emotion.md)

---

<a id="case-2-3-9-1"></a>

## Durum 2-3-9-1 · Moda Kıyafet Değişimi Senkronizasyonu

**Giriş:** 4 görüntü + 1 referans video (ritim)

### İstem

```
Posterdeki kız kıyafetleri değiştirmeye devam ediyor. Kıyafet stilleri @image1 @image2'yi referans alır. @image3'ten çantayı tutuyor. Video ritimleri @video'yu referans alır.
```

| ref1 | ref2 | ref3 | ref4 | ▶ Referans Ritimleri | ▶ Oluşturulan Sonuç |
|:---:|:---:|:---:|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/0de1f48fe728523d737c5c9b5aec30f9c3379cd2f6897a0db64f178a2a3128f2.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/f86a583708425c0bebbd04335a54036566192a16088f5513cbb98f9595a1dd09.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/d2b32f59a576e77dde6bb35b3bd6ca83cf97b84706f5967a62ff843b1437b5e5.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/ae86af899aaaa22ca1e5ca7469b50c77126369175be6cd76ea14c1e519e01b8f.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/632f21b927452267f649a72062aae727c67823c255516f11e3837315f919b3d2.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/c0f7677bc9ea40b6877d19822e877b9b~tplv-e844mpvzdi-image.image) | [![▶ Oynatmak İçin Tıklayın](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/d82b3938c6acffaea8675c795c7fe99df97ca8fb38078258ad9d1a5794958830.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/32500bb099c84b9f8f21f695043b6b27~tplv-e844mpvzdi-image.image) |

---

> **Temel Teknik:**
> - Referans videonun müzik ritimleri ne kadar belirgin olursa, senkronizasyon etkisi o kadar iyi olur
> - Modele "gerektiğinde çekim bileşimini ayarlayabilir" diyerek, daha doğal senkronizasyon için ayarlama alanı verebilirsiniz
> - Beklenen görünüş sırasında birden fazla görüntü geçirin
