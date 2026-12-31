# Cavis Indie Studio

Small stories, lasting echoes.
微小的故事，悠長的迴響。

我們做的遊戲都放在這裡，打開瀏覽器就能玩：https://cavisindiestudio.github.io/

| 遊戲 | 網址 |
|---|---|
| ZOOM | https://cavisindiestudio.github.io/zoom/ |
| 小吃部營業中 | https://cavisindiestudio.github.io/xiaochibu/ |

## 資料夾

- `index.html`、`img/`：工作室首頁。一棟公寓，一款遊戲開一層樓
- `zoom/`：《ZOOM》，用到的開源元件授權在 `zoom/THIRD_PARTY_NOTICES.txt`
- `xiaochibu/`：《小吃部營業中》
- `lib/`：遊戲共用的程式庫
- `404.html`：網址打錯時看到的頁面

## 加一款新遊戲

1. 開一個英文名字的資料夾，把遊戲放進去，開頭的檔案叫 `index.html`。
2. 打開最外面的 `index.html`，複製一段 `<article class="floor shop">`，換掉資料夾、名字、圖片和介紹。

## 用到的素材

- 3D：[three.js](https://threejs.org/) 0.160.0，MIT 授權，內容在 `lib/three-LICENSE.txt`
- 音效：Freesound 上的 CC0 錄音，加上程式合成的聲音
- 字型：Google Fonts 的 Noto Serif TC、Noto Sans TC、LXGW WenKai TC、Huninn、Fraunces，都是 SIL Open Font License
