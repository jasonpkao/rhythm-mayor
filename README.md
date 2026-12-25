# 節奏市長｜Rhythm Mayor

以虛構選舉故事包裝的單鍵節奏教學遊戲，讓玩家從聽見穩定拍，逐步練習重拍、反拍與半拍。角色與故事不對應真實人物或政黨。

## 目前狀態

第一章 PoC，原生 JavaScript ES modules 與 Web Audio API，沒有外部前端依賴。依 [CLAUDE.md](CLAUDE.md) 所載，第一章包含教學譜面、逐步撤除的提示、70／85／100% 練習速度、延遲校正與結算診斷。後續切分、三連音與 Flow 是課程方向，不能視為已完成。

本次於 2026-12-25 核對 repository 文件與檔案結構，未試玩、未重新驗證音訊延遲或公開部署。

## 本機啟動

ES modules 與 `fetch` 譜面不能直接用 `file://` 開啟。從專案根目錄執行：

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

瀏覽器開啟 http://127.0.0.1:8000/；按 Ctrl+C 停止。

## 檔案入口

| 位置 | 用途 |
|---|---|
| [index.html](index.html)、[style.css](style.css) | 畫面結構與樣式 |
| [js/](js/) | 音訊、排程、判定、畫面與遊戲流程 |
| [charts/chapter1.json](charts/chapter1.json) | 第一章 BPM、拍型、提示與台詞 |
| [CLAUDE.md](CLAUDE.md) | 設計定位、技術原則、既有狀態與後續方向 |

改譜面後重新整理頁面。節拍時間沿用 audioContext 時鐘與既有排程／校正方式；改判定或數值要先試玩，再更新文件。

## 交接與驗證

本 repo 是此遊戲的版本來源。開工先讀本 README、CLAUDE.md 及相關 Issue／PR；目前沒有獨立 HANDOFF，不另外建立競爭的狀態來源。

具體任務以 Issue 記錄目標、負責人、驗收與下一步；PR 交代差異、試玩環境與結果。驗證範圍包含載入譜面、輸入判定、速度切換、校正、暫停／恢復、重玩與結算。尚未測試的裝置與音訊條件要明說，文件更新不代表公開網站已部署。
