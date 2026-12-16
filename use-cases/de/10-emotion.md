🌐 [English](../en/10-emotion.md) | [简体中文](../zh-CN/10-emotion.md) | [繁體中文](../zh-TW/10-emotion.md) | [Español](../es/10-emotion.md) | [日本語](../ja/10-emotion.md) | [한국어](../ko/10-emotion.md) | [Türkçe](../tr/10-emotion.md) | [Français](../fr/10-emotion.md) | **[Deutsch](../de/10-emotion.md)**

---

# 10 · Bessere Emotionsausdrücke

> Zarte emotionale Ausdrücke, übertriebene komische Reaktionen, komplexe emotionale Verschiebungen — das Modell versteht und generiert alles

> **Funktionsindex:** [01 Konsistenz](01-consistency.md) · [02 Kamerabewegung](02-camera-movement.md) · [03 Kreative Effekte](03-creative-effects.md) · [04 Geschichtsvervollständigung](04-story-completion.md) · [05 Videoverlängerung](05-video-extension.md) · [06 Audiostimme](06-audio-voice.md) · [07 Kontinuität](07-continuity.md) · [08 Videobearbeitung](08-video-editing.md) · [09 Musiksynchronisation](09-music-sync.md) · [10 Emotion](10-emotion.md)

---

<a id="case-2-3-10-1"></a>

## Fall 2-3-10-1 · Zusammenbruch-Schrei (Vor dem Spiegel)

**Eingabe:** 2 Bilder + 1 Referenzvideo (Emotion/Bewegung)

### Aufforderung

```
@image1 Frau geht zum Spiegel, schaut sich im Spiegel an. Die Körperhaltung referenziert @image2. Nach kurzem Nachdenken beginnt sie plötzlich, vor Zusammenbruch zu schreien. Die Aktion des Spiegelgreifens, die Emotion des Zusammenbruch-Schreiens und der Gesichtsausdruck referenzieren vollständig @video1.
```

| ref1 (Charakter) | ref2 (Haltungsreferenz) | ▶ Referenz-Emotionsvideo | ▶ Generiertes Ergebnis |
|:---:|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/4bd33cd1620562d05955771aaede59cc0d3057ab70a57938dbac8cd7b55005e1.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/f34ed14c1c2adf339470a71f7b196fa35c97f4f34322e4b7405418370c191a0f.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/308add8a1bda65e1d56b448059f064dccad905df9a576414c954d3836d3f90bc.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/fcc502d6e355479b823da15179fdfd57~tplv-e844mpvzdi-image.image) | [![▶ Zum Abspielen klicken](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/f8de1b02d6db06af9a5f5da89fbd32d3059ac29e72bdb5944175744faf40a724.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/0a89eaa67e484b369d0793ee315c707f~tplv-e844mpvzdi-image.image) |

---

> **Grundtechnik:**
> - Emotionsbeschreibungen sollten spezifisch sein: sagen Sie nicht "sehr traurig," sagen Sie stattdessen "Tränen gleiten über die Wangen, Mundwinkel zittern leicht"
> - Ausdrucksreferenzbilder sind genauer als Textbeschreibungen
> - Emotionale Übergänge benötigen einen Auslösepunkt: "nachdenklich für einen Moment **dann plötzlich** begann zu schreien" — "plötzlich" ist das Schlüsselwort
