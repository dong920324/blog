---
title: GitHub Actions 入門：把部署交給自動化
date: 2026-12-14
tags:
  - DevOps
  - 課堂筆記
draft: false
---

GitHub Actions 是 GitHub 內建的自動化服務：只要 repo 發生某件事（例如 `git push`），它就會自動照著設定檔執行一連串工作。

- 設定檔是 YAML，放在 `.github/workflows/`
- `on:` 決定什麼時候觸發，例如 push 到 main
- `jobs:` 裡面是要做的事，每個 job 會在一台乾淨的虛擬機上跑
- 常見流程：下載程式碼 → 安裝套件 → 建置／測試 → 部署

這就是 CI/CD 的實作：文章或程式碼 push 上去，建置和上線全部自動完成。這個部落格就是用它把 Obsidian 筆記轉成網頁，再發佈到 GitHub Pages。

想先了解整體概念，可以看 [[cicd-pipeline|CI/CD 是什麼]]。

回到 [[index|首頁]] 看更多文章。
