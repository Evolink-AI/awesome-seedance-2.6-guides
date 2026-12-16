🌐 [English](../en/03-creative-effects.md) | [简体中文](../zh-CN/03-creative-effects.md) | [繁體中文](../zh-TW/03-creative-effects.md) | [Español](../es/03-creative-effects.md) | **[日本語](../ja/03-creative-effects.md)** | [한국어](../ko/03-creative-effects.md) | [Türkçe](../tr/03-creative-effects.md) | [Français](../fr/03-creative-effects.md) | [Deutsch](../de/03-creative-effects.md)

---

# 03 · クリエイティブテンプレート / 複雑なエフェクトの正確な複製

> クリエイティブなトランジション、完成した広告、複雑な編集 — リファレンスビデオがあれば、モデルはリズムと視覚的構造を識別して正確に複製できます

> **機能インデックス:** [01 一貫性](01-consistency.md) · [02 カメラ移動](02-camera-movement.md) · [03 クリエイティブエフェクト](03-creative-effects.md) · [04 ストーリー完成](04-story-completion.md) · [05 ビデオ拡張](05-video-extension.md) · [06 オーディオボイス](06-audio-voice.md) · [07 連続性](07-continuity.md) · [08 ビデオ編集](08-video-editing.md) · [09 音楽同期](09-music-sync.md) · [10 感情](10-emotion.md)

---

<a id="case-2-3-3-1"></a>

## ケース 2-3-3-1 · SF眼鏡が複数の世界を旅する

**入力:** 4つのシーン画像 + 1つのリファレンスビデオ

### プロンプト

```
@video1のキャラクターを@image1に置き換えます。@image1は最初のフレームです。キャラクターはバーチャルSF眼鏡をかけます。@video1のカメラ移動と近い軌道ショットを参照します。三人称視点からキャラクターの主観的視点への遷移。AIバーチャル眼鏡を通してシャトルして@image2の深い青い宇宙に到着します。複数の宇宙船が現れ、距離に向かってシャトルします。カメラは宇宙船に続いて@image3のピクセルワールドにシャトルします。カメラはピクセル山と森の世界の上を低く飛びます。内部の木々が成長して現れます。その後、視点が上に傾いて@image4の薄緑色のテクスチャ惑星に急速にシャトルします。カメラは惑星の表面をシャトルしてスキムします。
```

| 画像1（キャラクター） | 画像2（宇宙） | 画像3（ピクセルワールド） | 画像4（惑星） | ▶ リファレンスビデオ | ▶ 生成結果 |
|:---:|:---:|:---:|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/587dedeee03ffb149c9e3fd2d4a2f9581a1bc267174a96aae5036e63a9025a96.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/f41fc4d58b29584af22503bc1288ab096aa3b1a0904b1ddcc8c1e02807ba423c.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/e23ca3195ba1a1542a617e081b1db496cb3b5136a4218438f9de79440ab2cea4.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/0c7606768b0723795a2653d4e7159c21a0dfec3ba91d548b73571a89a62c2965.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/d3fcfb4bf07c2d660e44d3c64964b57ca3accc2984a97ea75286fd230cd1dd20.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/e651272362e7407092f0178eb67f60b4~tplv-e844mpvzdi-image.image) | [![▶ クリックして再生](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/20a44eaa77946be07ce8e561f062c3498d86a3fb2cfff38acfd02e8c2c58f5f2.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/c300d4303f5f4cf689e69a7fe0e45085~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-3-2"></a>

## ケース 2-3-3-2 · 魚眼レンズ衣装フラッシュカット

**入力:** 6つの画像（キャラクター+衣装） + 1つのリファレンスビデオ

### プロンプト

```
最初の画像からモデルの顔の特徴を参照します。モデルはリファレンス画像2-6の衣装を着用し、いたずら好き、冷たい、かわいい、驚いた、クールなポーズでカメラに近づきます。各ポーズは異なる衣装を着ています。各変更はシーンカットを伴います。@video1の魚眼レンズエフェクトとダブルイメージフラッシュまぶしいエフェクトを参照します。
```

| ref1 | ref2 | ref3 | ref4 | ref5 | ref6 | ▶ リファレンスエフェクト | ▶ 生成結果 |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/b6a5ee66829b4372182e89198dd6ce3465be214536154e818422c8c800b79a4d.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/dc09295f0281dfaffd0e2cd370c4c174dc242841881e1e65a7ba69feafa3f693.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/ab2e05300a62222cf80dbca199d16587cc3da02284add84d1d14fede5ede6c0d.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/fc312dd03dd15bebd84c2aac221965ae63fa9c80aa74ca15548f45240e57bb63.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/7ab9364d26794972418c996f0ac59d93ed1eccd33fc79ecac581e0976c11cef7.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/855775b6d4e6e5fc319168fe8c7a8187e5b8b8a5d617e16446c95f9478591996.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/fcb19819dbdb9ba4f5a969aecd4d1eaf26a1f7dd74fe69845b428062660a80de.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/ee756a29b71e407b9e73d9b68d431e2c~tplv-e844mpvzdi-image.image) | [![▶ クリックして再生](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/fa8471e7e98057615d8b71557c7f28df2155a7d7f6717a036483f8407ddc057b.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/a0a8aa943ccc46819539251f4dbde669~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-3-3"></a>

## ケース 2-3-3-3 · ダウンジャケット広告クリエイティブ複製

**入力:** 3つの画像 + 1つのリファレンスビデオ

### プロンプト

```
リファレンスビデオから広告の創造性を参照します。提供されたダウンジャケット画像を使用し、ガチョウのダウン画像と白鳥画像を参照します。次の広告コピーと組み合わせます：「これはガチョウのダウンです、これは暖かい白鳥です、これは着用可能な北極白鳥ダウンジャケットです、新年のために暖かく着用してください、人生を暖かく生きてください。」新しいダウンジャケット広告ビデオを生成します。
```

| ref1 | ref2 | ref3 | ▶ リファレンス広告 | ▶ 生成結果 |
|:---:|:---:|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/3022342541c78572378cae0271a042e441f5ec13e8fcdda7f3c1ac8fe45974df.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/b1bae9f4b7e8e5496bee9ba74744602548d2c477d0453e550ce41a7fe4b7a92d.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/251b4818459fced555efe26171dcb778aac73c7d7c3b447a5f34bbb6e4ea0a67.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/729879e1fb65769967d7d38ad8e9aff9815fea16025ea2562d6072010fbc02a6.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/4b733ede94ed4e998bde3c610017b4c7~tplv-e844mpvzdi-image.image) | [![▶ クリックして再生](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/2ae5e8cee9d71903d7cf4e500f70ac11c5a4a70b0f348ea0603329443022753a.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/b97323b9fa604f68a305b89321e9054b~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-3-4"></a>

## ケース 2-3-3-4 · 墨絵太極拳功夫

**入力:** 1つのキャラクター画像 + 1つのリファレンスビデオ

### プロンプト

```
黒と白の墨絵スタイル。@image1のキャラクターは@video1のエフェクトと動きを参照して、墨絵太極拳功夫のセグメントを実行します。
```

| リファレンス画像 | ▶ リファレンス動き | ▶ 生成結果 |
|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/ea1a19eb96989c5c48134245df8e1ae85884f3a96f1f3dac5f2723043026f1dd.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/a4062d90e05586faebc96c46d0953fd6156d6aa827f11731feb968c4965f4fd7.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/c699e6e2bb9940db9b0a80c3997dc249~tplv-e844mpvzdi-image.image) | [![▶ クリックして再生](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/74ba83731a4a9dd4d235cf3a6a0eccfa7b5e0e1f199452ca91d07ba7531dd915.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/41071b2e2685444097fb0823f55a6238~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-3-5"></a>

## ケース 2-3-3-5 · 液体金属変身

**入力:** 2つの画像 + 1つのリファレンスビデオ

### プロンプト

```
@image1の人物は液体金属に変身し始めます。変身プロセスは@video1のエフェクトを参照します。液体金属は流動的で光沢があり、@image2の最終形態に変身します。
```

> 上のプロンプトは応用例です。下の元映像ではバラが広がりながら衣装が変わります。 [中文 ↗](../zh-CN/03-creative-effects.md#case-2-3-3-5)

| ref1 | ref2 | ▶ 参考映像 | ▶ 生成結果 |
|:---:|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/13b880b1d7ebb231cc5cb416a18faa735c52d55d22ca700a23942d989e77e841.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/010d2d63b3fdc7857f2c3d343f4742f261ec225463ddb1bdb0a96a910dc4ecbc.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/5126ae3af98243beab9ae0d5b3e337bf3d7b9ca5d3746c6786a242d178849a8a.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/662dcc4347fa46bb82289c96dccf9254~tplv-e844mpvzdi-image.image) | [![▶ クリックして再生](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/c00ad3a98f3ab3a83fdc91ae8ded7ac52209c3a4c5b4838f7273cc9181241f96.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/37492e6d68284b3d825b17afcf8e852c~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-3-6"></a>

## ケース 2-3-3-6 · 3D立体映画ポスター

**入力:** 1つの画像 + 1つのリファレンスビデオ

### プロンプト

```
@image1のポスターを3D立体映画スタイルに変換します。カメラは前後に移動し、立体的な深度効果を作成します。@video1の3D効果を参照します。
```

> 上のプロンプトは応用例です。下の元映像では2枚の画像を使ってパズルのように場面を切り替えます。 [中文 ↗](../zh-CN/03-creative-effects.md#case-2-3-3-6)

| ref1 | ref2 | ▶ 参考映像 | ▶ 生成結果 |
|:---:|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/d6d187d0b39e3dcb6ed6c484bc1d531f5af2c60ab8502ffbdd06648e2ea2138d.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/cb2695a859f8054c697a18d58f8f2d9e2264a2c9b3f951904467e52a2ae6b536.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/d906a3444fdd29b5a2013b06e57907012fc53c43ee606bcf11f9ce40d504d5d3.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/f11cb55723f04c16a49ceb944f7a7481~tplv-e844mpvzdi-image.image) | [![▶ クリックして再生](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/03eb67de2bb774aadad4c0877162a5ce6766a46d2a1423ef2390ef7a7ff00af9.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/ff097e7c4fd5453eb7b10682c2f0dcf6~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-3-7"></a>

## ケース 2-3-3-7 · ゴールデンパーティクルタイトルシーケンス

**入力:** 1つのテキスト/ロゴ画像 + 1つのリファレンスビデオ

### プロンプト

```
黒い画面で開始します。@video1からパーティクルエフェクトとマテリアルを参照します。金色の砂粒が画面の左側からドリフトして右側に掃き、画面を覆います。@video1からパーティクル分散エフェクトを参照します。@image1テキストは画面の中央に徐々に表示されます。
```

| リファレンス画像（テキスト） | ▶ リファレンスパーティクルエフェクト | ▶ 生成結果 |
|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/f5700caff1b0d416ee0956d9e5dcbb87c218d99855d4adc253d7b1c1e6723b9e.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/82f8c8f3dfd6d7f4c8b9620386d3842be2df7b42e5d8450005b3976048513665.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/046c0ea5ff2c40318974e23d489fa757~tplv-e844mpvzdi-image.image) | [![▶ クリックして再生](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/5508780ce1388b490b4ca4107e75a8bab4a35fe6e25006c844942649bb553ecd.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/adb8d196750f44058b63510fa0108e9a~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-3-8"></a>

## ケース 2-3-3-8 · インスタントラーメンを食べる抽象的なパフォーマンスアート

**入力:** 1つのキャラクター画像 + 1つのリファレンスビデオ

### プロンプト

```
@image1のキャラクターは@video1のエフェクトと動きを参照して、インスタントラーメンを食べる抽象的なパフォーマンスアートを実行します。
```

| リファレンス画像 | ▶ リファレンス動き | ▶ 生成結果 |
|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/1d3356d65a81cb8e96d1731d4fa90f8aedfa247bcef192b3ee20cb6725977c0c.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/a3aa85c1fadf8cd2a6dbb0d9ae7d3d8cddcdc99271a57deb508bfc6bcc7868ea.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/92f34bc938bd49b08077a9f0604fcfbf~tplv-e844mpvzdi-image.image) | [![▶ クリックして再生](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/b8d0d3870d913bece80e3c34880b9550f4923659714663b456f5ab7a3bd48d7b.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/f6144fc5eb7f481b9c6f03dfb45a6d52~tplv-e844mpvzdi-image.image) |

---

> **コア技術:**
> - リファレンスビデオがあれば、モデルはリズムと視覚的構造を正確に識別できます
> - 複数のエフェクトを組み合わせる場合は、各エフェクトを明確に説明してください
> - パーティクルエフェクトは「ドリフト」「掃く」「分散」などの動詞で説明するとより正確です
