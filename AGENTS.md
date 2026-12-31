# 飛越梧棲老街・3-2 家鄉老街 × 4-3 現代的節日探索島 - AGENTS.md

## 專案資訊
- 專案名稱：飛越梧棲老街・3-2 家鄉老街 × 4-3 現代的節日探索島
- 專案用途：國小四年級社會（3-2《家鄉的老街》× 4-3《現代的節日》）沉浸式 3D 地形探索網頁（單檔純前端 `index.html`，零後端、零個資、Chromebook 與手機友善）
- 主要工作目錄：`g:\我的雲端硬碟\Antigravity 技能包\現在要安裝-地形骨架技能\4-3節慶地形骨架`
- 公開 GitHub Repo：`https://github.com/asc103138/wuqi-4-3-terrain-island`
- GitHub Pages 網址：`https://asc103138.github.io/wuqi-4-3-terrain-island/`
- 本機 Git 部署暫存目錄：`C:\Users\ccps\AppData\Local\Temp\wuqi-4-3-deploy`（避免在 Google Drive 內產生 `.git` 衝突）

## 目錄結構
- `index.html`：完整單檔 Three.js 互動式 3D 探索網頁（含真實 OSM/GMAP 路網、水系、地標、3-2 梧棲老街、4-3 五大節日區、18 位 NPC、39 輛循環車流、40 位無對話漫步路人、高架橋與陸橋、動態海浪與流動排水溝、手機版收合選單）
- `rdq/`：各階段 RDQ 需求規格卡
- `內容資料.json`、`wuqi_data.json`：早期內容與地理資料備份

## 工作與安全規則
- 回應使用繁體中文（台灣）。
- 開工時讀 `AGENTS.md`、`handoff.md` 與檢查 Git 狀態（`C:\Users\ccps\AppData\Local\Temp\wuqi-4-3-deploy`）。
- 開發或整理中途敲定決策或解坑時，立即在 `handoff.md` 記錄；踩坑或被糾正時，提煉為 `[xN]` Lesson 行為教訓。
- 收工時掃描敏感資料（絕不 commit API Key、Token、密碼、學生真名），精準 `git add` 後 commit 與 push。
- **物理與道路對齊守則**：所有建築、學校、NPC、車輛、橋墩、灌木皆必須對齊 `WUQI_ENV_DATA.roads` 與 `WUQI_ENV_DATA.waterways` 真實座標，並通過自動 Node 物理檢核（0 越界、0 違規）後才部署。
- **全域教材審查規範**：凡涉及生成考卷、學習單、教學簡報或教材，須符合國小四上社會課綱與真實在地內容；簡答題答案控制在 5 字以內；行動卡僅存本機匯出 PNG，不上傳任何伺服器。
- **瀏覽器實測規範**：實測驗收一律優先使用 `ego-browser`（ego lite）。
