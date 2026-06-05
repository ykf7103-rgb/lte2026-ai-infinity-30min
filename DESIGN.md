---
title: LTE 2026 AI INFINITY HTML 簡報設計規格
date: 2026-06-05
type: 設計規格
tags: [LTE2026, HTML簡報, 設計]
source: lwwf-html-slide-builder skill
---

# 設計規格

## 模式

- Deck mode：`briefing`
- 對象：LTE 2026 外界教育同工、學校管理層、教師、教育科技參與者
- 節奏：24 頁，30 分鐘，平均每頁 45-90 秒
- 語言：繁體中文書面語；保留 `AI INFINITY`、`PBL`、`NotebookLM`、`AI in Education` 等必要英文詞

## 視覺

- 主色：深藍、青綠、琥珀、玫紅、綠色，用於區分課程、學生、教師、展示與風險。
- 背景：淺色、低干擾，避免一整套單色調。
- 圖片：使用本機來源圖片，所有展示圖片複製至 `assets/images/`。
- 文字：標題短句、講稿放在 `SCRIPT.md`，避免投影片文字過密。
- 版面：16:9，桌面優先；手機寬度改為單欄。

## 互動與動畫

- 支援左右鍵、空白鍵、Enter、上一頁、下一頁、重新開始。
- 每頁有進度列與頁碼。
- 逐步 reveal 用於重點清單和流程。
- counter 動畫用於頁 6、16。
- flip card 用於頁 12。
- `prefers-reduced-motion` 已處理，減少動態使用者可安全播放。

## PDF

- `@media print` 會顯示所有頁面，隱藏控制列與進度列。
- PDF 備用版以 `exports/final-pages.pdf` 輸出；HTML 為正式動畫版。

## 注意事項

- 不使用外部字體或外部 CDN，確保離線播放。
- 不使用付費新圖像生成。
- 不顯示學生姓名、班別或可識別敏感資料。
- 若之後加入 NotebookLM 原始筆記，應更新 `SOURCES.md` 與對應頁講稿。

