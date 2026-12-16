🌐 [English](../en/02-camera-movement.md) | [简体中文](../zh-CN/02-camera-movement.md) | [繁體中文](../zh-TW/02-camera-movement.md) | [Español](../es/02-camera-movement.md) | [日本語](../ja/02-camera-movement.md) | [한국어](../ko/02-camera-movement.md) | [Türkçe](../tr/02-camera-movement.md) | [Français](../fr/02-camera-movement.md) | **Deutsch**

---

# 02 · Präzise Kamerabewegung und Aktionsreplikation

> Laden Sie ein Referenzvideo hoch, das Modell identifiziert die Linsensprache und den Aktionsrhythmus und repliziert sie präzise in neuen Szenen

> **Funktionsindex:** [01 Konsistenz](01-consistency.md) · [02 Kamerabewegung](02-camera-movement.md) · [03 Kreative Effekte](03-creative-effects.md) · [04 Geschichtsabschluss](04-story-completion.md) · [05 Videoverlängerung](05-video-extension.md) · [06 Audio Stimme](06-audio-voice.md) · [07 Kontinuität](07-continuity.md) · [08 Videobearbeitung](08-video-editing.md) · [09 Musiksynchronisation](09-music-sync.md) · [10 Emotion](10-emotion.md)

---

<a id="case-2-3-2-1"></a>

## Fall 2-3-2-1 · Hitchcock-Zoom + Roboterarm-Umlaufbahn

**Eingabe:** 3 Bilder + 1 Referenzvideo

### Eingabeaufforderung

```
Referenzieren Sie das Bild des Mannes von @image1. Er ist im Aufzug von @image2. Beziehen Sie sich vollständig auf alle Kamerabewegungseffekte und die Gesichtsausdrücke des Protagonisten von @video1. Wenn der Protagonist verängstigt ist, wenden Sie den Hitchcock-Zoom-Effekt an. Dann mehrere Umlaufaufnahmen, die die Aufzugsinnenperspektive zeigen. Die Aufzugtüren öffnen sich, folgen Sie der Kamera, die aus dem Aufzug geht. Die Szene außerhalb des Aufzugs bezieht sich auf @image3. Der Mann schaut sich um. Referenzieren Sie @video1 mit Roboterarm-Mehrwinkel-Verfolgung der Blicklinie des Charakters.
```

| Bild 1 (Charakter) | Bild 2 (Aufzug) | Bild 3 (Außerhalb Aufzug) | ▶ Referenzkamerabewegung | ▶ Generiertes Ergebnis |
|:---:|:---:|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/a5e4b872d2f6375d179218c12143d0ed198f06144e6628db20952d2a9d1f0d2d.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/6b83e9e3c937feb9dac9603c41ad02432255fe0b95c433adbfa6a70870160f1c.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/9218e45a1dcb749e60b87b4353a7a448883a09c549dbb1fa8e9fcc94e1c5e82c.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/8f1d9354327d1f154dbf0d1a032e04d77f26c1727271caebf8080f9d4d58d6e0.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/e112cd4ab47442269a3ff13a92c6a6b6~tplv-e844mpvzdi-image.image) | [![▶ Zum Abspielen Klicken](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/b89f2d33c459c8815aac7b4eff8038f12d8a27d8c4c3d99488e4d10e61bb45bb.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/2157b84cfea5489fa7174dd3258d8304~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-2-2"></a>

## Fall 2-3-2-2 · Eckenver folgung + Multi-Szenen-Verfolgung

**Eingabe:** 5 Szenenbilder + 1 Referenzvideo

### Eingabeaufforderung

```
Referenzieren Sie das Bild des Mannes von @image1. Er ist im Korridor von @image2. Beziehen Sie sich vollständig auf alle Kamerabewegungseffekte und die Gesichtsausdrücke des Protagonisten von @video1. Die Kamera folgt dem Protagonisten, der um die Ecke in @image2 läuft, dann im langen Korridor von @image3 wechselt die Kamera von einer hinteren Verfolgungsperspektive zu einer Umlaufbahn um die Vorderseite des Protagonisten. Die Kamera schwenkt dann 90 Grad nach rechts, um die Gabelung der Straße von @image4 zu schießen, stoppt abrupt und schwenkt dann 180 Grad nach rechts, Nahaufnahme des Gesichts des Protagonisten von vorne. Der Protagonist atmet schwer. Die Kamera folgt der Perspektive des Protagonisten und umkreist, um die Umgebung zu beobachten, bezieht sich auf die schnelle Links-Rechts-Umlaufkamerabewegung von @video1, um die Szene zu zeigen. Dann zurück zu @image5, weiterhin die Seitenprofilausführung des Protagonisten verfolgen.
```

| ref1 | ref2 | ref3 | ref4 | ref5 | ▶ Referenzkamerabewegung | ▶ Generiertes Ergebnis |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/a5e4b872d2f6375d179218c12143d0ed198f06144e6628db20952d2a9d1f0d2d.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/1d9f367fe4becc3f7474bcfb27750ccfbd899253f7e31fb4736e03f29b484dcb.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/99626db0ba7b1c05360e8dcce8e08e6d3b4c09dce66dae7407b95e1b80ec2a28.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/c56723387038d5be36c73d2c443298afa89187c903897c4daf4978c92afd0efe.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/fb5658a730394df94c96a3e1a69be21fef074811936483a26a484dde80a846a2.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/641b9205ae867b9b878e78c4600c775c1d018a7b191343afc12708ebc1ea86c7.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/e0633b13a25f4ce5a3ce987978f88805~tplv-e844mpvzdi-image.image) | [![▶ Zum Abspielen Klicken](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/9c595054db0cb8ba15a1431a3868c8a934abdf27c67d96d4a06c8c76144fb13c.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/b41c26c09a8e4cb8822fb269149cde47~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-2-3"></a>

## Fall 2-3-2-3 · Produktrotation Nahaufnahme (Tablet)

**Eingabe:** 1 Produktbild + 1 Referenzvideo

### Eingabeaufforderung

```
@image1 Tablet als Hauptobjekt. Kamerabewegung bezieht sich auf @video1. Drücken Sie sich in eine Nahaufnahme des Bildschirms. Nach dem Drehen der Kamera dreht sich das Tablet, um seine vollständige Ansicht zu zeigen. Der Datenstrom auf dem Bildschirm ändert sich kontinuierlich. Die umgebende Umgebung verwandelt sich allmählich in einen Science-Fiction-Datenspeicherplatz.
```

| Referenzbild | ▶ Referenzkamerabewegung | ▶ Generiertes Ergebnis |
|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/ed89d11bcd85e4ef671c0b53c284a40ba40fd16a2d0ed82b5c1ebfb6e5428cbb.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/09603d8bd80d49f18f4d3064dc0cdc6aad215cf0df0760bdeb1bba0a54c957de.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/94baed3c2b594fcaaf352764b8a27241~tplv-e844mpvzdi-image.image) | [![▶ Zum Abspielen Klicken](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/58436acdf25cd17c6235a2fa08adc1d97e6d6b0551c3df242abda9219b51f7b0.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/c10f7743da3d41f1a74e9397f327f100~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-2-4"></a>

## Fall 2-3-2-4 · Tanzschritte + Push-Pull-Kamerabewegung

**Eingabe:** 1 Charakterbild + 1 Referenzvideo

### Eingabeaufforderung

```
@image1 weiblicher Star als Hauptobjekt. Referenzieren Sie den Kamerabewegungsstil von @video1 mit rhythmischen Push-Pull-Schwenkbewegungen. Die Bewegungen des Stars beziehen sich auch auf die Tanzschritte der weiblichen Figur in @video1 und führen energisch auf der Bühne auf.
```

| Referenzbild | ▶ Referenzbewegung | ▶ Generiertes Ergebnis |
|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/8b5f8df568c9bc97a0a13a1a5717ea1a72b2dc28fc2b96dd3a4a9b4b99f54fed.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/3f8756ffb8fa500a074c1135a1d254ac00e4a8dc03f76f599c6d9faa190c3b62.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/3cc1bdf1899e4ef9808dd702a0769d52~tplv-e844mpvzdi-image.image) | [![▶ Zum Abspielen Klicken](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/53e17b0c768967b9832c6e6f5aacf6db168aae658adc07619971e1c4ea2df6df.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/d1f328b1c8de47c3b32e8bc8689a498a~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-2-5"></a>

## Fall 2-3-2-5 · Multi-Charakter-Kampf (Ahornblattwald)

**Eingabe:** 5 Charakter-/Szenenbilder + 1 Referenzvideo

### Eingabeaufforderung

```
Charakter 1 von @image1 und Charakter 2 von @image2. Die Kampfszene findet in einem Ahornblattwald statt, mit Referenzen zu @image3, @image4 und @image5 für verschiedene Waldperspektiven. Referenzieren Sie die Kampfbewegungen und Kamerabewegungen von @video1. Der Kampf ist intensiv mit schnellen Schnitten und dynamischen Kamerawinkeln. Herbstlaub fällt während des Kampfes.
```

| ref1 | ref2 | ref3 | ref4 | ref5 | ▶ Referenzbewegung | ▶ Generiertes Ergebnis |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/e461daef2a7148350ea90e207e162c47e64ad7c94ddd6f74aee1a97be34a481c.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/ff540e5ed109fddb580a5c482d7523343de73297ec3ac9779301d285e6022553.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/ae8523c97bc7f3abab685f5d2d92dd26538be4ab1bddfefa353dc638e0aa43c4.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/15df12e1b590bbffca4594f0bd337863b8ff4e35815c97edee22dfe9148e5c69.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/7ae92fd7a8cb5982731dd0f35bd7e6183df5690b4128fbd824cd1f3603a1c017.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/39e689afd96c6e35755ce69b91d81b621bb780159f1673b0ca3d73039d2072d4.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/24da551247cb462fad3217fade0139c0~tplv-e844mpvzdi-image.image) | [![▶ Zum Abspielen Klicken](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/27a177fd35216ee2d4966b49f9ec9d3b947323c5a2715e766770dbde3ffb72b5.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/b355b23d500d4ad59e988cff45a20db8~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-2-6"></a>

## Fall 2-3-2-6 · Kampf + Umlaufkamerabewegung (Dual-Video-Referenz)

**Eingabe:** 2 Bilder + 2 Referenzvideos

### Eingabeaufforderung

```
Referenzieren Sie die Charakterbewegungen von video1. Referenzieren Sie die Umlaufkamera-Linsensprache von video2. Generieren Sie eine Kampfszene zwischen Charakter 1 und Charakter 2. Der Kampf findet unter einem Sternenhimmel statt. Weißer Staub steigt während des Kampfes auf. Die Kampfszene ist sehr aufwendig mit angespannter Atmosphäre.
```

| ref1 | ref2 | ▶ Bewegungsreferenz | ▶ Kamerabewegungsreferenz | ▶ Generiertes Ergebnis |
|:---:|:---:|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/5abde80f621a62b6afe72c12d40e814deed6c2e67a32cc33790ee9df5fe80daa.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/b62a862bfaa6c22fc20402ea2f772011f29c9e36f83a6d73b6832ea68f1360da.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/12f3a6a11103ea74afe543ece88653ad0cd9ac80474273c509b12394c1c43857.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/e335c9c45b9344b7be93c00c840749a8~tplv-e844mpvzdi-image.image) | [![▶ ref2](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/2b4044446da404aeff937093fd6fff0ac6f1dda0950100acdd49dbddc9ef24a9.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/a72a4da028d643658eea2bfc41c6cd8e~tplv-e844mpvzdi-image.image) | [![▶ Zum Abspielen Klicken](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/5232cf658bd73f99f928dc5f3ecc0b52eb3090976ff5652e842a2202d38dce59.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/525d65ee15b544239b4d367136fc3c1b~tplv-e844mpvzdi-image.image) |

---

> **Kerntechnik:** Verwenden Sie `@videoN` um Kamerabewegungen und Aktionsrhythmen explizit zu referenzieren. Kombinieren Sie mehrere Videos für komplexe Effekte.
