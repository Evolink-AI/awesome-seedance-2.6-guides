🌐 [English](../en/02-camera-movement.md) | [简体中文](../zh-CN/02-camera-movement.md) | **繁體中文** | [Español](../es/02-camera-movement.md) | [日本語](../ja/02-camera-movement.md) | [한국어](../ko/02-camera-movement.md) | [Türkçe](../tr/02-camera-movement.md) | [Français](../fr/02-camera-movement.md) | [Deutsch](../de/02-camera-movement.md)

---

# 02 · 精確攝影機運動和動作複製

> 上傳參考影片，模型識別鏡頭語言和動作節奏，精確複製到新場景

> **功能索引：** [01 一致性](01-consistency.md) · [02 攝影機運動](02-camera-movement.md) · [03 創意效果](03-creative-effects.md) · [04 故事完成](04-story-completion.md) · [05 影片延伸](05-video-extension.md) · [06 音頻語音](06-audio-voice.md) · [07 連貫性](07-continuity.md) · [08 影片編輯](08-video-editing.md) · [09 音樂同步](09-music-sync.md) · [10 情感](10-emotion.md)

---

<a id="case-2-3-2-1"></a>

## 案例 2-3-2-1 · 希區考克變焦 + 機械臂軌道

**輸入：** 3 張圖像 + 1 個參考影片

### 提示詞

```
參考 @image1 中男人的圖像。他在 @image2 的電梯中。完全參考 @video1 中所有攝影機運動效果和主角的面部表情。當主角感到害怕時，應用希區考克變焦效果。然後是幾個軌道鏡頭，展示電梯內部視角。電梯門打開，跟隨攝影機走出電梯。電梯外的場景參考 @image3。男人環顧四周。參考 @video1 使用機械臂多角度跟隨角色的視線。
```

| 圖像 1（角色） | 圖像 2（電梯） | 圖像 3（電梯外） | ▶ 參考攝影機運動 | ▶ 生成結果 |
|:---:|:---:|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/a5e4b872d2f6375d179218c12143d0ed198f06144e6628db20952d2a9d1f0d2d.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/6b83e9e3c937feb9dac9603c41ad02432255fe0b95c433adbfa6a70870160f1c.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/9218e45a1dcb749e60b87b4353a7a448883a09c549dbb1fa8e9fcc94e1c5e82c.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/8f1d9354327d1f154dbf0d1a032e04d77f26c1727271caebf8080f9d4d58d6e0.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/e112cd4ab47442269a3ff13a92c6a6b6~tplv-e844mpvzdi-image.image) | [![▶ 點擊播放](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/b89f2d33c459c8815aac7b4eff8038f12d8a27d8c4c3d99488e4d10e61bb45bb.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/2157b84cfea5489fa7174dd3258d8304~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-2-2"></a>

## 案例 2-3-2-2 · 轉角追逐 + 多場景追蹤

**輸入：** 5 個場景圖像 + 1 個參考影片

### 提示詞

```
參考 @image1 中男人的圖像。他在 @image2 的走廊中。完全參考 @video1 中所有攝影機運動效果和主角的面部表情。攝影機跟隨主角在 @image2 中轉角奔跑，然後在 @image3 的長走廊中，攝影機從後方追蹤視角轉換為圍繞主角前方的軌道。攝影機然後向右平移 90 度以拍攝 @image4 中的路口，突然停止然後向右平移 180 度，主角正面的特寫鏡頭。主角喘著粗氣。攝影機跟隨主角的視角環繞以觀察周圍環境，參考 @video1 的快速左右環繞攝影機運動以展示場景。然後拉回到 @image5，繼續追蹤主角的側面輪廓奔跑。
```

| ref1 | ref2 | ref3 | ref4 | ref5 | ▶ 參考攝影機運動 | ▶ 生成結果 |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/a5e4b872d2f6375d179218c12143d0ed198f06144e6628db20952d2a9d1f0d2d.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/1d9f367fe4becc3f7474bcfb27750ccfbd899253f7e31fb4736e03f29b484dcb.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/99626db0ba7b1c05360e8dcce8e08e6d3b4c09dce66dae7407b95e1b80ec2a28.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/c56723387038d5be36c73d2c443298afa89187c903897c4daf4978c92afd0efe.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/fb5658a730394df94c96a3e1a69be21fef074811936483a26a484dde80a846a2.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/641b9205ae867b9b878e78c4600c775c1d018a7b191343afc12708ebc1ea86c7.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/e0633b13a25f4ce5a3ce987978f88805~tplv-e844mpvzdi-image.image) | [![▶ 點擊播放](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/9c595054db0cb8ba15a1431a3868c8a934abdf27c67d96d4a06c8c76144fb13c.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/b41c26c09a8e4cb8822fb269149cde47~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-2-3"></a>

## 案例 2-3-2-3 · 產品旋轉特寫（平板電腦）

**輸入：** 1 個產品圖像 + 1 個參考影片

### 提示詞

```
@image1 平板電腦作為主要對象。攝影機運動參考 @video1。推進到屏幕的特寫。旋轉攝影機後，平板電腦翻轉以顯示其完整視圖。屏幕上的數據流不斷變化。周圍環境逐漸轉變為科幻風格的數據空間。
```

| 參考圖像 | ▶ 參考攝影機運動 | ▶ 生成結果 |
|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/ed89d11bcd85e4ef671c0b53c284a40ba40fd16a2d0ed82b5c1ebfb6e5428cbb.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/09603d8bd80d49f18f4d3064dc0cdc6aad215cf0df0760bdeb1bba0a54c957de.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/94baed3c2b594fcaaf352764b8a27241~tplv-e844mpvzdi-image.image) | [![▶ 點擊播放](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/58436acdf25cd17c6235a2fa08adc1d97e6d6b0551c3df242abda9219b51f7b0.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/c10f7743da3d41f1a74e9397f327f100~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-2-4"></a>

## 案例 2-3-2-4 · 舞蹈動作 + 推拉攝影機運動

**輸入：** 1 個角色圖像 + 1 個參考影片

### 提示詞

```
@image1 女性明星作為主要對象。參考 @video1 的攝影機運動風格，具有節奏性的推拉平移運動。明星的動作也參考 @video1 中女性角色的舞蹈動作，在舞台上精力充沛地表演。
```

| 參考圖像 | ▶ 參考運動 | ▶ 生成結果 |
|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/8b5f8df568c9bc97a0a13a1a5717ea1a72b2dc28fc2b96dd3a4a9b4b99f54fed.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/3f8756ffb8fa500a074c1135a1d254ac00e4a8dc03f76f599c6d9faa190c3b62.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/3cc1bdf1899e4ef9808dd702a0769d52~tplv-e844mpvzdi-image.image) | [![▶ 點擊播放](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/53e17b0c768967b9832c6e6f5aacf6db168aae658adc07619971e1c4ea2df6df.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/d1f328b1c8de47c3b32e8bc8689a498a~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-2-5"></a>

## 案例 2-3-2-5 · 多角色戰鬥（楓葉森林）

**輸入：** 5 個角色/場景圖像 + 1 個參考影片

### 提示詞

```
參考 @image1 和 @image2 中的兩個角色。場景在 @image3 的楓葉森林中。參考 @video1 的戰鬥動作和攝影機運動。兩個角色在楓葉紛飛的森林中進行激烈戰鬥。攝影機以多角度捕捉戰鬥場景，參考 @image4 和 @image5 的環境細節。戰鬥場景充滿動感和視覺衝擊力。
```

| ref1 | ref2 | ref3 | ref4 | ref5 | ▶ 參考戰鬥 | ▶ 生成結果 |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/e461daef2a7148350ea90e207e162c47e64ad7c94ddd6f74aee1a97be34a481c.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/ff540e5ed109fddb580a5c482d7523343de73297ec3ac9779301d285e6022553.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/ae8523c97bc7f3abab685f5d2d92dd26538be4ab1bddfefa353dc638e0aa43c4.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/15df12e1b590bbffca4594f0bd337863b8ff4e35815c97edee22dfe9148e5c69.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/7ae92fd7a8cb5982731dd0f35bd7e6183df5690b4128fbd824cd1f3603a1c017.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/39e689afd96c6e35755ce69b91d81b621bb780159f1673b0ca3d73039d2072d4.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/24da551247cb462fad3217fade0139c0~tplv-e844mpvzdi-image.image) | [![▶ 點擊播放](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/27a177fd35216ee2d4966b49f9ec9d3b947323c5a2715e766770dbde3ffb72b5.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/b355b23d500d4ad59e988cff45a20db8~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-2-6"></a>

## 案例 2-3-2-6 · 戰鬥 + 環繞攝影機運動（雙影片參考）

**輸入：** 2 個圖像 + 2 個參考影片

### 提示詞

```
參考 video1 中的角色動作。參考 video2 中的環繞攝影機鏡頭語言。生成角色 1 和角色 2 之間的戰鬥場景。戰鬥發生在星空夜晚。戰鬥中升起白色塵埃。戰鬥場景非常精緻，氛圍緊張。
```

| ref1 | ref2 | ▶ 動作參考 | ▶ 攝影機運動參考 | ▶ 生成結果 |
|:---:|:---:|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/5abde80f621a62b6afe72c12d40e814deed6c2e67a32cc33790ee9df5fe80daa.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/b62a862bfaa6c22fc20402ea2f772011f29c9e36f83a6d73b6832ea68f1360da.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/12f3a6a11103ea74afe543ece88653ad0cd9ac80474273c509b12394c1c43857.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/e335c9c45b9344b7be93c00c840749a8~tplv-e844mpvzdi-image.image) | [![▶ ref2](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/2b4044446da404aeff937093fd6fff0ac6f1dda0950100acdd49dbddc9ef24a9.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/a72a4da028d643658eea2bfc41c6cd8e~tplv-e844mpvzdi-image.image) | [![▶ 點擊播放](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/5232cf658bd73f99f928dc5f3ecc0b52eb3090976ff5652e842a2202d38dce59.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/525d65ee15b544239b4d367136fc3c1b~tplv-e844mpvzdi-image.image) |

---

> **核心技巧：** 使用多個參考視頻時，明確指定每個視頻的用途（動作參考/攝影機參考）。不要讓模型猜測。
