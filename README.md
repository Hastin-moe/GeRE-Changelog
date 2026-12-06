# GeRE-Changelog（GeRE 生态公开里程碑更新日志）

**简体中文** · [繁體中文](README.zh-TW.md) · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

本仓库是 **GeRE-Studio（macOS Apple Silicon + Windows NVIDIA CUDA）** 与独立光谱胶片暗房 **GeRE-Film** 全家族项目的**公开里程碑更新日志与节点编年史中心**。只记录每个工程节点的核心变更、架构演进、实测性能数据与审计复盘结果，不包含源码或二进制安装包。

---

## 快速查阅

- **全生态总变更日志**：[**`CHANGELOG.md`**](CHANGELOG.md)（按日期倒序完整记录）
- **前代主线历史日志（`v1.2 – Pre-A`）**：[**`Photo-cull-RE / CHANGELOG.md`**](https://github.com/Hastin-moe/Photo-cull-RE/blob/main/CHANGELOG.md)（[`Hastin-moe/Photo-cull-RE`](https://github.com/Hastin-moe/Photo-cull-RE)）
- **仓库说明**：[`仓库说明.md`](仓库说明.md)

### 分节点里程碑档案（`milestones/`）

| 节点日期 | 里程碑代号 | 核心主题 | 详情档案 |
| :---: | :--- | :--- | :--- |
| **`2026-12-07`** | `M4 · Family & Film 2.0` | GitHub 全家族统一重构命名（`GeRE-Studio` / `GeRE-Film`）、独立 `GeRE-Film 2.0-alpha` 10× 脱离自启动架构（`200.8×` 冷启提速）与全仓五语文档体系 | [查看节点日志](milestones/2026-12-07_GeRE_Family_Unification_and_GeRE_Film_2.0.md) |
| **`2026-12-06`** | `M3 · Win W1.1 & Classic Film` | 9 组 GeRE 精确对齐融合 NVRTC CUDA 导出核、960px 并发 CUDA YuNet、Classic 13 种真实胶片画幅、4 条均分看片台与三轮审计复盘 | [查看节点日志](milestones/2026-12-06_Win_W1.1_FusedCUDA_and_Classic_Film.md) |
| **`2026-12-02`** | `M2 · Win W1 Foundation` | Windows 11 + NVIDIA CUDA 独立移植底座、`win_host_compat` 大小核调度、Edge WebView2 桌面宿主与 Film CUDA 初版移植 | [查看节点日志](milestones/2026-12-02_Win_W1_Foundation_and_CUDA_Film.md) |
| **`2026-11-24 ～ 11-29`** | `M1 · Apple Silicon & Pre-A G2` | Apple Silicon 异构引擎（`S0–S3`）、WebGL2 `RGBA16F` 暗房、纯银盐无彩噪胶片管线、五语国际化、`DCIM` 零写入与双 App `Pre-A-GeRE-G2` 发布 | [查看节点日志](milestones/2026-11_Week1_AppleSilicon_and_PreA_G2.md) |
| **`2026-11-10 ～ 11-22`** | `M0 · Photo-cull-RE (Pre-A)` | 前代主线原点（`v1.2 – Pre-A`）：审片台、AI 统一编号、连拍入围、胶片插件解耦与五语文档规范 | [摘要](milestones/2026-11-22_M0_Photo-cull-RE_Pre-A.md) · [上游日志](https://github.com/Hastin-moe/Photo-cull-RE/blob/main/CHANGELOG.md) |

---

## GeRE-Studio 家族仓库总览

| 仓库 | 定位 | 可见性 | 许可协议 |
| :--- | :--- | :---: | :---: |
| **[`Hastin-moe/GeRE-Changelog`](https://github.com/Hastin-moe/GeRE-Changelog)** *(本仓)* | **全生态公开里程碑更新日志与节点编年史** | Public | 文档公开 |
| [`Hastin-moe/GeRE-Studio`](https://github.com/Hastin-moe/GeRE-Studio) | 跨平台（macOS + Windows）统一产品文档与发布总枢纽 | Public | 专有许可 |
| [`Hastin-moe/GeRE-Studio-Core`](https://github.com/Hastin-moe/GeRE-Studio-Core) | 主程序统一跨平台私有核心源码仓 | Private | 专有许可 |
| [`Hastin-moe/GeRE-Studio-Win`](https://github.com/Hastin-moe/GeRE-Studio-Win) | Windows 11 + NVIDIA CUDA 专项文档与多机身基准仓 | Public | 专有许可 |
| [`Hastin-moe/GeRE-Studio-Win-Core`](https://github.com/Hastin-moe/GeRE-Studio-Win-Core) | Windows 过渡期私有源码仓（逐步并入 `GeRE-Studio-Core`） | Private | 专有许可 |
| [`Hastin-moe/GeRE-Film`](https://github.com/Hastin-moe/GeRE-Film) | 独立自启动物理光谱胶片暗房工作站（Modern + Classic + 4 条看片台） | Private | **GPL-3.0-or-later** |
| [`Hastin-moe/GeRE-Film-Legacy`](https://github.com/Hastin-moe/GeRE-Film-Legacy) | 早期插件版公开 GPLv3 历史归档仓（`1.0-beta-GeRE`） | Public | **GPL-3.0-or-later** |
| [`Hastin-moe/Photo-cull-RE`](https://github.com/Hastin-moe/Photo-cull-RE) | 前代主线公开文档与 `v1.2 – Pre-A` 历史更新日志仓 | Public | 开源 / 文档公开 |

> 致敬：整体摄影工作流与产品设计致敬 [`Hastin-moe/Photo-cull-RE`](https://github.com/Hastin-moe/Photo-cull-RE)；光谱胶片模拟由 Andrea Volpato 开发的 [`spektrafilm`](https://github.com/andreavolpato/spektrafilm) 驱动。
