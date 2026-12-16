🌐 [English](../en/04-story-completion.md) | [简体中文](../zh-CN/04-story-completion.md) | [繁體中文](../zh-TW/04-story-completion.md) | [Español](../es/04-story-completion.md) | [日本語](../ja/04-story-completion.md) | [한국어](../ko/04-story-completion.md) | [Türkçe](../tr/04-story-completion.md) | [Français](../fr/04-story-completion.md) | **[Deutsch](../de/04-story-completion.md)**

---

# 04 · Kreativität des Modells und Fähigkeit zur Geschichtsvervollständigung

> Geben Sie einen Comic, ein Storyboard-Skript, einige Stilbilder — das Modell vervollständigt automatisch die Geschichtshandlung und visuelle Logik

> **Funktionsindex:** [01 Konsistenz](01-consistency.md) · [02 Kamerabewegung](02-camera-movement.md) · [03 Kreative Effekte](03-creative-effects.md) · [04 Geschichtsvervollständigung](04-story-completion.md) · [05 Videoverlängerung](05-video-extension.md) · [06 Audiostimme](06-audio-voice.md) · [07 Kontinuität](07-continuity.md) · [08 Videobearbeitung](08-video-editing.md) · [09 Musiksynchronisation](09-music-sync.md) · [10 Emotion](10-emotion.md)

---

<a id="case-2-3-4-1"></a>

## Fall 2-3-4-1 · Dynamische Interpretation von Comic-Panel

**Eingabe:** 1 Comic-Bild + 1 Referenzvideo

### Aufforderung

```
Interpretieren Sie @image1 der Reihe nach von links nach rechts, von oben nach unten. Halten Sie den Dialog des Charakters mit dem Text im Bild konsistent. Fügen Sie Szenenwechseln und wichtigen Handlungspunkten spezielle Soundeffekte hinzu. Der Gesamtstil ist humorvoll und witzig. Referenzieren Sie den Interpretationsstil von @video1.
```

| Referenz-Comic | ▶ Referenz-Interpretationsstil | ▶ Generiertes Ergebnis |
|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/36f44540c95c14d12de13c2e722389db4a55e91093c8e49727284ec2e418b6ef.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/36f44540c95c14d12de13c2e722389db4a55e91093c8e49727284ec2e418b6ef.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/fc72e1ac6e054d1ea9f9e9bee41f28a6~tplv-e844mpvzdi-image.image) | [![▶ Zum Abspielen klicken](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/de9f9096261f6fe0db3d0dc064ebb23f7dd5eca69b8e5dbd11036838bcb9d150.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/efc80e89587f4f5baba7acd1cebdb0f5~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-4-2"></a>

## Fall 2-3-4-2 · Storyboard-Skript zu Video

**Eingabe:** 1 Storyboard-Skript-Bild

### Aufforderung

```
Referenzieren Sie das Storyboard-Skript von @image1 für einen Dokumentarfilm. Referenzieren Sie die Schusskomposition, Kamerawinkel, Kamerabewegungen, Visuals und Text von @image1. Erstellen Sie eine 15-sekündige Eröffnung im Heilungsstil über "Vier Jahreszeiten der Kindheit".
```

| Storyboard-Skript | ▶ Generiertes Ergebnis |
|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/21004564d1b6a2baa52e4d12981d184a48bf783c6a058839f23ed8ac761b6f7a.webp" width="120"> | [![▶ Zum Abspielen klicken](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/984699a80498005ddfcda506167d4ab46519b9709d2e5dc718cfff6ccdfab82b.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/80c808df59d74c70971b568e5b806f65~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-4-3"></a>

## Fall 2-3-4-3 · Bildemotions-Erweiterung zu Video

**Eingabe:** 5 Stilbilder + 1 Referenzvideo (Audio)

### Aufforderung

```
Referenzieren Sie das Audio von @video1. Basierend auf @image1, @image2, @image3, @image4, @image5 als Inspiration, erweitern Sie zu einem emotionalen Video. Hintergrundmusik referenziert @video1.
```

| ref1 | ref2 | ref3 | ref4 | ref5 | ▶ Generiertes Ergebnis |
|:---:|:---:|:---:|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/e169dc9ed4532847f9dd2e703f19caf4bd27c55b0ca7cee74305dee16a5d8f64.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/599a24e465da5f981b6c30a1e4b74454d23d74941a04ac4f6671f3109c2cdef5.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/bd604374656d5901ae8c4a8cd3b7f8bb9df9fad314762080868f12379daeb43e.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/ee3e1016a331cd9ef701902059466d7d984ba5cfbb4093cb07c64bed4849f1d6.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/a82eb96fefaa706f716164c34794dc174a1861e6fe157ce9699c4e21de84d570.webp" width="120"> | [![▶ Zum Abspielen klicken](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/83708d08c266f93518f1e10a02f6d95d901588b473f14820a4810c9abd289be9.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/6cc53c5e4501447b909aed85a6c61c1e~tplv-e844mpvzdi-image.image) |

---

> **Grundtechnik:** Storyboard-Bilder sind genauer als Textbeschreibungen — das Modell kann Schusskomposition, Kamerawinkel und Szenenwechsel direkt verstehen. Verwenden Sie Storyboards, wenn Sie sie haben.
