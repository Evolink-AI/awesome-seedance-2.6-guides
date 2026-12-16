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
| <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/e16ee46ee8d4489b8f5f6c5136b2fb00~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/06dbe42effdc4eed8fabe6b2f2e3d465~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/5b2669027357498b948cd7037dda9ed5~tplv-e844mpvzdi-image.image" width="120"> | [![▶ ref1](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/f36edb60ae94471280ed56ffdd48d050~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/e112cd4ab47442269a3ff13a92c6a6b6~tplv-e844mpvzdi-image.image) | [![▶ クリックして再生](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/6d57d8e22d7d4d6e9917446362c4259f~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/2157b84cfea5489fa7174dd3258d8304~tplv-e844mpvzdi-image.image) |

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
| <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/e16ee46ee8d4489b8f5f6c5136b2fb00~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/3bbd3c4bee5c49a3a02a11201d64685c~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/e84a70b38f2d48cf8dbd42f987b99cb9~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/00752d9d28bb40d5a74285575a74920a~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/f5a3fc2df0ee4092bee4a01668698f44~tplv-e844mpvzdi-image.image" width="120"> | [![▶ ref1](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/c230dee170ed4938b87f33a34e087a2c~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/e0633b13a25f4ce5a3ce987978f88805~tplv-e844mpvzdi-image.image) | [![▶ クリックして再生](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/3530162c525349239ac7b6ab3d15fced~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/b41c26c09a8e4cb8822fb269149cde47~tplv-e844mpvzdi-image.image) |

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
| <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/b20b2b68097f4115a5c6c9a985df0bd9~tplv-e844mpvzdi-image.image" width="120"> | [![▶ ref1](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/380712ed2ac84756bcab702baa9744cb~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/94baed3c2b594fcaaf352764b8a27241~tplv-e844mpvzdi-image.image) | [![▶ クリックして再生](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/c2a4f9223af44f40a9c2893da3f239d0~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/c10f7743da3d41f1a74e9397f327f100~tplv-e844mpvzdi-image.image) |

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
| <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/106ad053b3e343fba8a28cffc84ec68f~tplv-e844mpvzdi-image.image" width="120"> | [![▶ ref1](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/6383801ead634383aec76a7f0c59c6f8~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/3cc1bdf1899e4ef9808dd702a0769d52~tplv-e844mpvzdi-image.image) | [![▶ クリックして再生](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/daf14f4522b24bad865a136423962304~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/d1f328b1c8de47c3b32e8bc8689a498a~tplv-e844mpvzdi-image.image) |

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
| <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/a9d9dbc81e1a477b9f4ba5af8abbd6d8~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/4657dfed00214fa68e0e24c4bef18ca8~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/1d6df8ba661f43a6b3405cdc97ada26a~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/dd287b533558436cb9d5353073847333~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/ce0c1c36fa864818833b8612364736bc~tplv-e844mpvzdi-image.image" width="120"> | [![▶ ref1](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/3b9381991f8e474a8c6ea9267f9ff7fb~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/24da551247cb462fad3217fade0139c0~tplv-e844mpvzdi-image.image) | [![▶ クリックして再生](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/01d0ac229a4b4d80b02da9041904d6cf~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/b355b23d500d4ad59e988cff45a20db8~tplv-e844mpvzdi-image.image) |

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
| <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/3a3b1147ee8546ceb85c7ff06d9b14b7~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/52dfd086a3084879ac3470603050c06b~tplv-e844mpvzdi-image.image" width="120"> | [![▶ ref1](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/7c574fce22da439fa766e8a13dd29520~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/e335c9c45b9344b7be93c00c840749a8~tplv-e844mpvzdi-image.image) | [![▶ ref2](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/435ea8e1d0e44844bc248c38a9a1b9bc~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/a72a4da028d643658eea2bfc41c6cd8e~tplv-e844mpvzdi-image.image) | [![▶ クリックして再生](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/b0ea575e95d946eb8f94c2b41faf0602~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/525d65ee15b544239b4d367136fc3c1b~tplv-e844mpvzdi-image.image) |

---

> **コア技術:** 複数の参照ビデオを使用する場合、各ビデオの目的を明確に指定します（ムーブ参照/カメラ参照）。モデルに推測させないでください。
