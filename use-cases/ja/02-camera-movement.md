🌐 [English](../en/02-camera-movement.md) | [简体中文](../zh-CN/02-camera-movement.md) | [繁體中文](../zh-TW/02-camera-movement.md) | [Español](../es/02-camera-movement.md) | **日本語** | [한국어](../ko/02-camera-movement.md) | [Türkçe](../tr/02-camera-movement.md) | [Français](../fr/02-camera-movement.md) | [Deutsch](../de/02-camera-movement.md)

---

# 02 · 正確なカメラ移動とアクション複製

> 参照ビデオをアップロードすると、モデルはレンズ言語とアクションリズムを識別し、新しいシーンに正確に複製します

> **機能インデックス:** [01 一貫性](01-consistency.md) · [02 カメラ移動](02-camera-movement.md) · [03 クリエイティブエフェクト](03-creative-effects.md) · [04 ストーリー完成](04-story-completion.md) · [05 ビデオ拡張](05-video-extension.md) · [06 オーディオ音声](06-audio-voice.md) · [07 連続性](07-continuity.md) · [08 ビデオ編集](08-video-editing.md) · [09 音楽同期](09-music-sync.md) · [10 感情表現](10-emotion.md)

---

<a id="case-2-3-2-1"></a>

## ケース 2-3-2-1 · ヒッチコック・ズーム + ロボットアーム軌道

**入力:** 3 つの画像 + 1 つの参照ビデオ

### プロンプト

```
@image1 から男性の画像を参照します。彼は @image2 のエレベーターにいます。@video1 からすべてのカメラ移動効果と主人公の顔の表情を完全に参照します。主人公が怖がっているとき、ヒッチコック・ズーム効果を適用します。次に、エレベーター内部の視点を示すいくつかの軌道ショット。エレベーターのドアが開き、カメラがエレベーターから出ていくのに従います。エレベーターの外のシーンは @image3 を参照します。男性は周りを見回します。@video1 を参照して、ロボットアーム多角度で文字の視線に従います。
```

| 画像 1（キャラクター） | 画像 2（エレベーター） | 画像 3（エレベーター外） | ▶ 参照カメラ移動 | ▶ 生成結果 |
|:---:|:---:|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/a5e4b872d2f6375d179218c12143d0ed198f06144e6628db20952d2a9d1f0d2d.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/6b83e9e3c937feb9dac9603c41ad02432255fe0b95c433adbfa6a70870160f1c.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/9218e45a1dcb749e60b87b4353a7a448883a09c549dbb1fa8e9fcc94e1c5e82c.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/8f1d9354327d1f154dbf0d1a032e04d77f26c1727271caebf8080f9d4d58d6e0.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/e112cd4ab47442269a3ff13a92c6a6b6~tplv-e844mpvzdi-image.image) | [![▶ クリックして再生](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/b89f2d33c459c8815aac7b4eff8038f12d8a27d8c4c3d99488e4d10e61bb45bb.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/2157b84cfea5489fa7174dd3258d8304~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-2-2"></a>

## ケース 2-3-2-2 · コーナーチェイス + マルチシーン追跡

**入力:** 5 つのシーン画像 + 1 つの参照ビデオ

### プロンプト

```
@image1 から男性の画像を参照します。彼は @image2 の廊下にいます。@video1 からすべてのカメラ移動効果と主人公の顔の表情を完全に参照します。カメラは @image2 のコーナーを走り回る主人公に従い、次に @image3 の長い廊下で、カメラは後部追跡視点から主人公の前方の軌道に移行します。カメラは右に 90 度パンして @image4 から道の分岐を撮影し、急に停止してから右に 180 度パンして、主人公の正面のクローズアップショット。主人公は激しく息をしています。カメラは主人公の視点に従って周囲を観察するために軌道を描き、@video1 から急速な左右軌道カメラ移動を参照してシーンを表示します。次に @image5 に戻り、主人公の側面プロファイル実行の追跡を続けます。
```

| ref1 | ref2 | ref3 | ref4 | ref5 | ▶ 参照カメラ移動 | ▶ 生成結果 |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/a5e4b872d2f6375d179218c12143d0ed198f06144e6628db20952d2a9d1f0d2d.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/1d9f367fe4becc3f7474bcfb27750ccfbd899253f7e31fb4736e03f29b484dcb.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/99626db0ba7b1c05360e8dcce8e08e6d3b4c09dce66dae7407b95e1b80ec2a28.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/c56723387038d5be36c73d2c443298afa89187c903897c4daf4978c92afd0efe.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/fb5658a730394df94c96a3e1a69be21fef074811936483a26a484dde80a846a2.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/641b9205ae867b9b878e78c4600c775c1d018a7b191343afc12708ebc1ea86c7.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/e0633b13a25f4ce5a3ce987978f88805~tplv-e844mpvzdi-image.image) | [![▶ クリックして再生](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/9c595054db0cb8ba15a1431a3868c8a934abdf27c67d96d4a06c8c76144fb13c.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/b41c26c09a8e4cb8822fb269149cde47~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-2-3"></a>

## ケース 2-3-2-3 · 製品回転クローズアップ（タブレット）

**入力:** 1 つの製品画像 + 1 つの参照ビデオ

### プロンプト

```
@image1 タブレットをメインの被写体として。カメラ移動は @video1 を参照します。画面のクローズアップにプッシュイン。カメラを回転させた後、タブレットが反転して全体図を表示します。画面上のデータストリームは継続的に変化します。周囲の環境は徐々にSFスタイルのデータ空間に変わります。
```

| 参照画像 | ▶ 参照カメラ移動 | ▶ 生成結果 |
|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/ed89d11bcd85e4ef671c0b53c284a40ba40fd16a2d0ed82b5c1ebfb6e5428cbb.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/09603d8bd80d49f18f4d3064dc0cdc6aad215cf0df0760bdeb1bba0a54c957de.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/94baed3c2b594fcaaf352764b8a27241~tplv-e844mpvzdi-image.image) | [![▶ クリックして再生](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/58436acdf25cd17c6235a2fa08adc1d97e6d6b0551c3df242abda9219b51f7b0.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/c10f7743da3d41f1a74e9397f327f100~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-2-4"></a>

## ケース 2-3-2-4 · ダンスムーブ + プッシュプルカメラ移動

**入力:** 1 つのキャラクター画像 + 1 つの参照ビデオ

### プロンプト

```
@image1 女性スターをメインの被写体として。@video1 からのカメラ移動スタイルをリズミカルなプッシュプルパン移動で参照します。スターの動きは @video1 の女性キャラクターのダンスムーブも参照し、ステージで精力的にパフォーマンスします。
```

| 参照画像 | ▶ 参照ムーブ | ▶ 生成結果 |
|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/8b5f8df568c9bc97a0a13a1a5717ea1a72b2dc28fc2b96dd3a4a9b4b99f54fed.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/3f8756ffb8fa500a074c1135a1d254ac00e4a8dc03f76f599c6d9faa190c3b62.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/3cc1bdf1899e4ef9808dd702a0769d52~tplv-e844mpvzdi-image.image) | [![▶ クリックして再生](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/53e17b0c768967b9832c6e6f5aacf6db168aae658adc07619971e1c4ea2df6df.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/d1f328b1c8de47c3b32e8bc8689a498a~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-2-5"></a>

## ケース 2-3-2-5 · マルチキャラクター戦闘（楓の葉の森）

**入力:** 5 つのキャラクター/シーン画像 + 1 つの参照ビデオ

### プロンプト

```
@image1 と @image2 から 2 つのキャラクター。シーンは @image3 の楓の葉の森にあります。@video1 から戦闘動作とカメラ移動を参照します。2 つのキャラクターが楓の葉が舞う森で激しく戦闘します。カメラは複数の角度から戦闘シーンをキャプチャし、@image4 と @image5 の環境の詳細を参照します。戦闘シーンは動的で視覚的なインパクトに満ちています。
```

| ref1 | ref2 | ref3 | ref4 | ref5 | ▶ 参照戦闘 | ▶ 生成結果 |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/e461daef2a7148350ea90e207e162c47e64ad7c94ddd6f74aee1a97be34a481c.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/ff540e5ed109fddb580a5c482d7523343de73297ec3ac9779301d285e6022553.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/ae8523c97bc7f3abab685f5d2d92dd26538be4ab1bddfefa353dc638e0aa43c4.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/15df12e1b590bbffca4594f0bd337863b8ff4e35815c97edee22dfe9148e5c69.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/7ae92fd7a8cb5982731dd0f35bd7e6183df5690b4128fbd824cd1f3603a1c017.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/39e689afd96c6e35755ce69b91d81b621bb780159f1673b0ca3d73039d2072d4.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/24da551247cb462fad3217fade0139c0~tplv-e844mpvzdi-image.image) | [![▶ クリックして再生](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/27a177fd35216ee2d4966b49f9ec9d3b947323c5a2715e766770dbde3ffb72b5.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/b355b23d500d4ad59e988cff45a20db8~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-2-6"></a>

## ケース 2-3-2-6 · 戦闘 + 軌道カメラ移動（デュアルビデオ参照）

**入力:** 2 つの画像 + 2 つの参照ビデオ

### プロンプト

```
video1 からキャラクター動作を参照します。video2 から軌道カメラレンズ言語を参照します。キャラクター 1 とキャラクター 2 の間の戦闘シーンを生成します。戦闘は星空の夜の下で行われます。戦闘中に白いほこりが上昇します。戦闘シーンは非常に精巧で緊張した雰囲気です。
```

| ref1 | ref2 | ▶ ムーブ参照 | ▶ カメラ移動参照 | ▶ 生成結果 |
|:---:|:---:|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/5abde80f621a62b6afe72c12d40e814deed6c2e67a32cc33790ee9df5fe80daa.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/b62a862bfaa6c22fc20402ea2f772011f29c9e36f83a6d73b6832ea68f1360da.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/12f3a6a11103ea74afe543ece88653ad0cd9ac80474273c509b12394c1c43857.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/e335c9c45b9344b7be93c00c840749a8~tplv-e844mpvzdi-image.image) | [![▶ ref2](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/2b4044446da404aeff937093fd6fff0ac6f1dda0950100acdd49dbddc9ef24a9.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/a72a4da028d643658eea2bfc41c6cd8e~tplv-e844mpvzdi-image.image) | [![▶ クリックして再生](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/5232cf658bd73f99f928dc5f3ecc0b52eb3090976ff5652e842a2202d38dce59.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/525d65ee15b544239b4d367136fc3c1b~tplv-e844mpvzdi-image.image) |

---

> **コア技術:** 複数の参照ビデオを使用する場合、各ビデオの目的を明確に指定します（ムーブ参照/カメラ参照）。モデルに推測させないでください。
