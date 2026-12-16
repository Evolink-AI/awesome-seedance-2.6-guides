🌐 [English](README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [Español](README.es.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [Türkçe](README.tr.md) | [Français](README.fr.md) | **Deutsch**

---

# 🎬 Seedance 2.0 · Vollständiges Benutzerhandbuch

[← Seedance 2.6](../README_de.md) · [55 Beispiele auf Chinesisch](../use-cases/zh-CN/README.md) · [Vollständiger Leitfaden · 2.0](https://github.com/Evolink-AI/awesome-seedance-2.6-guides/blob/314246488a754f044555dcc9b64de0ccf8e3d8fc/seedance-2-guide/README.de.md)

## ✨ Warum Seedance 2.0?

Unterstützt **Bild + Video + Audio + Text** vier Modalitäten als gleichzeitige Eingabe. Verwenden Sie `@materialname` in natürlicher Sprache, um den gewünschten Effekt zu beschreiben, und das Modell versteht. Es ist nicht nur "Generierung", sondern echte kontrollierbare Kreativität.

---

## 🎯 Ausgewählte Fälle (Demonstration grundlegender Fähigkeiten)

### Fall 1 · Kontinuierliche Aktion — Wäsche Aufhängen

**Eingabe:** 1 Referenzbild + Text

```
Ein Mädchen hängt elegant Wäsche auf, nimmt dann ein anderes Stück aus dem Eimer und schüttelt es kräftig.
```

| Eingabe-Referenzbild | Generiertes Ergebnis (Zum Abspielen Klicken) |
|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/254592b0e490f8c86754942dae26b551cdf8e24dbc42c13046bd95c6eb737d67.webp" width="200"> | [<img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/69b3bde715626fea7d77b4f91cc27fc6edcbf2ca1d41ef65dee64a70da8ae2d7.webp" width="200">](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/12c0b5e896cd4e5c805f2cef64f31bbf~tplv-e844mpvzdi-image.image) |

---

### Fall 2 · Kreative Erzählung — Cola-Werbung

**Eingabe:** 1 Referenzbild + Text

```
Der Charakter im Gemälde hat einen schuldigen Ausdruck, schaut nach links und rechts, während er aus dem Rahmen herausschaut, streckt schnell die Hand aus, um eine Cola zu greifen und einen Schluck zu nehmen, zeigt dann einen zufriedenen Ausdruck. Plötzlich sind Schritte zu hören, der Charakter legt die Cola schnell zurück. Ein Western-Cowboy nimmt die Tasse mit Cola und geht. Schließlich bewegt sich die Kamera nach vorne und die Szene wird allmählich zu einem reinen schwarzen Hintergrund mit nur oberer Beleuchtung, die die Dose Cola beleuchtet. Am unteren Rand des Rahmens erscheinen künstlerische Untertitel und eine Sprachausgabe: "Yikou Cola, ein Muss zum Probieren!"
```

| Eingabe-Referenzbild | Generiertes Ergebnis (Zum Abspielen Klicken) |
|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/8d88163b64263c15a249913ee57acaf058cec931c3066076d8b00a2a2e62aa33.webp" width="200"> | [<img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/57532999905ad7ce5d2f37221c8344d952da29c7de01bda7dc5302d19c4a4827.webp" width="200">](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/e9d48ee6083d4942b7b2c2e3c39ac3b1~tplv-e844mpvzdi-image.image) |

---

### Fall 3 · Komplexe Szene — London des 19. Jahrhunderts

**Eingabe:** 1 Referenzbild + Text

```
Die Kamera zieht sich leicht zurück (zeigt die vollständige Straßenansicht) und folgt der Hauptfigur. Der Wind weht ihren Rock. Sie geht auf einer Londoner Straße des 19. Jahrhunderts. Während sie geht, nähert sich eine Dampflokomotive schnell von der rechten Seite der Straße, fährt schnell an ihr vorbei. Der Wind hebt ihren Rock, und sie sieht schockiert aus und bedeckt ihren Rock schnell mit beiden Händen. Hintergrundgeräusche umfassen Schritte, Menschenmengen und Fahrzeuggeräusche.
```

| Eingabe-Referenzbild | Generiertes Ergebnis (Zum Abspielen Klicken) |
|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/e7b907b97b9e63029c30578ebd009b423cee9683a44456b95ab03d76afc15bfe.webp" width="200"> | [<img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/7a9cb99de25cbfccf50ab975053c9099c5dd201dd0c107be9eb19086af2ce198.webp" width="200">](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/78226d1a908448de8a3c3b5499e09a3d~tplv-e844mpvzdi-image.image) |

---

### Fall 4 · Verfolgungsaktion — Mann in Schwarz Flucht

**Eingabe:** 1 Referenzbild + Text

```
Die Kamera folgt dem Mann in Schwarz, während er schnell flieht, mit einer Gruppe von Menschen, die hinter ihm her sind. Die Kamera wechselt zu einer seitlichen Verfolgungsaufnahme. Der Charakter gerät in Panik und wirft einen Obststand um, steht auf und flieht weiter. Chaotische Menschenmengen-Geräusche.
```

| Eingabe-Referenzbild | Generiertes Ergebnis (Zum Abspielen Klicken) |
|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/556ebc2e10644f199dbf275ccfc31d7cbe47533923cccec4ec8e7bc3042b8a8f.webp" width="200"> | [<img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/37e0e2e2b1ddd2534a8f143e78c375234ba817f779d3fa639bb7871e21faf70e.webp" width="200">](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/8584580cfa024fc6bb3e26d79fcef86d~tplv-e844mpvzdi-image.image) |

---

## 📋 Parameterspezifikationen

| Eingabetyp | Unterstützte Formate | Mengenbegrenzung | Größenbegrenzung | Dauerbegrenzung |
|----------|----------|----------|----------|----------|
| Bild | jpeg, png, webp, bmp, tiff, gif | ≤ 9 | Einzeln < 30MB | — |
| Video | mp4, mov | ≤ 3 | Einzeln < 50MB | Gesamt 2-15s |
| Audio | mp3, wav | ≤ 3 | Einzeln < 15MB | Gesamt ≤ 15s |
| Text | Natürliche Sprache | — | — | — |

**Kombinierte Begrenzung:** Gesamt ≤ 12 Dateien (Bilder + Videos + Audio kombiniert)

**Ausgabespezifikationen:** Generierte Dauer 4-15s frei wählbar, Video bis 720p, enthält Soundeffekte/Hintergrundmusik

> **Compliance-Hinweis:** Unterstützt derzeit nicht das Hochladen von Materialien mit realistischen menschlichen Gesichtern. Es wird empfohlen, Illustrationsstil, KI-generierte virtuelle Charaktere, Tiere, Produkte, Szenen usw. zu verwenden.

---

## 🎮 Interaktionsmethode

Verwenden Sie `@materialname` in der Eingabeaufforderung, um die Rolle jedes Materials anzugeben. Die Upload-Reihenfolge ist die Nummerierungsreihenfolge:

```
@bild1 als erstes Bild, @video1 als Kamera-Sprach-Referenz, @audio1 als Hintergrundmusik
```

| Einstiegspunkt | Anwendungsfall |
|------|----------|
| **Erstes/Letztes Bild** | Laden Sie nur das erste Bild (oder erstes + letztes Bild) + Eingabeaufforderung hoch |
| **All-in-One-Referenz** | Multimodale Kombinationseingabe (Bild + Video + Audio + Text) |

**Häufige Schreibmuster:**

```
# Erstes Bild angeben
Verwenden Sie @bild1 als erstes Bild der Szene, ...

# Nur Kamerabewegung referenzieren, nicht Charakter
Referenzieren Sie alle Kamerabewegungseffekte von @video1, verwenden Sie aber das Charakteraussehen von @bild1

# Aktion und Kamerabewegung separat referenzieren
Referenzieren Sie Charakteraktion von @video1, referenzieren Sie zirkuläre Kamerabewegung von @video2

# Video-Verlängerung (generierte Dauer = neue Sekunden, nicht Gesamtdauer)
Verlängern Sie @video1 um 5 Sekunden, [Inhaltsbeschreibung]

# Video-Soundeffekte referenzieren
Hintergrund-BGM referenziert Soundeffekte von @video1
```

---

## 💡 Fortgeschrittene Techniken

**Eingabeaufforderung schreiben**

- Lange Videos (10s+) verwenden Zeitleisten-Segmentierung: `0-3s: [Beschreibung] / 3-6s: [Beschreibung]`
- Aktion/Emotion sollte spezifisch sein: ❌ `Charakter ist traurig` → ✅ `Tränen fließen die Wange hinunter, Mundwinkel zittern leicht`
- One-Shot muss am Ende hinzugefügt werden: `Schneiden Sie nicht durch, One-Shot.`

**Schlüsselwörter lösen spezifische Effekte aus**

| Gewünschter Effekt | Empfohlene Schreibweise |
|------------|----------|
| Hitchcock-Zoom | `Hauptfigur Hitchcock-Zoom bei Angst` |
| Zirkuläre Kamera | `Roboterarm Multi-Winkel-Zirkulation` |
| Geschwindigkeit nimmt zu | `Achterbahngeschwindigkeit wird immer schneller` |
| Partikeleffekt | `Goldener Sand verstreut` / `Partikel-Streueffekt` |

**Multimodale Kombinationsstrategie**

| Dimension, die Sie steuern möchten | Material zum Verwenden |
|----------------|------------|
| Charakteraussehen | Bild (mehrere Winkel) |
| Kamerabewegungsweise | Video (Kamera-Sprach-Referenz) |
| Aktion | Video (Aktionsreferenz) |
| Tonfarbe/Ton | Video (Referenzvideo mit Dialog) |
| Hintergrundmusik-Rhythmus | Video oder Audio |
| Szenenstil | Bild (Szenreferenzbild) |

**Häufig gestellte Fragen**

- **Referenzvideo repliziert Kamerabewegung nicht?** → Fügen Sie `Referenzieren Sie alle Kamerabewegungseffekte von @video1 vollständig` hinzu
- **Charakteraussehen ist inkonsistent?** → Laden Sie Multi-Winkel-Bilder hoch, fügen Sie in der Eingabeaufforderung `Halten Sie das Charakteraussehen mit @bild1 vollständig konsistent` hinzu
- **Video-Verlängerungsnaht ist unnatürlich?** → Beschreiben Sie den Zustand des letzten Bildes des Originalvideos am Anfang der Verlängerungseingabeaufforderung

---

## 📝 Eingabeaufforderungsvorlagen

**Produkt 360-Anzeige**
```
@bild1 [Produktname] als Hauptfach, Kamerabewegung referenziert @video1, Zoom zu [Nahaufnahmebereich],
Nach Kameradrehung [Produkt] zeigt Gesamtansicht, [Produktdetails] sind klar sichtbar,
Umgebung [Atmosphärenbeschreibung]
```

**Werbe-Vergleich**
```
Dies ist eine [Produkt]-Werbung, @bild1 als erstes Rahmenbild, [Charakter A] in [Status A, z.B.: elegant],
Kamera schwenkt schnell nach rechts, fotografiert @bild2 [Charakter B][Status B, z.B.: zerlumpt],
Kamera schwenkt nach links und fotografiert [Produkt], [Produkt] referenziert @bild3, [Produkt] in [Betriebsstatus].
```

**Video-Verlängerungsskript**
```
[N]s
Verlängern Sie @video1 [vorwärts/rückwärts] um [N] Sekunden.
[0-X]s: [Bildbeschreibung].
[X-Y]s: [Bildbeschreibung].
[Y-N]s: [Endbild/Untertitel].
```

**One-Shot**
```
@bild1@bild2@bild3..., [Perspektive]One-Shot [Bewegungsweise]Aufnahme,
[Bewegungsbahn: von A über B zu C], [Geschwindigkeit/Rhythmus-Änderung].
Schneiden Sie nicht durch, One-Shot.
```

---

## 🗂 10 große Fähigkeits-Fallbibliothek

| # | Fähigkeit | Fälle | Eintrag |
|---|------|:-----:|------|
| 01 | Konsistenz umfassend verbessert | 6 | [Ansicht →](../use-cases/de/01-consistency.md) |
| 02 | Kamerabewegung und Aktion präzise repliziert | 6 | [Ansicht →](../use-cases/de/02-camera-movement.md) |
| 03 | Kreative Vorlage/komplexe Effekt-Replikation | 8 | [Ansicht →](../use-cases/de/03-creative-effects.md) |
| 04 | Story-Ergänzungsfähigkeit | 3 | [Ansicht →](../use-cases/de/04-story-completion.md) |
| 05 | Video-Verlängerung | 2 | [Ansicht →](../use-cases/de/05-video-extension.md) |
| 06 | Genauere Tonfarbe, authentischere Stimme | 1 | [Ansicht →](../use-cases/de/06-audio-voice.md) |
| 07 | One-Shot | 1 | [Ansicht →](../use-cases/de/07-continuity.md) |
| 08 | Videobearbeitung | 1 | [Ansicht →](../use-cases/de/08-video-editing.md) |
| 09 | Musiksynchronisation | 1 | [Ansicht →](../use-cases/de/09-music-sync.md) |
| 10 | Emotionale Interpretation | 1 | [Ansicht →](../use-cases/de/10-emotion.md) |

---

## 📁 Repository-Struktur

```
.
├── README.md              # Diese Datei (Benutzerhandbuch + ausgewählte Fälle + 10 große Fallbibliotheks-Navigation)
└── use-cases/             # 10 große Fähigkeitsfälle (mit vollständiger Eingabeaufforderung + Video)
    ├── 01-consistency.md
    ├── 02-camera-movement.md
    ├── 03-creative-effects.md
    ├── 04-story-completion.md
    ├── 05-video-extension.md
    ├── 06-audio-voice.md
    ├── 07-continuity.md
    ├── 08-video-editing.md
    ├── 09-music-sync.md
    └── 10-emotion.md
```

---

## 🤝 Beitrag

Willkommen zum Einreichen neuer Fälle und Eingabeaufforderungsvorlagen, einfach PR einreichen!
