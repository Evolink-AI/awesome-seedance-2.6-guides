🌐 [English](../en/06-audio-voice.md) | [简体中文](../zh-CN/06-audio-voice.md) | [繁體中文](../zh-TW/06-audio-voice.md) | [Deutsch](../de/06-audio-voice.md) | [日本語](../ja/06-audio-voice.md) | [한국어](../ko/06-audio-voice.md) | [Türkçe](../tr/06-audio-voice.md) | [Français](../fr/06-audio-voice.md) | [Deutsch](../de/06-audio-voice.md)

---

# 06 · Besserer Ton, Authentischerer Klang

> Audioref erenz zur Steuerung von Ton, Akzent, Sprache; generiertes Video wird mit Soundeffekten und Dialog geliefert, die perfekt zu den Visuals passen

> **Funktionsindex:** [01 Konsistenz](01-consistency.md) · [02 Kamerabewegung](02-camera-movement.md) · [03 Kreative Effekte](03-creative-effects.md) · [04 Geschichtsvervollständigung](04-story-completion.md) · [05 Videoverlängerung](05-video-extension.md) · [06 Audiostimme](06-audio-voice.md) · [07 Kontinuität](07-continuity.md) · [08 Videobearbeitung](08-video-editing.md) · [09 Musiksynchronisation](09-music-sync.md) · [10 Emotion](10-emotion.md)

---

<a id="case-2-3-6-0"></a>

## Fall 2-3-6-0 · Fisheye-Pferdefkopf + Multi-Video-Soundeffekt-Referenz

**Eingabe:** 3 Referenzvideos

### Aufforderung

```
Feste Kamera. Zentrales Fisheye-Objektiv, das durch ein kreisförmiges Loch nach unten schaut. Referenzieren Sie das Fisheye-Objektiv von @video1. Lassen Sie das Pferd von @video2 zum Fisheye-Objektiv schauen. Referenzieren Sie die Sprechbewegungen von @video1. Die Hintergrund-BGM-Musik referenziert die Soundeffekte von @video3.
```

| ▶ Fisheye-Referenz | ▶ Pferd-Referenz | ▶ Generiertes Ergebnis |
|:---:|
| [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/b249d1ef4ac465433794c047dfacc37b449e0096de9579fad81f7a2307a345d6.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/7ad0c45bc07f49c1bd170dde4d44f7dd~tplv-e844mpvzdi-image.image) | [![▶ ref2](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/5f0eae2fef5ab9ded68230f50f255bda6f08c7dd7777ebdb5b42ad49586964c1.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/2dd68502ec64427283a0582a236e0a80~tplv-e844mpvzdi-image.image) | [![▶ Zum Abspielen klicken](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/f200fb7e17a4359241f50e536e436b3283b37377f3318f4e5d0ba3d085ce883d.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/03b056e6e1434456b30ae1a3c037ddb6~tplv-e844mpvzdi-image.image) |

---

> **Grundtechnik:**
> - `Ton- und Sprachreferenz @video1` kann Sprechstil präzise steuern
> - Dialekte (Sichuan/Kantonesisch usw.) direkt in der Aufforderung geschrieben, Modell versteht
> - Für mehrteilige Dialoge jeden Charakternamen und jede Aktion klar kennzeichnen für präzisere Generierung
