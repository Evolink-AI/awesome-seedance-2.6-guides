🌐 [English](../en/10-emotion.md) | [简体中文](../zh-CN/10-emotion.md) | **繁體中文** | [Español](../es/10-emotion.md) | [日本語](../ja/10-emotion.md) | [한국어](../ko/10-emotion.md) | [Türkçe](../tr/10-emotion.md) | [Français](../fr/10-emotion.md) | [Deutsch](../de/10-emotion.md)

---

# 10 · 情緒演繹更好

> 細膩的情感表達、誇張的喜劇反應、複雜的情緒轉變——模型都能理解並生成


> **能力索引：** [01 一致性](01-consistency.md) · [02 運鏡複刻](02-camera-movement.md) · [03 創意特效](03-creative-effects.md) · [04 劇情補全](04-story-completion.md) · [05 視頻延長](05-video-extension.md) · [06 音色聲音](06-audio-voice.md) · [07 一鏡到底](07-continuity.md) · [08 視頻編輯](08-video-editing.md) · [09 音樂卡點](09-music-sync.md) · [10 情緒演繹](10-emotion.md)

---

<a id="case-2-3-10-1"></a>

## Case 2-3-10-1 · 崩潰大叫（鏡子前）

**輸入：** 2張圖 + 1個參考視頻（情緒/動作）

### Prompt

```
@圖片1的女子走到鏡子前，看著鏡子裡面的自己，姿勢參考@圖片2，沉思了一會突然開始
崩潰大叫，抓鏡子的動作崩潰大叫的情緒和表情完全參考@視頻1。
```

| ref1（角色） | ref2（姿勢參考） | ▶ 參考情緒視頻 | ▶ 生成結果 |
|:---:|:---:|:---:|:---:|
| <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/e5bd881c43c24c98b1800c4325a93b1c~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/7110ae56583d4132bafb82e5911f2b37~tplv-e844mpvzdi-image.image" width="120"> | [![▶ ref1](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/446164e5dce74a04bc9cffba70222235~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/fcc502d6e355479b823da15179fdfd57~tplv-e844mpvzdi-image.image) | [![▶ 點擊播放](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/c11cc291caf8402c8a430279da992ad5~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/0a89eaa67e484b369d0793ee315c707f~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-10-2"></a>

## Case 2-3-10-2 · 油煙機廣告（情緒對比）

**輸入：** 3張圖（2角色 + 1產品）

### Prompt

```
這是一個油煙機廣告，@圖片1作為首幀畫面，女人在優雅的做飯，沒有煙霧，鏡頭快速向右邊
搖動，拍攝@圖片2男人滿頭大汗面紅耳赤在做飯，濃煙滾滾，鏡頭向左邊搖動推進拍攝@圖片1
桌面上的一個油煙機，油煙機參考@圖片3，油煙機在瘋狂抽煙。
```

| ref1（優雅女） | ref2（狼狽男） | ref3（油煙機） | ▶ 生成結果 |
|:---:|:---:|:---:|:---:|
| <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/395fafa70bb846e7a1868ab87479822c~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/12f6fcce01184310ba7203348742ae83~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/d938803c19ba46b2a764a7fa017ee0bd~tplv-e844mpvzdi-image.image" width="120"> | [![▶ 點擊播放](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/4f9797b7ff0e467ab36cb848074a9dcb~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/a917ba867f4e49abbe52ccbcd5109bea~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-10-3"></a>

## Case 2-3-10-3 · 人物變熊（喜劇爆發）

**輸入：** 4張圖

### Prompt

```
@圖片1作為畫面的首幀圖，鏡頭旋轉推近，人物突然抬頭，人物面部長相參考@圖片2，
開始大聲咆哮，激動帶有一些喜劇色彩，參考@圖片3的表情神態。然後人物身體變身成為
一隻熊，參考@圖片4.
```

| ref1（首幀） | ref2（面部） | ref3（表情） | ref4（熊） | ▶ 生成結果 |
|:---:|:---:|:---:|:---:|:---:|
| <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/612c381dcb874618b5f70216a298b749~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/0538df756dd14cbeb5b5265468a62f12~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/dc0606fa8d814eb1b0a14329efa56d91~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/8793f9d665b740cb8842b18ecd77cc0c~tplv-e844mpvzdi-image.image" width="120"> | [![▶ 點擊播放](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/131146abad284d2694f4221c7c428223~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/75dfafd888034850a78ef5c1ead75b16~tplv-e844mpvzdi-image.image) |

---

> **核心技巧：**
> - 情緒描述要具體：不說"很傷心"，而是"淚水沿臉頰滑落，嘴角微微顫抖"
> - 表情參考圖比文字描述更準確
> - 情緒轉變要有觸發點："沉思了一會**突然**開始崩潰"——"突然"是關鍵詞
