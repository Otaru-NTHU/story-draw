# 瀏覽器版 VRM 臉部追蹤

一個 HTML 檔，用 webcam 驅動你的 VRM 角色：頭轉、眨眼、張嘴、微笑、挑眉、視線。不用安裝任何東西。

- 線上版：https://otaru-nthu.github.io/story-draw/workshop/vrm/
- 原始碼：就是同一個資料夾裡的 `index.html`（整個工具只有這一個檔）

## 在自己的電腦跑

1. 下載 `index.html`（右鍵 → 另存新檔，或從 GitHub 下載）。
2. 用 **Chrome 或 Edge** 開它（直接雙擊即可，不用架伺服器）。Safari 和 Firefox 對 webcam 的限制比較多，不建議。
3. 選 .vrm → 開始追蹤 → 允許攝影機。
4. 要離線也能用的話，第一次請先連網開一次（它會從 CDN 抓 three.js、three-vrm、MediaPipe 模型，約 15 MB，之後瀏覽器會快取）。

錄影：OBS → 來源「視窗擷取」選這個瀏覽器視窗。按「綠幕」再去背，就能疊在任何畫面上。
要當成攝影機給 Discord／Meet 用：OBS 的「啟動虛擬攝影機」。

## 檔案結構（改之前先看這段）

`index.html` 分四塊，都在同一個檔裡：

| 區塊 | 在做什麼 | 想改什麼就看這裡 |
|---|---|---|
| `<style>` | 面板外觀、鏡頭預覽位置 | 顏色、面板位置、隱藏按鈕 |
| `importmap` | 指定 three.js / three-vrm 版本 | 升級版本（小心 API 變動） |
| `---------- three ----------` | 場景、燈光、相機、背景色 | 相機距離、加背景圖、燈光顏色 |
| `---------- VRM ----------` | 載入 .vrm、放下手臂、對準頭部 | 預設姿勢、載入自己的範例模型 |
| `---------- MediaPipe ----------` | 開鏡頭、載入 Face Landmarker | 改用手機後鏡頭、改解析度 |
| `---------- 對應到 VRM ----------` | **最重要**：把 52 個臉部 blendshape 對到 VRM 表情和骨骼 | 加表情、改靈敏度、改平滑度 |

MediaPipe 每一幀會給 52 個 blendshape（名字和 ARKit 一樣，例如 `jawOpen`、`eyeBlinkLeft`、`browInnerUp`、`mouthSmileLeft`、`cheekPuff`、`tongueOut`…）＋一個頭部的 4×4 矩陣。`applyFace()` 裡的 `g("名字")` 就能拿到 0–1 的值。

VRM 1.0 的標準表情：`aa ih ou ee oh`（口型）、`blink blinkLeft blinkRight`、`happy angry sad relaxed surprised`、`lookUp lookDown lookLeft lookRight`、`neutral`。VRoid 匯出的模型都有這些。用 `set("名字", 0~1)` 設定。

## 常見改法

**加一個表情**（例：鼓臉 → 用 VRM 的 `relaxed`）
```js
set("relaxed", g("cheekPuff"));
```

**嘴型更細**（分母音；VRM 有 aa/ih/ou/ee/oh）
```js
set("aa", g("jawOpen")*1.5);
set("ou", g("mouthPucker"));
set("ih", g("mouthStretchLeft")+g("mouthStretchRight"));
```

**頭不要那麼晃**：把 `lerp(..., 0.35)` 的 0.35 改小（0.15 很穩、0.6 很跟手）。

**換預設模型**：`$("sample").onclick` 那行的網址換成你的 .vrm（放在同一個資料夾就寫 `"mymodel.vrm"`，但用 file:// 開時 Chrome 不給讀本機檔，要用「選檔」或架個小伺服器：`python -m http.server`）。

**手臂追蹤**：面板有「手臂追蹤（實驗）」開關，用 Pose Landmarker 的 worldLandmarks（肩 11/12、肘 13/14、腕 15/16）算出上臂與前臂方向，再用 `Quaternion.setFromUnitVectors` 轉成骨骼旋轉（見 `applyPose()`）。限制：手要在畫面裡，肘出畫面就會回到 idle；每 2 幀跑一次省效能。想加手指：再加 Hand Landmarker，做法一樣，21 個點對到 VRM 的手指骨（`leftIndexProximal` 等）——建議丟給 Claude／Gemini：把整個 `index.html` 貼上去，說「加上 MediaPipe Hand Landmarker 驅動手指骨」。

**背景換成圖或影片**：`scene.background = new THREE.TextureLoader().load("bg.jpg")`。

## 請 AI 幫你改（示範 prompt）

> 這是一個用 MediaPipe Face Landmarker 驅動 three-vrm 的單檔網頁（貼上整個 index.html）。請幫我：①加入 `cheekPuff` → VRM `relaxed` 的對應；②加一個「鏡像」開關讓頭轉方向可以反過來；③面板加一個下拉選單可以切換攝影機。只改需要改的地方，其他保持原樣，改完給我完整檔案。

## 授權

程式碼 MIT，隨便改隨便用。
依賴：three.js（MIT）、@pixiv/three-vrm（MIT）、MediaPipe Tasks Vision（Apache 2.0）。
你的 .vrm 模型授權以模型本身的設定為準（VRoid 匯出時填的那幾格）。
