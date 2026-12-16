🌐 [English](../en/05-video-extension.md) | [简体中文](../zh-CN/05-video-extension.md) | **繁體中文** | [Español](../es/05-video-extension.md) | [日本語](../ja/05-video-extension.md) | [한국어](../ko/05-video-extension.md) | [Türkçe](../tr/05-video-extension.md) | [Français](../fr/05-video-extension.md) | [Deutsch](../de/05-video-extension.md)

---

# 05 · 視頻延長

> 已有視頻作為基礎，按提示詞平滑延長，接著拍續集

**注意：** 選擇的"生成時長"= **新增部分**的時長，不是總時長。


> **能力索引：** [01 一致性](01-consistency.md) · [02 運鏡複刻](02-camera-movement.md) · [03 創意特效](03-creative-effects.md) · [04 劇情補全](04-story-completion.md) · [05 視頻延長](05-video-extension.md) · [06 音色聲音](06-audio-voice.md) · [07 一鏡到底](07-continuity.md) · [08 視頻編輯](08-video-editing.md) · [09 音樂卡點](09-music-sync.md) · [10 情緒演繹](10-emotion.md)

---

<a id="case-2-3-5-1"></a>

## Case 2-3-5-1 · 驢騎摩托車腦洞廣告（延長 15s）

**輸入：** 2張角色參考圖 + 1個原視頻

### Prompt

```
延長15s視頻，參考@圖片1、@圖片2的驢騎摩托車的形象，補充一段腦洞廣告
畫面1：側面固定鏡頭，驢騎著摩托車衝出棚欄，旁邊的雞受到驚嚇
畫面2：驢騎著摩托在沙地盤旋，先特寫摩托輪胎，再切到半空中俯拍驢騎著摩托車做著盤旋特技，掀起煙霧
畫面3：背景是雪山鏡頭，驢騎著車從山坡飛越過，廣告語在主體背後，通過遮罩的形式
中間出現"Inspire Creativity,Enrich Life"，最後在摩托飛過，揚起一陣塵煙
```

| ref1 | ref2 | ▶ 原視頻 | ▶ 生成結果 |
|:---:|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/8b877c9e2222a2a8d6f6190599b8712668112ee5f76b115aa17573339faa73f3.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/fa0f689247e4b2f9fbe595189e602e90af399b0751efbb7e5c324da4c5b2cbe5.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/961d74c5acfd59100edc337b0a4849eec5c314de31031bdefec183b3b8a1e65e.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/1f6cf5efa5b84b13b87b5e1064bc74b3~tplv-e844mpvzdi-image.image) | [![▶ 點擊播放](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/02f04afb49b052ba239a65f3e8c7705dd9f3d45ce3030494560485e00d239525.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/a0267e9b373144d399673c912420a079~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-5-2"></a>

## Case 2-3-5-2 · 健身廣告（延長 6s）

**輸入：** 2張產品圖 + 1個原視頻

### Prompt

```
6s
將視頻延長6s，出現電吉他的激昂音樂，視頻中間出現"JUST DO IT"的廣告字體後逐漸淡化，
鏡頭上移到天花板，一個健碩的男人拉著吊環，上半身穿著@圖1的緊身健身服，背面印有
@圖2的"Fitness"logo，男人用健碩的上肢拉上吊環，隨後視頻中間出現"DO SOME SPORT"
的廣告結束字體。
```

| ref1（健身服） | ref2（Logo） | ▶ 原視頻 | ▶ 生成結果 |
|:---:|:---:|:---:|:---:|
| <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/937c03478f59521c3a2d63eda576a5e68a34cdca8ee7031f8e2a00fcbf4d28bb.webp" width="120"> | <img src="https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/4b145f0ea10e50550115298c0398167f3f53975dace8d853bdb5822689f196fb.webp" width="120"> | [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/b578b7b958620482014a3acc6950ddb48ee8ed85755daa8b78a715bcdc7b4add.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/b0ec4c068bb447be8b0c61163faa7e43~tplv-e844mpvzdi-image.image) | [![▶ 點擊播放](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/ae0b77c5e0aba380bcad6902e56c891bdeb8141a75c4271f3deac7ccc35b89ad.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/91713bfcd377453eb9d2bc9e3dd49345~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-5-3"></a>

## Case 2-3-5-3 · 咖啡品牌片尾（延長 15s）

**輸入：** 1個原視頻

### Prompt

```
15s
將@視頻1延長15秒。1-5秒：光影透過百葉窗在木桌杯身上緩緩滑過，樹枝伴隨著輕微呼吸
般的晃動。6-10秒：一粒咖啡豆從畫面上方輕輕飄落，鏡頭向咖啡豆推進至畫面黑屏。
11-15秒：英文漸顯第一行"Lucky Coffee"，第二行"Breakfast"，第三行"AM 7:00-10:00"。
```

| ▶ 原視頻 | ▶ 生成結果 |
|:---:|:---:|
| [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/09cb3e38a2f5ba0f7e9dcdb6800cd6c130fd4135c84eae66dd8fd0497573c0b5.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/45491c93c03b4ff0a56e8a86e3e05a6a~tplv-e844mpvzdi-image.image) | [![▶ 點擊播放](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/094739d3147b39681dc1faca7157c011e9405758c068821e1b8d49fabe68e7f0.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/e24d176f7cfb4ddd971a5546a157ccce~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-5-4"></a>

## Case 2-3-5-4 · 街頭向日葵（向前延長 10s）

**輸入：** 1個原視頻

### Prompt

```
10s
向前延長10s，溫暖的午後光線裡，鏡頭先從街角那排被微風掀動的遮陽篷開始，慢慢下移到
牆根處幾株探出頭的小雛菊。緊接著，畫面裡出現主人公的紅色板鞋，他正蹲在街邊花攤前，
笑著把一大捧向日葵攏進懷裡，花瓣蹭過他的白T恤。他轉身踏上滑板時，花攤老闆笑著喊了
句"小心花瓣飛啦！"，他衝老闆揮了揮手，然後才開始滑行，幾片金黃的花瓣已經先一步從
花束裡掙脫出來，落在了滑板的板面。
```

| ▶ 原視頻 | ▶ 生成結果 |
|:---:|:---:|
| [![▶ ref1](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/d3a469c56c1b0aef94794fd411dc4b6112b56ba5b31f90bca3cffb5307cf7064.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/861ab54a460c48b4bb65ee894e4058fe~tplv-e844mpvzdi-image.image) | [![▶ 點擊播放](https://pub-62cf7640cd0f4066b60933bd2e9b85ef.r2.dev/model-repo-media/awesome-seedance-2.6-guides/archive/seedance-2-0/2a4b16214dfee79954706f9ddf1e41b5811cef378df5df80ce0fcf525751ff28.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/0d65a10a16b1471e8f0691149162a0ae~tplv-e844mpvzdi-image.image) |

---

> **核心技巧：**
> - 說明"向前延長"還是"向後延長"
> - 生成時長 = 新增的秒數（不是總時長）
> - 用時間節點分段（"1-5秒/6-10秒"）讓銜接更自然
