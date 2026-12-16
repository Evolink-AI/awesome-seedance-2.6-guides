🌐 [English](../en/09-music-sync.md) | [简体中文](../zh-CN/09-music-sync.md) | [繁體中文](../zh-TW/09-music-sync.md) | **[Español](../es/09-music-sync.md)** | [日本語](../ja/09-music-sync.md) | [한국어](../ko/09-music-sync.md) | [Türkçe](../tr/09-music-sync.md) | [Français](../fr/09-music-sync.md) | [Deutsch](../de/09-music-sync.md)

---

# 09 · Sincronización de Música

> Referencia el ritmo de música del video, las imágenes/escenas cambian en el ritmo, fuerte sentido de ritmo

> **Índice de Capacidades:** [01 Consistencia](01-consistency.md) · [02 Movimiento de Cámara](02-camera-movement.md) · [03 Efectos Creativos](03-creative-effects.md) · [04 Finalización de Historias](04-story-completion.md) · [05 Extensión de Video](05-video-extension.md) · [06 Voz de Audio](06-audio-voice.md) · [07 Continuidad](07-continuity.md) · [08 Edición de Video](08-video-editing.md) · [09 Sincronización de Música](09-music-sync.md) · [10 Emoción](10-emotion.md)

---

<a id="case-2-3-9-1"></a>

## Caso 2-3-9-1 · Cambio de Atuendo de Moda Sincronizado

**Entrada:** 4 imágenes + 1 video de referencia (ritmo)

### Indicación

```
La chica en el póster sigue cambiando de atuendo. Los estilos de atuendo hacen referencia a @image1 @image2. Ella sostiene la bolsa de @image3. El ritmo del video hace referencia a @video.
```

| ref1 | ref2 | ref3 | ref4 | ▶ Ritmo de Referencia | ▶ Resultado Generado |
|:---:|:---:|:---:|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/0de1f48fe728523d737c5c9b5aec30f9c3379cd2f6897a0db64f178a2a3128f2.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/f86a583708425c0bebbd04335a54036566192a16088f5513cbb98f9595a1dd09.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/d2b32f59a576e77dde6bb35b3bd6ca83cf97b84706f5967a62ff843b1437b5e5.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/ae86af899aaaa22ca1e5ca7469b50c77126369175be6cd76ea14c1e519e01b8f.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/632f21b927452267f649a72062aae727c67823c255516f11e3837315f919b3d2.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/c0f7677bc9ea40b6877d19822e877b9b~tplv-e844mpvzdi-image.image) | [![▶ Haz Clic para Reproducir](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/d82b3938c6acffaea8675c795c7fe99df97ca8fb38078258ad9d1a5794958830.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/32500bb099c84b9f8f21f695043b6b27~tplv-e844mpvzdi-image.image) |

---

> **Técnica Principal:**
> - Cuanto más obvio sea el ritmo de música del video de referencia, mejor será el efecto de sincronización
> - Puedes decirle al modelo "puede ajustar la composición del plano según sea necesario," dándole espacio de ajuste para una sincronización más natural
> - Pasa múltiples imágenes en el orden de aparición esperado
