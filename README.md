# 菜單系統

串接 Google Sheets 的靜態網頁菜單，可部署於 GitHub Pages。

---

## Google Sheet 第一列欄位名稱

| 欄位 | 名稱   | 說明 |
|------|--------|------|
| A    | 名稱   | 品項名稱 |
| B    | 頁面   | 填 `菜單` 或 `備料`（決定顯示在哪一頁） |
| C    | 類別   | 例如 `義式`、`茶類`、`奶類`（同類別自動歸組） |
| D    | 材料1  | |
| E    | 材料2  | |
| F    | 材料3  | |
| G    | 材料4  | |
| H    | 材料5  | |
| I    | 材料6  | |
| J    | 材料7  | |
| K    | 步驟1  | |
| L    | 步驟2  | |
| M    | 步驟3  | |
| N    | 步驟4  | |
| O    | 步驟5  | |
| P    | 步驟6  | |
| Q    | 步驟7  | |
| R    | 步驟8  | |
| S    | 步驟9  | |
| T    | 步驟10 | |
| U    | 步驟11 | |
| V    | 步驟12 | |
| W    | 步驟13 | |
| X    | 步驟14 | |
| Y    | 步驟15 | |
| Z    | 步驟16 | |
| AA   | 步驟17 | |

---

## 設定步驟

### 1. 建立 Google Sheet

1. 建立新 Google 試算表
2. 第一列填入上方欄位名稱（A1=名稱, B1=材料1 … Y1=步驟17）
3. 從第二列開始填入菜色資料
4. 共用設定：**任何人（含連結）→ 檢視者**

### 2. 取得 Spreadsheet ID

複製網址列中的 ID，例如：

```
https://docs.google.com/spreadsheets/d/【這段就是ID】/edit
```

### 3. 填入 index.html

開啟 `index.html`，找到以下設定區，貼上你的 ID：

```js
const SPREADSHEET_ID = 'YOUR_SPREADSHEET_ID_HERE'; // ← 換成你的 ID
const SHEET_NAME     = 'Sheet1'; // 工作表名稱（預設 Sheet1）
```

### 4. 部署到 GitHub Pages

```bash
git init
git add .
git commit -m "init menu"
git remote add origin https://github.com/你的帳號/你的repo.git
git push -u origin main
```

然後進入 GitHub 專案 → **Settings → Pages → Branch: main / root → Save**

稍等幾分鐘後，即可透過 `https://你的帳號.github.io/你的repo` 存取。

---

## 功能說明

| 頁面 | 說明 |
|------|------|
| **菜單** | 顯示所有菜色卡片，點擊後跳出 Modal 顯示食材與製作步驟 |
| **備料** | 列出所有菜色的完整食材清單與步驟，適合廚房備料使用 |
