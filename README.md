# LEAF 持仓榜 · LEAF Holder Dashboard

LEAF 代币持仓排行榜与活动面板：按地址统计持仓、质押状态与最近活动，
数据来自 CRC-20 索引器 [crc20.org](https://crc20.org)，由脚本定时快照后
发布为静态页面。

A holder leaderboard and activity dashboard for the LEAF token. Balances,
staking status and recent activity are computed from the CRC-20 indexer
(crc20.org), snapshotted on a schedule, and published as a static page.

## Live / 在线查看

- **Dashboard:** https://fromwo.github.io/leaf-holder-data/

## How it works / 工作方式

- `scripts/snapshot_updater.py` 拉取 crc20.org 的 LEAF 全部操作历史
  （mint / transfer / swap / liquidity），逐地址核算余额与排名。
- GitHub Actions（`.github/workflows/snapshot.yml`）每 15 分钟运行一次
  快照脚本，把结果提交回本仓库。
- `holders.json` 是前端读取的持仓数据；`index.html` 是单文件静态页面，
  无框架、无构建步骤，GitHub Pages 直接托管。
- `scripts/` 下其余 JSON 是快照过程的中间数据（账本、交易与活动历史、
  质押状态等）。

## Run locally / 本地运行

```sh
python3 scripts/snapshot_updater.py   # refresh snapshot data
# then open index.html in a browser
```

Python 3.11+, standard library only.

## Disclaimer / 声明

社区数据面板，数据来自第三方索引器，仅供参考，不构成投资建议。
Community dashboard; data comes from a third-party indexer and is provided
for reference only, not financial advice.
