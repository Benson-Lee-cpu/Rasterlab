# RasterLab — 向量字元與半色調實驗室

**向量字元堆疊 × CMYK 半色調網屏工作站**

單頁瀏覽器影像實驗工具：上傳一張圖片，即時轉換成多層堆疊的 ASCII 立體字元藝術，或模擬印刷的半色調網點（含 CMYK 四色分色網屏）。

**Live demo:** https://benson-lee-cpu.github.io/Rasterlab/

<!-- TODO: add a screenshot or short GIF of the live demo here -->

## 功能

- 拖曳或點擊上傳圖片（PNG / JPG / WebP），或使用內建「光影雙球」「立體環面」示範圖
- **ASCII 立體字元模式**：字元梯度集、冷暖雙色對比、3D 擠出／視差浮雕／雙層疊印堆疊（2–8 層）、Bloom、CRT 掃描線、Glitch、Ordered Dither 等質感濾鏡
- **半色調網點模式**：圓點／橢圓／方形／菱形／線條／十字星芒／自訂 SVG 圖元、CMYK 四色分色（C:15° M:75° Y:0° K:45° 抗摩爾紋）、單色油墨、雙色調、套版錯位與紙張顆粒
- 一鍵風格預設：3D 堆疊浮雕、賽博霓虹、復古 CRT、CMYK 彩印海報、復古報紙、孔版印刷 Riso 等
- 比對原圖（拖曳分割線）、放大鏡（2×/3×/5×）、裁切比例（1:1、4:5、3:4、9:16、16:9、3:2）
- 匯出 PNG（1×／2×／Full HD／2K／4K／5K／8K）、SVG 向量檔、複製純文字 ASCII、去背透明 PNG
- 響應式與觸控支援：雙指捏合縮放、雙擊放大、系統分享選單匯出

## 技術

- 單一 `index.html`，原生 HTML / CSS / JavaScript，無外部函式庫或 CDN
- Canvas 2D 影像取樣與 ASCII 繪製；程式產生 SVG 渲染半色調網點
- 示範圖以程式生成（Canvas 漸層雙球、逐像素光照環面）

## 本機執行

直接用瀏覽器開啟 `index.html` 即可，不需安裝或建置。
