# Web 3D with Three.js

[![Deploy to GitHub Pages](https://github.com/YuYeh/Web3D/actions/workflows/deploy.yml/badge.svg)](https://github.com/YuYeh/Web3D/actions/workflows/deploy.yml)

以 **Three.js / WebGL**、**HTML/CSS** 與 **Node.js / Socket.IO** 開發的 Web 3D 互動作品，涵蓋 3D 展間漫遊、多視角監控、物理碰撞與多人連線。

[線上展示（GitHub Pages）](https://yuyeh.github.io/Web3D/)

---

## 技術重點

* **3D 空間光影與多視角監控**：以 Three.js 建立展間場景，實作多組 `SpotLight` 陰影、關鍵影格自動擺頭監視器，以及多個獨立 `WebGLRenderer` 同步呈現四分割監控畫面。
* **鏡頭互動與物件拾取**：透過四元數（Quaternion SLERP）實作平滑運鏡，並結合 `Raycaster` 點擊畫作顯示資訊、搭配平面圖 Image Map 切換監控鏡頭。
* **感測器與碰撞偵測**：串接行動裝置陀螺儀（`deviceorientation`）控制迷宮重力方向，處理球體互撞、牆面反彈與進洞判定。
* **前後端整合與即時連線**：涵蓋 Node.js + ShellJS 呼叫 C 語言原生碰撞運算，以及 Express + Socket.IO 雙人即時同步 3D 賽車狀態。

---

## 作品列表

| 作品與連結 | 核心技術 | 操作方式 | 預覽 |
| :--- | :--- | :--- | :---: |
| [**Xmas Lights**](https://yuyeh.github.io/Web3D/ChristmasTree.html) | 多層 CSS Keyframe 飄雪視差、JS 動態 HSL 彩燈、音訊控制 | 上方按鈕切換開關燈、同步/隨機閃爍與背景音樂 | <img src="gifs/ChristmasTree.gif" width="220" alt="Xmas Lights"> |
| [**3D Gallery Layout**](https://yuyeh.github.io/Web3D/Gallery.html) | Three.js 展間建模、SpotLight / DirectionalLight 陰影、Keyframe 監視器 | 滑鼠拖曳旋轉與縮放；按鈕切換燈光、監視器與視角，滑桿調整亮度 | <img src="gifs/Gallery.gif" width="220" alt="3D Gallery Layout"> |
| [**Harry Potter 3D Gallery**](https://yuyeh.github.io/Web3D/Gallery_Ver2.0.html) | 多重 `WebGLRenderer` 四分割監控、Quaternion 平滑運鏡、Raycaster 拾取、平面圖 Image Map | 下拉選單移動鏡頭、點擊畫作看角色介紹、點地圖標記切換右側監視器 | <img src="gifs/HarryPotter.gif" width="220" alt="Harry Potter 3D Gallery"> |
| [**Tilt Labyrinth**](https://yuyeh.github.io/Web3D/TiltLabyrinth.html) | 手機陀螺儀重力投影、球體/牆面/洞口碰撞偵測 | 以手機開啟並傾斜機身，將紅球滾入綠洞、避開黑洞 | <img src="gifs/TiltLabyrinth.gif" width="220" alt="Tilt Labyrinth"> |
| [**Circle-Rect Collision**](https://www.youtube.com/watch?v=S_1UR-1uUT4)<br>[下載專案 (.zip)](https://yuyeh.github.io/Web3D/CircleRectCollisionByServer.zip) | Node.js + Express + ShellJS 呼叫 C 編譯程式（`CircleRect.exe`）回傳碰撞結果 | 調整圓形半徑滑桿、勾選音效開關，點擊 `Start/Pause` 控制模擬 | <a href="https://www.youtube.com/watch?v=S_1UR-1uUT4"><img src="https://img.youtube.com/vi/S_1UR-1uUT4/hqdefault.jpg" width="220" alt="Circle-Rect Collision"></a> |
| [**Multiplayer Racing**](https://www.youtube.com/watch?v=5jw1SlSFIKQ)<br>[下載專案 (.zip)](https://yuyeh.github.io/Web3D/RaceByServer.zip) | Express + Socket.IO 雙人狀態廣播、Three.js 載入 OBJ/MTL 3D 賽車模型 | 雙方按下 `ready` 準備，點擊 `step` 控制車輛競速 | <a href="https://www.youtube.com/watch?v=5jw1SlSFIKQ"><img src="https://img.youtube.com/vi/5jw1SlSFIKQ/hqdefault.jpg" width="220" alt="Multiplayer Racing"></a> |

---

## Roadmap

- [x] 壓縮預覽 GIF 至 5 MB 以內，改善載入速度
- [x] 重構首頁卡片版面並為各互動子頁加上返回首頁導覽
- [x] 修復 3D 畫廊 `OrbitControls.js` 失效的 CDN 連結
- [ ] 將 `Gallery.html` 的 Imgur 外連貼圖改指專案本地 `images/` 資源
- [ ] 視需求補強各子頁互動細節（如 `TiltLabyrinth` 桌面鍵盤支援與資源載入提示）

---

## 聯絡方式

* **GitHub**：[YuYeh](https://github.com/YuYeh)
* **Email**：[kevinyytsai12@gmail.com](mailto:kevinyytsai12@gmail.com)
