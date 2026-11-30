# review/ 说明

分析产物和一次性工具。这里的脚本都不改 `all_entries.json`，只生成报告（`apply_notes.py` 例外，它负责把笔记写进数据，需要在仓库根目录运行）。

## 报告

| 文件 | 内容 |
|---|---|
| `严重问题.md` | 11 条 Ren'Py 标签问题（丢 `{tip}`、多 `{tip}`、多 `{nw}`），需要人工确认，尚未处理 |
| `notes_vs_en.md` | 汉化笔记 1–5 的条目 × 英文原文对照，用于检查改法有没有偏离原文 |
| `my_changes.md` | 会话内改过的条目（英文 / 旧译 / 新译） |

## 工具

| 文件 | 内容 |
|---|---|
| `apply_notes.py` | 把「现译 → 应为」格式的笔记批量写进 `all_entries.json` |
| `make_headers.py` | 生成中文菜单标题图，需要 Pillow |
| `make_tagged_strings.py` | 生成 `zz_tagged_strings.rpy` 补充表 |
| `rpa_all/` | 从 `scripts.rpa` 解包的游戏脚本，改界面或查原逻辑时参考 |
| `headers/` | 从 `gui.rpa` 解包的原始英文标题图 |

根目录另有两个审计脚本：

| 文件 | 内容 |
|---|---|
| `audit_zh.py` | 术语 / 标点 / 标签 / 长度规则扫描 |
| `detect_misalign.py` | 串行检测（重复译文、长度比、人名锚点、标签） |

```bat
python audit_zh.py --md review/audit.md
python detect_misalign.py --out review/misalign.md
```
