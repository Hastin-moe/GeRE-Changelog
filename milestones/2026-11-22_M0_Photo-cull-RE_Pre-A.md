# M0 · 前代主线 `Photo-cull-RE`（v1.2 – Pre-A，2026-11-10 ～ 2026-11-22）

- **上游原始仓库**：[`Hastin-moe/Photo-cull-RE`](https://github.com/Hastin-moe/Photo-cull-RE)（`PUBLIC` · 完整原始历史留档于此）
- **上游总更新日志**：[`Photo-cull-RE / CHANGELOG.md`](https://github.com/Hastin-moe/Photo-cull-RE/blob/main/CHANGELOG.md)
- **上游版本说明**：[`Photo-cull-RE / docs/RELEASE-Pre-A.md`](https://github.com/Hastin-moe/Photo-cull-RE/blob/main/docs/RELEASE-Pre-A.md)
- **上游开发记录**：[`Photo-cull-RE / docs/工作记录.md`](https://github.com/Hastin-moe/Photo-cull-RE/blob/main/docs/%E5%B7%A5%E4%BD%9C%E8%AE%B0%E5%BD%95.md)
- **下一节点**：[`M1 · Apple Silicon 异构引擎与 Pre-A-GeRE-G2`](2026-11_Week1_AppleSilicon_and_PreA_G2.md)

---

## 节点定位

`Photo-cull-RE` 是整个 **GeRE-Studio / GeRE-Film** 系列演进之前的前代主线与工作流原点（版本号自 `1.2`、`1.3`、`1.8-beta`、`1.9-beta` 迭代至阶段制 **`Pre-A`**）。自 `2026-11-24` 起，面向 Apple Silicon（后扩展至 Windows NVIDIA CUDA）的底层异构加速重构与独立光谱胶片暗房演进为 **GeRE** 家族，并延续记录于本仓库的 `M1` 及后续节点。

## 核心里程碑摘要（详见上游 [`Photo-cull-RE/CHANGELOG.md`](https://github.com/Hastin-moe/Photo-cull-RE/blob/main/CHANGELOG.md)）

1. **核心筛选与编辑双程序架构（`v1.2 – v1.8-beta`）**：
   - 本地评分（清晰度、曝光、闭眼检测）、多模型 AI 细评（Claude / ChatGPT / Grok / Gemini / DeepSeek）、XMP 星级与色标写入、RAW+JPEG 配对、整理输出与重命名；
   - 筛选与编辑拆分为双独立程序（`gui.py --app cull|edit`），引入徕卡经典中央重点 / 富士中央重点测光方案、徕卡 M 镜头暗角校准与四面体 3D LUT。
2. **`Pre-A` 预发布阶段（`2026-11-10 ～ 2026-11-22`）**：
   - **「Let's start」启动门户与审片台**：单张大图 / 胶片条 / 网格审片，键盘直连打分（`1–9 / 0 / X / F / G`）并自动同步 XMP、输出文件夹与评语文档；
   - **AI 细评统一编号与高速连拍入围**：建立 `AI<YYMMDD-HHMM>-<序号>` 编号规则、`AI评语_<批次>.md/.csv` 报表及长连拍每组入围 3–5 张机制；
   - **胶片模块解耦起点**：`1.8-beta` 内置胶片页签转为独立插件机制（`1.0-beta`），为后续 `GeRE-Film` 独立发展埋下伏笔；
   - **灰度发布与五语文档规范**：确立 `Grey-test` 成品归档、PBKDF2-SHA256 共用激活码、`检查环境.command` 只读诊断脚本以及五语（简 / 繁 / En / 日 / 한）独立 README 规范。
