# 智東的雲端學習筆記：Wiki 規則（給 Claude 讀）

這個資料夾同時是 Obsidian vault 和 Quartz v4 部落格。作者是蒲智東，內容是雲端工程師養成的學習筆記。

## 目錄結構

- `raw/`：原始資料（文章、網址存檔、PDF、課堂截圖）。**唯讀**，只能讀，不能修改、刪除、改名。此資料夾不會上傳 GitHub。
- `content/`：整理後的文章，會被 Quartz 轉成網站。
  - `content/index.md`：首頁
  - `content/attachments/`：圖片與附件
- `templates/`：Obsidian 範本（`post.md` 是新文章範本）
- `quartz/`、`quartz.config.ts`、`quartz.layout.ts`：Quartz 程式，沒有要求就不要動
- `.github/workflows/deploy.yml`：自動部署到 GitHub Pages

## 寫作與整理規則

1. 文章用 Markdown，檔案放在 `content/`。
2. **檔名**用英文 kebab-case，例如 `github-actions-intro.md`（檔名會變成網址）；**標題**（frontmatter 的 `title`）用繁體中文。
3. 文章之間用 `[[雙向連結]]` 互相引用，例如 `[[github-actions-intro]]` 或 `[[github-actions-intro|GitHub Actions 入門]]`。寫新文章時，主動找出相關舊文章並連過去，也在舊文章補上連回新文章的連結。
4. 每篇文章都要有 tags，至少一個「主題」加一個「類型」。
5. 文章開頭一定要有 frontmatter（參考 `templates/post.md`）：`title`、`date`、`tags`、`draft`。
6. **新文章預設 `draft: true`**（不會發佈）。作者在 Obsidian 審查完，自己改成 `draft: false` 才會上線。AI 不要擅自把 draft 改成 false。
7. **不要改寫作者的口吻**。可以幫忙整理結構、修錯字、補連結、做摘要，但不要把內容改成另一種風格，也不要憑空新增作者沒講過的技術內容；不確定的地方用 `> [!question]` 標出來問作者。
8. 圖片放 `content/attachments/`，用 `![[檔名.png]]` 插入。

## 標籤分類

**主題**：`DevOps`、`CI/CD`、`Kubernetes`、`VMware`（含 ESXi／vCenter）、`Linux`、`網路`、`AWS`、`F1`

**類型**：`課堂筆記`、`實作教學`、`學習心得`

需要新標籤時，先問作者，確定後再回來更新這份文件。

## Git 規則

- **沒有經過作者明確同意，絕對不要 `git push`**，也不要建立 GitHub repo、改 GitHub 設定。
- 本機 `git commit` 可以做，但訊息要寫清楚做了什麼。
- 每做完一個大步驟，先停下來告訴作者做了什麼、下一步是什麼。

## 常用指令

```bash
npx quartz build --serve   # 本機預覽 http://localhost:8080
npx quartz build           # 輸出到 public/
```
