# Research Paper Scan v0.2.0

轻量科研文献检索、查重、增量更新与简报 Skill（原 Research Radar）。适用于任意科研主题，不需部署服务器或微信/邮箱推送。Python 3.10+，仅使用标准库；联网检索需要网络。AI解读由运行 Skill 的 Agent 提供，会使用宿主模型额度。

## 三种日常用法

| 场景 | 直接对 Agent 说 |
|---|---|
| 首次检索 | 使用 Research Paper Scan，检索 organoid 领域 2026-11-01 至 2026-11-07 的文章并输出。先推荐检索词。 |
| 增量更新 | 更新 organoid 至 2026-11-14。 |
| 合并汇总 | 汇总 organoid 2026-11-01 至 2026-11-14 的文献。 |

首次确认检索词和保存项目配置；后续同领域不再重复确认，默认只输出新增/更新的简报。如需累计报告，明确说“汇总”。也可替换成任何研究主题，例如器官芯片、AIVC、胃癌腹膜转移。

## 安装
解压并保留整个 `research-paper-scan/` 目录。支持目录式 Skill 的平台将此目录放进对应 Skill 目录，例如 Codex 项目的 `.agents/skills/research-paper-scan/`；其他平台可上传 ZIP，要求 Agent 阅读 `SKILL.md` 并执行脚本。没有实际验证 WorkBuddy、豆包、Kimi 的持久安装；ChatGPT 当前会话可执行脚本，不等于账号级永久安装。首次运行 `python -m unittest discover -s tests -v`。Windows 上也可用 `py` 代替 `python`。

## 命令示例（在 Skill 根目录执行）

```sh
# 首次先预览并编辑 config/topics.json；按领域保存独立配置
python scripts/radar.py terms
# 示例：将确认后的配置另存为 data/organoid.json（只含 organoid 领域）
python scripts/radar.py --db data/organoid.sqlite --config data/organoid.json search --start 2026-11-01 --end 2026-11-07 --confirm
python scripts/radar.py --db data/organoid.sqlite --config data/organoid.json stats
python scripts/radar.py --db data/organoid.sqlite --config data/organoid.json pending --out data/pending.json --limit 30
# Agent 依 SKILL.md 生成 data/analysis.json 后执行
python scripts/radar.py --db data/organoid.sqlite --config data/organoid.json apply data/analysis.json
python scripts/radar.py --db data/organoid.sqlite --config data/organoid.json report --start 2026-11-01 --end 2026-11-07 --out reports/week1
# 第二周：先记下 stats 的 last_run_id，再执行联网检索及 pending/apply
python scripts/radar.py --db data/organoid.sqlite --config data/organoid.json search --start 2026-11-08 --end 2026-11-14 --confirm
# 假设首周最后一次运行编号为 4、次周结束为 8；实际值必须使用 stats 返回值
python scripts/radar.py --db data/organoid.sqlite --config data/organoid.json report --start 2026-11-08 --end 2026-11-14 --since-run 4 --until-run 8 --out reports/week2
# 合并报告，不需重新联网
python scripts/radar.py --db data/organoid.sqlite --config data/organoid.json report --start 2026-11-01 --end 2026-11-14 --out reports/combined
```

每次新增检索完成后先处理 pending，再生成报告；没有完成 AI 解读的记录明确标记待解读。`--since-run`、`--until-run` 是增量成员范围，使用当前存储版本而非历史快照。建议保留原报告和备份数据库以复查历史。

## 输出文件

- `week2.md`、`week2.html`、`week2.csv`：统一顺序、连续编号，增量简报不展开摘要全文。HTML 离线打开并可打印为 PDF。
- `week2_audit.md`、`week2_audit.html`、`week2_audit.json`：独立检索审计、覆盖限制、运行记录和编号映射。正文仅留链接与必要范围提示。
- `data/organoid.sqlite` 与 `data/organoid.json`：下次更新必须保留并复用，注意备份。数据库 ID 永远独立于报告序号。

## 数据源及边界

核心 API：PubMed、Europe PMC、bioRxiv、medRxiv。Google Scholar 通过合法 Alerts 或题录导入补充，不抓取受限结果。示例初始配置包含类器官、器官芯片与 AIVC，尚未确认；首次根据主题编辑。可配置 `NCBI_EMAIL`，可选 `NCBI_API_KEY` 环境变量；不要提交密钥。历史建库建议按月执行，失败返回退出码 2 并保留已取得的结果与审计。`--mode indexed --sources pubmed europepmc` 补延迟收录。跨源重复与预印本关联均保留底层记录；题录来源可能有时间精度差异，DOI 元数据链接不等于实时可达验证。

导入合法题录：JSON 数组或 CSV，字段 `source,source_id,title,doi,pmid,pmcid,date,journal,first_author,status,abstract,url,version,published_doi`，至少 title+source，日期 YYYY-MM-DD/YYYY-MM，未知留空，`status` 为 preprint/published 或留空。

```sh
python scripts/radar.py --db data/organoid.sqlite --config data/organoid.json import data/records.json --label scholar-alerts --start 2026-11-01 --end 2026-11-07
```

部分检索、样本或网页导入时为 `report` 提供 `--coverage-note '实际覆盖限制'`。不得将样本当全量底库。默认不自动下载 PDF，不自动发邮件或微信。摘要版权及公开分发须符合来源许可。

## 测试及升级

`python -m unittest discover -s tests -v`；详见 `docs/VALIDATION.md`。从 Research Radar v0.1 升级时保留旧 SQLite 和已确认配置、先备份；不需要迁移表结构。报告 CSV 列从旧版 `id` 改为 `number` + `paper_id`，下游按需调整。审计不再内嵌正文。旧版生成报告不会自动变化，使用新版脚本重新导出。
