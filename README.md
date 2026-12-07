# 跨境业务开源工具箱 · Offline Operations Toolkit

这里收录面向跨境电商、仓库和财务团队的离线小工具。每个项目都可独立运行，README 里有虚构样例，无需上传业务文件。

Small offline tools for marketplace operations, warehouse reconciliation, and document checks. Each repository includes a fictional example you can run locally.

| 场景 / Task | 工具 / Tool | 用途 / What it does |
| --- | --- | --- |
| 资金对账 · Payouts | [`statement-normalize`](https://github.com/s1166921-png/statement-normalize) | 先统一流水日期和金额格式，保留源行号。<br>Normalize statement CSVs before matching. |
| 资金对账 · Payouts | [`payout-reconcile`](https://github.com/s1166921-png/payout-reconcile) | 核对 Amazon 结算与收款流水，把证据不足的交易留待复核。<br>Match Amazon settlements to receipts, with uncertain candidates flagged. |
| 仓库收货 · Warehouse | [`fba-removal-reconcile`](https://github.com/s1166921-png/fba-removal-reconcile) | 逐商品核对 FBA 移除件；箱内总数一致也能发现错货。<br>Catch item-level differences even when parcel totals agree. |
| 做账准备 · Bookkeeping | [`pdf-page-preflight`](https://github.com/s1166921-png/pdf-page-preflight) | 逐页筛出需要 OCR 或人工复核的 PDF 页面。<br>Flag PDF pages that may need OCR or manual review. |
| 做账准备 · Bookkeeping | [`xlsx-import-preflight`](https://github.com/s1166921-png/xlsx-import-preflight) | 核对最终 Excel 里保存的金额，发现错误的零值或空公式缓存。<br>Check saved XLSX amounts against independent expectations. |
| 做账准备 · Bookkeeping | [`voucher-preflight`](https://github.com/s1166921-png/voucher-preflight) | 在导入前检查 CSV 凭证的借贷平衡、重复来源和币种。<br>Check journal balance, duplicate source rows, and currency before import. |
| 文案复核 · Editorial | [`zh-claim-lint`](https://github.com/s1166921-png/zh-claim-lint) | 发稿前对照原文，找出缺乏来源支持的日期、金额、百分比和公告编号。<br>Flag dates, amounts, percentages, and notice IDs absent from the source. |

**第一次试用？** 从 [FBA 仓库核对样例](https://github.com/s1166921-png/fba-removal-reconcile#试用--quick-start) 开始：两份记录都是 10 件，报告仍能定位商品 A 少 2 件、商品 B 多 2 件。想反馈问题，请用虚构数据复现，不要附原始业务文件。

**Start here:** [Run the FBA demo](https://github.com/s1166921-png/fba-removal-reconcile#试用--quick-start) to see why matching parcel totals can hide item-level discrepancies. Use fictional data when opening an issue.

## PDF 金额归行迷你评测 · PDF Row Grounding Mini-Benchmark

两行金额对调后，页面金额清单和合计都不变，账却错了。用 4 份虚构 PDF（6 页、13 条标注）检查金额、正负号、币种和对应的账单行，而不只看数字是否出现。

Swapping two amounts can leave the page's numbers and total unchanged. Test whether your parser assigns each signed amount to the correct row, currency, statement, and source page. This is a small regression check, not a production accuracy benchmark.

[下载虚构 PDF 和标注 · Download dataset](https://huggingface.co/datasets/yzc666/pdf-row-grounding-mini-benchmark) · [运行评测 · Run locally](https://github.com/s1166921-png/pdf-page-preflight/tree/main/benchmarks/pdf-row-grounding)
