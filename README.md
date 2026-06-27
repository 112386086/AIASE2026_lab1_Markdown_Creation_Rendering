[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/tniubn-f)
# HW1-Markdown-Creation-and-Rendering-Practice-Template
*This is a course project for AIASE2026 at NCKU. Please do not use this code for academic misconduct.*
## 1. 專案簡介
本專案將一篇 IEEE 頂尖期刊論文（Deep Learning for B5G Open Radio Access Network）的核心學術貢獻，轉化為結構嚴謹、適合研究生學習的教學投影片。
- **內容摘要**：涵蓋 B5G/6G RAN 架構演進、O-RAN 核心理念、深度學習在資源/移動性/頻譜管理的應用，以及 MLOps 的自動化部署挑戰。
- **選用渲染工具**：**Marp (Marp CLI)**。
- **選用理由**：Marp 完美解耦了學術簡報的內容撰寫與視覺渲染。透過純文字的 Markdown 即可精確控制投影片分頁與排版，特別適合包含大量條列式重點、程式碼與架構圖的學術論文簡報，且極易整合至 CI/CD 自動化流程中。

## 2. 環境需求
為確保渲染流程可完全重現，請在以下環境執行：
- **作業系統**：Linux (Ubuntu 20.04/22.04) 或 macOS / Windows
- **Runtime**：Node.js (建議版本 v18.x 或以上)
- **系統層套件**：若需輸出 PDF，系統需預裝 Google Chrome、Chromium 或 Edge 瀏覽器（Marp CLI 依賴其核心進行 PDF 轉換）。

## 3. 安裝步驟
本專案使用 Node.js 生態系的 `npx` 工具來執行 Marp CLI，無需全域安裝，只需確保系統已安裝 Node.js 即可。

若在乾淨的 Linux (Ubuntu) 環境中，可使用以下指令安裝 Node.js 與 Chromium（用於 PDF 渲染）：

```bash
# 更新套件清單並安裝 Node.js 與 npm
sudo apt-get update
sudo apt-get install -y nodejs npm

# 安裝 Chromium 瀏覽器 (PDF 渲染引擎所需)
sudo apt-get install -y chromium-browser
```

## 4. 執行渲染
請在專案根目錄下（即 `content.md` 所在目錄）執行以下指令。我們將同時渲染 HTML 與 PDF 兩種格式，並統一輸出至 `output/` 資料夾中。

```bash
# 建立 output 資料夾 (若不存在)
mkdir -p output

# 1. 渲染為 HTML 簡報 (速度快，不依賴瀏覽器引擎)
npx @marp-team/marp-cli content.md -o output/output.html

# 2. 渲染為 PDF 簡報 (適合學術報告繳交)
# 加上 --allow-local-files 確保本地圖片能正確載入
npx @marp-team/marp-cli content.md --pdf -o output/output.pdf --allow-local-files
```

## 5. 預期輸出
執行完畢後，`output/` 資料夾內將生成以下檔案：
- `output/output.html`：可直接用任何瀏覽器開啟，具備完整播放與翻頁動畫的網頁版簡報。
- `output/output.pdf`：靜態的 PDF 簡報檔，適合列印或上傳至學術會議系統。

*(註：簡報採用了 Marp 的 `uncover` 主題，背景為純白，字體排版符合學術研討會之專業標準。)*

## 6. 參考資料
-[Marp 官方網站](https://marp.app/)
- [Marp CLI GitHub Repository](https://github.com/marp-team/marp-cli)
-[IEEE OJCOMS: Deep Learning for B5G Open Radio Access Network](https://ieeexplore.ieee.org/document/9695246)
```
