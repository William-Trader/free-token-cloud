# 源变更审计 / 更新记录

> 自动生成自 [`data/audit-log.json`](../data/audit-log.json)，最新时间 **2027-01-02T07:48:07.757Z**。
> 每次发现、校验、去重、状态变更、剔除、目录同步都留痕；剔除只置 `status=removed` 并保留原因，不删除记录。

## 本次优化（2026-11-12，v6.0.0）

| 动作 | 结果 | 证据 |
|---|---|---|
| 建立单一数据源 | `data/sources.json`，逐源带官方出处、额度、分类、状态、时间戳 | 本文件 |
| 来源发现 | 3 个公开清单（awesome-free-llm-apis / free-llm-api-resources / freellmapi）+ 官方证据链接自动抓取 | `data/candidates.json` |
| 可用性校验 | 并发 HTTP 探测官方文档/定价 URL，401/403/405/429 视为在线 | `data/history/*.json` |
| 去重分类 | id / 名称别名 / 显式别名表三键合并；14 个 kilo-* 与 10 个 ovh-* 槽位收敛为 2 个独立源 | `data/audit-log.json` |
| 失效剔除 | GitHub Models（2026-07-30 退役）、Chutes（无免费层）置 removed 并保留墓碑 | `docs/PROVIDER-SOURCES.md` |
| 文档 | 新增 SOURCES / SOURCE-AUDIT / MAINTENANCE / BENCHMARK / CHANGELOG / CONTRIBUTING | `docs/` |
| 自动化 | GitHub Actions 每日 + systemd timer 每日；CI 跑全部测试与 schema 校验 | `.github/workflows/` |

## 事件流水（最近 60 条）

| 时间(UTC) | 类型 | 摘要 |
|---|---|---|
| 2027-01-02 07:48 | catalog-sync | provider-catalog.json 59 → 59 条 |
| 2027-01-02 07:48 | reconcile | 64 → 64 源 / 合并重复 0 / 生命周期 0 |
| 2027-01-02 07:48 | verification | 探测 59 源 / 可达 58 / 状态变更 0 |
| 2027-01-02 07:48 | discovery | 3 个清单 / 50 候选 / 12 新线索 |
| 2027-01-01 08:29 | catalog-sync | provider-catalog.json 59 → 59 条 |
| 2027-01-01 08:29 | reconcile | 64 → 64 源 / 合并重复 0 / 生命周期 0 |
| 2027-01-01 08:29 | verification | 探测 59 源 / 可达 58 / 状态变更 1 |
| 2027-01-01 08:29 | discovery | 3 个清单 / 50 候选 / 12 新线索 |
| 2026-12-31 07:58 | catalog-sync | provider-catalog.json 59 → 59 条 |
| 2026-12-31 07:58 | reconcile | 64 → 64 源 / 合并重复 0 / 生命周期 0 |
| 2026-12-31 07:58 | verification | 探测 59 源 / 可达 58 / 状态变更 1 |
| 2026-12-31 07:58 | discovery | 3 个清单 / 49 候选 / 11 新线索 |
| 2026-12-30 07:58 | catalog-sync | provider-catalog.json 59 → 59 条 |
| 2026-12-30 07:58 | reconcile | 64 → 64 源 / 合并重复 0 / 生命周期 0 |
| 2026-12-30 07:58 | verification | 探测 59 源 / 可达 57 / 状态变更 0 |
| 2026-12-30 07:58 | discovery | 3 个清单 / 46 候选 / 8 新线索 |
| 2026-12-29 08:24 | catalog-sync | provider-catalog.json 59 → 59 条 |
| 2026-12-29 08:24 | reconcile | 64 → 64 源 / 合并重复 0 / 生命周期 0 |
| 2026-12-29 08:24 | verification | 探测 59 源 / 可达 59 / 状态变更 0 |
| 2026-12-29 08:24 | discovery | 3 个清单 / 46 候选 / 8 新线索 |
| 2026-12-28 08:15 | catalog-sync | provider-catalog.json 59 → 59 条 |
| 2026-12-28 08:15 | reconcile | 64 → 64 源 / 合并重复 0 / 生命周期 0 |
| 2026-12-28 08:15 | verification | 探测 59 源 / 可达 59 / 状态变更 0 |
| 2026-12-28 08:15 | discovery | 3 个清单 / 46 候选 / 8 新线索 |
| 2026-12-27 07:19 | catalog-sync | provider-catalog.json 59 → 59 条 |
| 2026-12-27 07:19 | reconcile | 64 → 64 源 / 合并重复 0 / 生命周期 0 |
| 2026-12-27 07:19 | verification | 探测 59 源 / 可达 59 / 状态变更 1 |
| 2026-12-27 07:19 | discovery | 3 个清单 / 46 候选 / 8 新线索 |
| 2026-12-26 07:20 | catalog-sync | provider-catalog.json 59 → 59 条 |
| 2026-12-26 07:20 | reconcile | 64 → 64 源 / 合并重复 0 / 生命周期 0 |
| 2026-12-26 07:20 | verification | 探测 59 源 / 可达 58 / 状态变更 1 |
| 2026-12-26 07:20 | discovery | 3 个清单 / 46 候选 / 8 新线索 |
| 2026-12-25 07:42 | catalog-sync | provider-catalog.json 59 → 59 条 |
| 2026-12-25 07:42 | reconcile | 64 → 64 源 / 合并重复 0 / 生命周期 0 |
| 2026-12-25 07:42 | verification | 探测 59 源 / 可达 58 / 状态变更 2 |
| 2026-12-25 07:42 | discovery | 3 个清单 / 46 候选 / 8 新线索 |
| 2026-12-24 07:28 | catalog-sync | provider-catalog.json 59 → 59 条 |
| 2026-12-24 07:28 | reconcile | 64 → 64 源 / 合并重复 0 / 生命周期 0 |
| 2026-12-24 07:28 | verification | 探测 59 源 / 可达 57 / 状态变更 1 |
| 2026-12-24 07:28 | discovery | 3 个清单 / 46 候选 / 8 新线索 |
| 2026-12-23 07:18 | catalog-sync | provider-catalog.json 59 → 59 条 |
| 2026-12-23 07:18 | reconcile | 64 → 64 源 / 合并重复 0 / 生命周期 0 |
| 2026-12-23 07:18 | verification | 探测 59 源 / 可达 57 / 状态变更 0 |
| 2026-12-23 07:18 | discovery | 3 个清单 / 46 候选 / 8 新线索 |
| 2026-12-22 07:36 | catalog-sync | provider-catalog.json 59 → 59 条 |
| 2026-12-22 07:36 | reconcile | 64 → 64 源 / 合并重复 0 / 生命周期 0 |
| 2026-12-22 07:36 | verification | 探测 59 源 / 可达 58 / 状态变更 0 |
| 2026-12-22 07:36 | discovery | 3 个清单 / 46 候选 / 8 新线索 |
| 2026-12-21 07:20 | catalog-sync | provider-catalog.json 59 → 59 条 |
| 2026-12-21 07:20 | reconcile | 64 → 64 源 / 合并重复 0 / 生命周期 0 |
| 2026-12-21 07:20 | verification | 探测 59 源 / 可达 59 / 状态变更 0 |
| 2026-12-21 07:20 | discovery | 3 个清单 / 46 候选 / 8 新线索 |
| 2026-12-20 06:29 | catalog-sync | provider-catalog.json 59 → 59 条 |
| 2026-12-20 06:29 | reconcile | 64 → 64 源 / 合并重复 0 / 生命周期 0 |
| 2026-12-20 06:29 | verification | 探测 59 源 / 可达 58 / 状态变更 0 |
| 2026-12-20 06:29 | discovery | 3 个清单 / 46 候选 / 8 新线索 |
| 2026-12-19 06:21 | catalog-sync | provider-catalog.json 59 → 59 条 |
| 2026-12-19 06:21 | reconcile | 64 → 64 源 / 合并重复 0 / 生命周期 0 |
| 2026-12-19 06:21 | verification | 探测 59 源 / 可达 59 / 状态变更 0 |
| 2026-12-19 06:21 | discovery | 3 个清单 / 46 候选 / 8 新线索 |

## 人工决策记录

- **2026-10-27**：排除 GitHub Models（已退役）、Chutes（无免费层）、Hugging Face Free（额度波动）、DeepSeek（云端池主动排除）、共享网关/CAPTCHA 绕过。见 `docs/PROVIDER-SOURCES.md`。
- **2026-11-12**：约 20 条国内/国际额度来自社区汇总，统一标 `confidence=community` 与 `status=unverified`，不进路由、不承诺额度数字。
- **2026-11-12**：`confidence=official` 与 `aggregator` 的区分只影响「是否可直接启用」，不影响是否收录。
