🌐 [English](../en/06-audio-voice.md) | [简体中文](../zh-CN/06-audio-voice.md) | [繁體中文](../zh-TW/06-audio-voice.md) | [Türkçe](../tr/06-audio-voice.md) | [日本語](../ja/06-audio-voice.md) | [한국어](../ko/06-audio-voice.md) | [Türkçe](../tr/06-audio-voice.md) | [Français](../fr/06-audio-voice.md) | [Deutsch](../de/06-audio-voice.md)

---

# 06 · Daha İyi Ton, Daha Otantik Ses

> Ses referansı ile tonu, aksanı, dili kontrol edin; oluşturulan video görselleri mükemmel şekilde eşleşen ses efektleri ve diyalog ile gelir

> **Yetenek İndeksi:** [01 Tutarlılık](01-consistency.md) · [02 Kamera Hareketi](02-camera-movement.md) · [03 Yaratıcı Efektler](03-creative-effects.md) · [04 Hikaye Tamamlama](04-story-completion.md) · [05 Video Uzantısı](05-video-extension.md) · [06 Ses Sesi](06-audio-voice.md) · [07 Süreklilik](07-continuity.md) · [08 Video Düzenleme](08-video-editing.md) · [09 Müzik Senkronizasyonu](09-music-sync.md) · [10 Duygu](10-emotion.md)

---

<a id="case-2-3-6-0"></a>

## Durum 2-3-6-0 · Balık Gözü At Başı + Multi-Video Ses Efektleri Referansı

**Giriş:** 3 referans video

### İstem

```
Sabit kamera. Dairesel bir delikten aşağıya bakan merkezi balık gözü lens. @video1'den balık gözü lensi referans alın. @video2'deki atın balık gözü lensine bakmasını sağlayın. @video1'den konuşma hareketlerini referans alın. Arka plan BGM @video3'ün ses efektlerini referans alır.
```

| ▶ Balık Gözü Referansı | ▶ At Referansı | ▶ Oluşturulan Sonuç |
|:---:|
| [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/b249d1ef4ac465433794c047dfacc37b449e0096de9579fad81f7a2307a345d6.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/7ad0c45bc07f49c1bd170dde4d44f7dd~tplv-e844mpvzdi-image.image) | [![▶ ref2](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/5f0eae2fef5ab9ded68230f50f255bda6f08c7dd7777ebdb5b42ad49586964c1.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/2dd68502ec64427283a0582a236e0a80~tplv-e844mpvzdi-image.image) | [![▶ Oynatmak İçin Tıklayın](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/f200fb7e17a4359241f50e536e436b3283b37377f3318f4e5d0ba3d085ce883d.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/03b056e6e1434456b30ae1a3c037ddb6~tplv-e844mpvzdi-image.image) |

---

> **Temel Teknik:**
> - `Ton ve ses referansı @video1` konuşma stilini kesin olarak kontrol edebilir
> - Lehçeler (Sichuan/Kantonca vb.) doğrudan isteme yazılır, model anlar
> - Çok karakterli diyalog için, daha doğru üretim için her karakter adını ve eylemini açıkça etiketleyin
