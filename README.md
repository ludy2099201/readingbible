# 讀經樂 contribution fork

> [!IMPORTANT]
> Canonical upstream 是 [`emting/readingbible`](https://github.com/emting/readingbible)。此 fork（`ludy2099201/readingbible`）只用於短期 contribution branches 與對 upstream 發 PR。

請勿從此 fork 執行 production deploy、綁定 production D1，或把此 fork 當作正式服務來源。部署、release、secret 與正式資料庫操作一律以 canonical upstream 的 `README.md` / `RUNBOOK.md` 為準。

貢獻流程：

1. 先同步 fork 的 `main` 與 upstream `main`。
2. 從最新 `main` 開小而專注的短期 branch。
3. PR 目標設為 `emting/readingbible:main`。
4. PR 合併後刪除 contribution branch；不要在 fork 累積長期分叉。
