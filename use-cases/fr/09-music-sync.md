🌐 [English](../en/09-music-sync.md) | [简体中文](../zh-CN/09-music-sync.md) | [繁體中文](../zh-TW/09-music-sync.md) | [Español](../es/09-music-sync.md) | [日本語](../ja/09-music-sync.md) | [한국어](../ko/09-music-sync.md) | [Türkçe](../tr/09-music-sync.md) | **[Français](../fr/09-music-sync.md)** | [Deutsch](../de/09-music-sync.md)

---

# 09 · Synchronisation Musicale

> Référencez le rythme musical de la vidéo, les images/scènes changent au rythme, fort sens du rythme

> **Index des Capacités:** [01 Cohérence](01-consistency.md) · [02 Mouvement de Caméra](02-camera-movement.md) · [03 Effets Créatifs](03-creative-effects.md) · [04 Achèvement d'Histoire](04-story-completion.md) · [05 Extension Vidéo](05-video-extension.md) · [06 Voix Audio](06-audio-voice.md) · [07 Continuité](07-continuity.md) · [08 Édition Vidéo](08-video-editing.md) · [09 Synchronisation Musicale](09-music-sync.md) · [10 Émotion](10-emotion.md)

---

<a id="case-2-3-9-1"></a>

## Cas 2-3-9-1 · Changement de Tenue de Mode Synchronisé

**Entrée:** 4 images + 1 vidéo de référence (rythme)

### Invite

```
La fille sur l'affiche continue de changer de tenue. Les styles de tenue référencent @image1 @image2. Elle tient le sac de @image3. Le rythme vidéo référence @video.
```

| ref1 | ref2 | ref3 | ref4 | ▶ Rythme de Référence | ▶ Résultat Généré |
|:---:|:---:|:---:|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/0de1f48fe728523d737c5c9b5aec30f9c3379cd2f6897a0db64f178a2a3128f2.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/f86a583708425c0bebbd04335a54036566192a16088f5513cbb98f9595a1dd09.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/d2b32f59a576e77dde6bb35b3bd6ca83cf97b84706f5967a62ff843b1437b5e5.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/ae86af899aaaa22ca1e5ca7469b50c77126369175be6cd76ea14c1e519e01b8f.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/632f21b927452267f649a72062aae727c67823c255516f11e3837315f919b3d2.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/c0f7677bc9ea40b6877d19822e877b9b~tplv-e844mpvzdi-image.image) | [![▶ Cliquez pour Lire](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/d82b3938c6acffaea8675c795c7fe99df97ca8fb38078258ad9d1a5794958830.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/32500bb099c84b9f8f21f695043b6b27~tplv-e844mpvzdi-image.image) |

---

> **Technique Principale:**
> - Plus le rythme musical de la vidéo de référence est évident, meilleur est l'effet de synchronisation
> - Vous pouvez dire au modèle "peut ajuster la composition du plan selon les besoins," lui donnant de l'espace d'ajustement pour une synchronisation plus naturelle
> - Passez plusieurs images dans l'ordre d'apparition attendu
