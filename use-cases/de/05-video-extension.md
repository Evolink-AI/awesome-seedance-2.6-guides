🌐 [English](../en/05-video-extension.md) | [简体中文](../zh-CN/05-video-extension.md) | [繁體中文](../zh-TW/05-video-extension.md) | [Español](../es/05-video-extension.md) | [日本語](../ja/05-video-extension.md) | [한국어](../ko/05-video-extension.md) | [Türkçe](../tr/05-video-extension.md) | [Français](../fr/05-video-extension.md) | **[Deutsch](../de/05-video-extension.md)**

---

# 05 · Videoverlängerung

> Verwenden Sie vorhandenes Video als Grundlage, verlängern Sie es reibungslos gemäß Aufforderung, drehen Sie die Fortsetzung

**Hinweis:** Die ausgewählte "Generierungsdauer" = die Dauer des **neuen Abschnitts**, nicht die Gesamtdauer.

> **Funktionsindex:** [01 Konsistenz](01-consistency.md) · [02 Kamerabewegung](02-camera-movement.md) · [03 Kreative Effekte](03-creative-effects.md) · [04 Geschichtsvervollständigung](04-story-completion.md) · [05 Videoverlängerung](05-video-extension.md) · [06 Audiostimme](06-audio-voice.md) · [07 Kontinuität](07-continuity.md) · [08 Videobearbeitung](08-video-editing.md) · [09 Musiksynchronisation](09-music-sync.md) · [10 Emotion](10-emotion.md)

---

<a id="case-2-3-5-1"></a>

## Fall 2-3-5-1 · Esel-Motorrad-Anzeige (15s verlängern)

**Eingabe:** 2 Charakterreferenzbilder + 1 Originalvideo

### Aufforderung

```
Verlängern Sie das Video um 15 Sekunden. Referenzieren Sie @image1 und @image2 für das Bild eines Esels auf einem Motorrad. Fügen Sie ein Gehirn-Loch-Anzeigensegment hinzu.
Szene 1: Seitliche feste Kameraaufnahme. Der Esel fährt auf dem Motorrad durch den Zaun. Nahegelegene Hühner sind erschrocken.
Szene 2: Der Esel fährt auf dem Motorrad im Sand herum. Zuerst Nahaufnahme des Motorradreifen, dann Schnitt zu Luftaufnahme des Esels auf dem Motorrad, der Drehstunts macht und Staub aufwirbelt.
Szene 3: Der Hintergrund ist eine schneebedeckte Bergaufnahme. Der Esel fährt auf dem Motorrad über die Berghang. Der Anzeigentext erscheint hinter dem Motiv, erscheint durch Maskierung in der Mitte: "Kreativität inspirieren, Leben bereichern." Schließlich wird beim Wegfliegen des Motorrads Staub aufgewirbelt.
```

| ref1 | ref2 | ▶ Originalvideo | ▶ Generiertes Ergebnis |
|:---:|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/8b877c9e2222a2a8d6f6190599b8712668112ee5f76b115aa17573339faa73f3.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/fa0f689247e4b2f9fbe595189e602e90af399b0751efbb7e5c324da4c5b2cbe5.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/961d74c5acfd59100edc337b0a4849eec5c314de31031bdefec183b3b8a1e65e.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/1f6cf5efa5b84b13b87b5e1064bc74b3~tplv-e844mpvzdi-image.image) | [![▶ Zum Abspielen klicken](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/02f04afb49b052ba239a65f3e8c7705dd9f3d45ce3030494560485e00d239525.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/a0267e9b373144d399673c912420a079~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-5-2"></a>

## Fall 2-3-5-2 · Fitness-Anzeige (6s verlängern)

**Eingabe:** 2 Produktbilder + 1 Originalvideo

### Aufforderung

```
6s
Verlängern Sie das Video um 6 Sekunden. Energische E-Gitarrenmusik erscheint. Der Anzeigentext "JUST DO IT" erscheint in der Mitte des Videos und verblasst dann allmählich. Die Kamera schwenkt zur Decke. Ein muskulöser Mann zieht an Ringen. Der Oberkörper trägt enge Fitnessbekleidung @image1 mit dem auf dem Rücken gedruckten Logo "Fitness" @image2. Der Mann nutzt seinen muskulösen Oberkörper, um an den Ringen zu ziehen. Dann erscheint der Anzeigen-Endtext "DO SOME SPORT" in der Mitte des Videos.
```

| ref1 (Fitnessbekleidung) | ref2 (Logo) | ▶ Originalvideo | ▶ Generiertes Ergebnis |
|:---:|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/937c03478f59521c3a2d63eda576a5e68a34cdca8ee7031f8e2a00fcbf4d28bb.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/4b145f0ea10e50550115298c0398167f3f53975dace8d853bdb5822689f196fb.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/b578b7b958620482014a3acc6950ddb48ee8ed85755daa8b78a715bcdc7b4add.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/b0ec4c068bb447be8b0c61163faa7e43~tplv-e844mpvzdi-image.image) | [![▶ Zum Abspielen klicken](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/ae0b77c5e0aba380bcad6902e56c891bdeb8141a75c4271f3deac7ccc35b89ad.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/91713bfcd377453eb9d2bc9e3dd49345~tplv-e844mpvzdi-image.image) |

---

> **Grundtechnik:**
> - Geben Sie "vorwärts verlängern" oder "rückwärts verlängern" an
> - Generierungsdauer = Anzahl der neuen Sekunden (nicht Gesamtdauer)
> - Verwenden Sie Zeitmarker zum Segmentieren ("1-5 Sekunden/6-10 Sekunden") für sanftere Übergänge
