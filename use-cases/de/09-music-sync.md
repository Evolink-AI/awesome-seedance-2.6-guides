🌐 [English](../en/09-music-sync.md) | [简体中文](../zh-CN/09-music-sync.md) | [繁體中文](../zh-TW/09-music-sync.md) | [Español](../es/09-music-sync.md) | [日本語](../ja/09-music-sync.md) | [한국어](../ko/09-music-sync.md) | [Türkçe](../tr/09-music-sync.md) | [Français](../fr/09-music-sync.md) | **[Deutsch](../de/09-music-sync.md)**

---

# 09 · Musiksynchronisation

> Referenzieren Sie den Musikrhythmus des Videos, Bilder/Szenen wechseln im Takt, starkes Rhythmusgefühl

> **Funktionsindex:** [01 Konsistenz](01-consistency.md) · [02 Kamerabewegung](02-camera-movement.md) · [03 Kreative Effekte](03-creative-effects.md) · [04 Geschichtsvervollständigung](04-story-completion.md) · [05 Videoverlängerung](05-video-extension.md) · [06 Audiostimme](06-audio-voice.md) · [07 Kontinuität](07-continuity.md) · [08 Videobearbeitung](08-video-editing.md) · [09 Musiksynchronisation](09-music-sync.md) · [10 Emotion](10-emotion.md)

---

<a id="case-2-3-9-1"></a>

## Fall 2-3-9-1 · Mode-Outfit-Wechsel Synchronisiert

**Eingabe:** 4 Bilder + 1 Referenzvideo (Rhythmus)

### Aufforderung

```
Das Mädchen auf dem Plakat wechselt weiterhin die Outfits. Outfit-Stile referenzieren @image1 @image2. Sie trägt die Tasche von @image3. Videorhythmus referenziert @video.
```

| ref1 | ref2 | ref3 | ref4 | ▶ Referenzrhythmus | ▶ Generiertes Ergebnis |
|:---:|:---:|:---:|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/0de1f48fe728523d737c5c9b5aec30f9c3379cd2f6897a0db64f178a2a3128f2.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/f86a583708425c0bebbd04335a54036566192a16088f5513cbb98f9595a1dd09.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/d2b32f59a576e77dde6bb35b3bd6ca83cf97b84706f5967a62ff843b1437b5e5.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/ae86af899aaaa22ca1e5ca7469b50c77126369175be6cd76ea14c1e519e01b8f.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/632f21b927452267f649a72062aae727c67823c255516f11e3837315f919b3d2.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/c0f7677bc9ea40b6877d19822e877b9b~tplv-e844mpvzdi-image.image) | [![▶ Zum Abspielen klicken](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/d82b3938c6acffaea8675c795c7fe99df97ca8fb38078258ad9d1a5794958830.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/32500bb099c84b9f8f21f695043b6b27~tplv-e844mpvzdi-image.image) |

---

> **Grundtechnik:**
> - Je offensichtlicher der Musikrhythmus des Referenzvideos ist, desto besser ist der Synchronisierungseffekt
> - Sie können dem Modell sagen "kann die Schusskomposition nach Bedarf anpassen," was ihm Anpassungsraum für natürlichere Synchronisierung gibt
> - Übergeben Sie mehrere Bilder in der erwarteten Erscheinungsreihenfolge
