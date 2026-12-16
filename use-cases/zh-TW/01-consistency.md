🌐 [English](../en/01-consistency.md) | [简体中文](../zh-CN/01-consistency.md) | **繁體中文** | [Español](../es/01-consistency.md) | [日本語](../ja/01-consistency.md) | [한국어](../ko/01-consistency.md) | [Türkçe](../tr/01-consistency.md) | [Français](../fr/01-consistency.md) | [Deutsch](../de/01-consistency.md)

---

# 01 · 全面一致性增強

> 臉部、服裝、產品細節、場景、字體 — 保持生成前後的穩定一致性

> **功能索引：** [01 一致性](01-consistency.md) · [02 攝影機運動](02-camera-movement.md) · [03 創意效果](03-creative-effects.md) · [04 故事完成](04-story-completion.md) · [05 影片延伸](05-video-extension.md) · [06 音頻語音](06-audio-voice.md) · [07 連貫性](07-continuity.md) · [08 影片編輯](08-video-editing.md) · [09 音樂同步](09-music-sync.md) · [10 情感](10-emotion.md)

---

<a id="case-2-3-1-1"></a>

## 案例 2-3-1-1 · 角色場景一致性

**輸入：** 1 張參考圖像 | **時長：** 15 秒

### 提示詞

```
Man@image1 下班後疲憊地走過走廊，步伐逐漸放慢，最後停在公寓門前。特寫他的臉。男人深呼一口氣，調整心情，放下負面情緒，變得放鬆。然後特寫他尋找鑰匙、插入鎖中、進入公寓。他的小女兒和寵物狗開心地跑過來迎接和擁抱他。室內非常溫暖舒適。全程自然對話。
```

| 參考圖像 | ▶ 生成結果 |
|:---:|:---:|
| <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/85e504c1ed7e4224bb659c3a8482ec0f~tplv-e844mpvzdi-image.image" width="120"> | [![▶ 點擊播放](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/f926cc76b0264159b68d6ca46618d8f8~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/74afe9b4872c4c85abbcf7a3fc5ab0af~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-1-2"></a>

## 案例 2-3-1-2 · 角色替換 + 風格一致性

**輸入：** 1 個參考影片

### 提示詞

```
將 @video1 中的女孩替換為京劇花旦，場景在精緻的舞台上。參考 @video1 的攝影機運動和轉場效果，鏡頭與角色動作相匹配，具有終極舞台美感和增強的視覺衝擊力。
```

| ▶ 參考影片 | ▶ 生成結果 |
|:---:|:---:|
| [▶ 參考影片](https://image.agent-skills.cc/uploads/manual/v2_006.mp4) | [▶ 生成結果](https://image.agent-skills.cc/uploads/manual/v2_007.mp4) |

---

<a id="case-2-3-1-3"></a>

## 案例 2-3-1-3 · 複雜轉場一致性

**輸入：** 1 個參考影片

### 提示詞

```
參考 @video1 的所有轉場和攝影機運動，一個連續鏡頭。場景從棋盤開始，攝影機向左平移以顯示地板上的黃沙，攝影機向上移動到有腳印的海灘。一個穿著白色簡單服裝的女孩逐漸在海灘上走遠。攝影機切換到海浪沖刷的空中俯視圖（看不到人）。無縫漸變轉場，沖刷的波浪變成飄動的窗簾。攝影機拉回以顯示女孩臉部的特寫。全程一個連續鏡頭。
```

| ▶ 參考影片 | ▶ 生成結果 |
|:---:|:---:|
| [![▶ ref1](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/d51e269aa4314443b33c8d392a3b7ec5~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/227fde6d9b804f4f97d5a000ebbcc693~tplv-e844mpvzdi-image.image) | [![▶ 點擊播放](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/84cf17eca6fb4387b1e0369c76e6a437~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/07660c811760485c9f1ce1fb6d377777~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-1-4"></a>

## 案例 2-3-1-4 · 產品細節 + 文字一致性（磁性蝴蝶結廣告）

**輸入：** 1 個產品圖像

### 提示詞

```
0-2 秒：紅色、粉紅色、紫色、豹紋四種蝴蝶結的快速四幀閃切，展示 "chéri" 品牌字樣。旁白："用 chéri 磁性蝴蝶結創造無限美麗！"
3-6 秒：銀色磁性扣"咔嚓"合在一起的特寫，然後輕輕拉開，展示絲滑質感和便利性。旁白："只需 1 秒即可鎖定，完成最佳風格！"
7-12 秒：快速切換穿著場景：酒紅色蝴蝶結在大衣領口；粉紅色蝴蝶結綁在馬尾；紫色蝴蝶結綁在包帶；豹紋蝴蝶結掛在西裝翻領。旁白："從大衣、包包到髮飾，完成多才多藝、個性十足的風格！"
13-15 秒：四個蝴蝶結並排展示，品牌名稱 "chéri，為您帶來即時美麗！"
```

| 參考圖像 | ▶ 生成結果 |
|:---:|:---:|
| <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/816453eba32845e39ce74f114f0d7ed8~tplv-e844mpvzdi-image.image" width="120"> | [![▶ 點擊播放](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/ad8a80002aa641c28b255782dba60ca0~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/739bdef077154fd5bf54268a6c417a4c~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-1-5"></a>

## 案例 2-3-1-5 · 多角度產品展示（手提包）

**輸入：** 3 張參考圖像（主要/側面/材質）

### 提示詞

```
創建 @image2 中手提包的商業攝影機展示。手提包的側面參考 @image1，表面材質參考 @image3。確保展示手提包的所有細節。背景音樂應該宏大而有氛圍。
```

| 參考圖像 1（側面） | 參考圖像 2（主要） | 參考圖像 3（材質） | ▶ 生成結果 |
|:---:|:---:|:---:|:---:|
| <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/4bc5c458d3b948c282ce4c7c75bd3670~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/3dfe2e5a0313417295adfac066defd78~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/baae45b4193f481ba6ecac60f15e8d91~tplv-e844mpvzdi-image.image" width="120"> | [![▶ 點擊播放](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/c7880a45b32048bca7da51e134e4c62a~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/931d889661e6477f9ea8ccb88e376b07~tplv-e844mpvzdi-image.image) |

---

<a id="case-2-3-1-6"></a>

## 案例 2-3-1-6 · 多場景空間拼接

**輸入：** 1 個參考影片 + 4 個場景圖像

### 提示詞

```
使用 @image1 作為鏡頭的第一幀，第一人稱視角。參考 @video1 的攝影機運動效果。頂部場景參考 @image2，左側場景參考 @image3，右側場景參考 @image4。
```

| 第一幀（圖像 1） | 頂部（圖像 2） | 左側（圖像 3） | 右側（圖像 4） | ▶ 參考攝影機運動 | ▶ 生成結果 |
|:---:|:---:|:---:|:---:|:---:|:---:|
| <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/e5c8dcdc20eb4070aed099f5d31fdc0a~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/3a332f1798d543dfab5fbcc4057a4083~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/f7feaccbeaa04dd9b8be66b39da532ed~tplv-e844mpvzdi-image.image" width="120"> | <img src="https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/4467168264114834bf67fe057f40b605~tplv-e844mpvzdi-image.image" width="120"> | [![▶ ref1](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/059cecdd1cea47ba9b83001d608a8a99~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/2d94fbe8489c476797e20fcd56ece5a2~tplv-e844mpvzdi-image.image) | [![▶ 點擊播放](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/d0284c453cf1460684d12dd7a073e6bd~tplv-e844mpvzdi-compress:q75.webp)](https://p11-seeyou-cn.byteimg.com/tos-cn-i-e844mpvzdi/98e235c56bc34a85821d0b4df8433d80~tplv-e844mpvzdi-image.image) |

---

> **核心技巧：** 使用 `@imageN` 明確指定每個圖像的角色（第一幀/側面/材質/方向）。不要讓模型猜測。
