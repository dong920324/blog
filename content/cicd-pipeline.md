---
title: CI/CD 是什麼：把程式碼變成能上線的產品
date: 2026-12-14
tags:
  - DevOps
  - CI/CD
  - 課堂筆記
draft: false
---

DevOps 的核心是**標準交付**：不管誰寫的程式，都用同一套流程打包、測試、上線，讓交付像工廠產線一樣穩定。CI/CD 就是這條產線。

## 一條產線的六個步驟

1. **開發環境一致**：大家用同樣的環境寫程式，避免「我電腦上明明可以跑」。例如 GitHub Codespaces。
2. **寫程式碼**
3. **放到共享儲存區**：用 Git 把程式碼推到 GitHub 或 GitLab，多人可以一起協作。
4. **封裝 + 測試（CI）**：自動建置並跑測試，通過了才產出標準的執行檔或 Docker image。工具有 GitHub Actions、CircleCI、Jenkins。
5. **放到儲存區（Registry）**：把做好的成品存起來，例如 Docker Hub。
6. **安裝到電腦上（CD）**：自動部署到伺服器，例如用 Ansible。

```mermaid
flowchart LR
  A[一致的開發環境] --> B[程式碼] --> C[GitHub] --> D[封裝 + 測試] --> E[Registry] --> F[部署上線]
```

## CI 和 CD 差在哪

- **CI（持續整合）**：每次推程式碼就自動建置、自動測試，早點發現錯誤。
- **CD（持續部署）**：測試通過的成品自動送上線，不用人手動複製檔案。

## 測試的種類

- **單元測試**：測一個小功能，例如一個函式。
- **整合測試**：測好幾個元件接在一起時能不能正常運作。
- **E2E 測試**：模擬真的使用者，從頭到尾走一遍。

## Registry 是什麼

Registry 是存放「做好的執行檔」的倉庫。以 Docker 來說層級是：

- **Registry**：整個倉庫，例如 Docker Hub
- **Repository**：某一個專案的 image，例如 `nginx`
- **Tag**：版本，例如 `nginx:1.27`

## 老師的比喻：農業價值鏈

老師用農產品從田裡到餐桌的過程比喻資料和程式：原料要經過整理、加工、包裝，才會變成市場上的產品。程式碼也一樣，要經過 CI/CD 這條產線，才能變成使用者手上的服務。

## 我自己的實作

這個部落格就是一條小小的 CI/CD：我在 Obsidian 寫完文章 push 到 GitHub，[[github-actions-intro|GitHub Actions]] 就會自動建置網站並發佈到 GitHub Pages。

回到 [[index|首頁]] 看更多文章。