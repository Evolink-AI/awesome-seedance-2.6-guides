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
| <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/05c4333100fc4244b649f35b321d8ec8~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/b608f4369a054dbca43ef8b2c5e9660a~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/9a81275fc09347e2907a347ad67a1d3b~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/81f5d0e78b7e4b1fbf0c102c233d3b79~tplv-e844mpvzdi-image.image" width="120"> | [![▶ ref1](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/df4d50fc107f42cea6d92cae97725c39~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/c0f7677bc9ea40b6877d19822e877b9b~tplv-e844mpvzdi-image.image) | [![▶ Haz Clic para Reproducir](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/b4d0903b4be34e2abf569b0ff7dd745c~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/32500bb099c84b9f8f21f695043b6b27~tplv-e844mpvzdi-image.image) |

---

> **Técnica Principal:**
> - Cuanto más obvio sea el ritmo de música del video de referencia, mejor será el efecto de sincronización
> - Puedes decirle al modelo "puede ajustar la composición del plano según sea necesario," dándole espacio de ajuste para una sincronización más natural
> - Pasa múltiples imágenes en el orden de aparición esperado
