# GeRE 生态全节点总更新日志（Master CHANGELOG）

**简体中文** · [繁體中文](README.zh-TW.md) · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

本文件按时间倒序汇总 **GeRE-Studio（macOS + Windows）** 与 **GeRE-Film（独立光谱胶片暗房）** 每一个重要工程节点的变更内容、实测验证指标与关联仓库。

> **前代主线更新日志（`2026-11-22` 及更早，`v1.2 – Pre-A`）**：请直接查阅上游仓库 [`Hastin-moe/Photo-cull-RE`](https://github.com/Hastin-moe/Photo-cull-RE) 的 [**`Photo-cull-RE / CHANGELOG.md`**](https://github.com/Hastin-moe/Photo-cull-RE/blob/main/CHANGELOG.md) 与 [`RELEASE-Pre-A.md`](https://github.com/Hastin-moe/Photo-cull-RE/blob/main/docs/RELEASE-Pre-A.md)。

---

## [M4 · 2026-12-07] 家族架构统一重命名 & `GeRE-Film 2.0-alpha` 独立脱离自启动

- **关联仓库**：全家族 7 仓统一对齐（新增 `GeRE-Film` 私有独立仓与 `GeRE-Changelog` 公开日志仓）
- **节点详档**：[milestones/2026-12-07_GeRE_Family_Unification_and_GeRE_Film_2.0.md](milestones/2026-12-07_GeRE_Family_Unification_and_GeRE_Film_2.0.md)

### 核心变更
1. **GitHub 家族统一命名与架构收口**：
   - `Photo-cull-GeRE` → **`GeRE-Studio`**（统一跨平台公开枢纽）
   - `Photo-cull-GeRE-src` → **`GeRE-Studio-Core`**（统一跨平台私有主源码仓）
   - `Photo-cull-GeRE-for-win-release` → **`GeRE-Studio-Win`**（Windows 公开文档与基准仓）
   - `Photo-cull-GeRE-for-win-srs` → **`GeRE-Studio-Win-Core`**（修正 `-srs` 拼写错，Windows 过渡源码仓）
   - `Photo-cull-GeRE-film` → **`GeRE-Film-Legacy`**（旧插件历史归档仓）
   - 新建 **`GeRE-Film`**（`PRIVATE` · 独立自启动物理光谱胶片暗房工作站）与 **`GeRE-Changelog`**（`PUBLIC` · 本日志仓）。
2. **`GeRE-Film 2.0-alpha` 独立脱离自启动与 10× 效率新架构落地**：
   - **Zero-Import Instant Boot (`gere_film/boot.py`)**：冷启动零导入 `numpy/PIL/matplotlib/scipy/spektrafilm/mlx/cupy`，实测子进程冷启由旧插件 `9,890.2 ms` 降至 **`49.3 ms`**（**`200.8×` 提速**），后台守护线程异步预热 GPU；
   - **进程级常驻预热 GPU 单例 (`pipeline/resident.py`)** + **三阶段重叠并发冲印罐 (`pipeline/tank.py`)**：异步解码/线性裁切（`maxsize=2` 稳控 8GB M1 `< 250 MB`）→ 常驻 Metal/CUDA 渲染 → 多线程导出 + 零临时 PNG 内存直通拼接（12 帧 120 `6×6` 单张 + `12054×1142` 超长图 + `3456×5296` 4 条看片台整页总耗时 **`4.197 s`**）；
   - **单仓统一 Mac Metal + Win CUDA HAL (`gere_film/hal/xp.py`)** 与独立目录 `~/.gere-film/`（`DCIM` 100% 零写入保护）；
   - 离线 `--selftest` **`10/10`**、全仓自动化测试 **`39/39`** 全通。
3. **全家族五语文档标准化**：参照 `Photo-cull-RE` 为全部 6 个 `GeRE-*` 仓库补齐 `README.md` / `README.zh-TW.md` / `README.en.md` / `README.ja.md` / `README.ko.md` 五语独立文档与 `仓库说明.md`，并将 GitHub 侧栏 About 统一精简为英文。

---

## [M3 · 2026-12-06] Windows 融合 NVRTC CUDA 导出核 + 960px 并发 YuNet + Classic 13 画幅与 4 条看片台

- **关联仓库**：`GeRE-Studio-Win`、`GeRE-Studio-Win-Core`、`GeRE-Film`（原 `photo-cull-film` 开发仓）
- **节点详档**：[milestones/2026-12-06_Win_W1.1_FusedCUDA_and_Classic_Film.md](milestones/2026-12-06_Win_W1.1_FusedCUDA_and_Classic_Film.md)

### 核心变更
1. **Windows 融合 NVRTC CUDA 导出核 (`accel_cuda.py`)**：新增 9 组 `gere_fused_*` CUDA C 内核，与主程序 CPU/Metal 色彩数学 100% 对齐（白平衡、正圆暗角、`0.55` 高光滚降、`PP_TO_SRGB`、分通道 RGB 曲线、33³ 四面体 LUT、清晰度两段式），像素对拍精度达 **`94–148 dB`**，编译 `clang++ -Wall -Wextra -Werror` 9/9 零警告。
2. **Windows `960px` 动态 32 对齐并发 CUDA YuNet (`cuda_yunet.py`)**：按显存自适应 1–4 路 `LifoQueue` Session 池，与 OpenCV `FaceDetectorYN` 人脸框/眼点 **`0.0 px` 偏差**，消除并发释放死锁隐患。
3. **Film 模块 Classic 胶卷经典模式与 4 条均分看片台**：
   - 新增 **13 种真实胶片画幅与单卷/双面片夹规格**（135 半格 72 / 全幅 36 / XPan 21；120 `645/66/67/68/69/610/612/617`；4×5 与 8×10 双面片夹 2 张/夹）；
   - 线性 ProPhoto 域非破坏性光学取景裁切、暗盒盲冲体验、1440P 单帧试冲（`178 ms` Metal）；
   - 程序化 35mm 双排齿孔 / 120 黑边 / 页片识别缺口（Notch Code）超长卷轴拼接（含 `64,000 px` JPEG 护栏）与 5000K/岩灰/亚麻 4 条均分看片台大桌布（红蜡笔圈选/打叉、原地选印导出）；
   - 完成三轮全链路代码审计与真机浏览器复测，根治 15 项安全、并发、跨平台中文字体、单图计数与全三模式 `暗房专注 (F)` 布局问题。

---

## [M2 · 2026-12-02] Windows 11 + NVIDIA CUDA 移植底座与 Film CUDA 初版

- **关联仓库**：`GeRE-Studio-Win`、`GeRE-Studio-Win-Core`、`GeRE-Film-Legacy` (`win-cuda-port`)
- **节点详档**：[milestones/2026-12-02_Win_W1_Foundation_and_CUDA_Film.md](milestones/2026-12-02_Win_W1_Foundation_and_CUDA_Film.md)

### 核心变更
1. **Windows 宿主兼容层 (`win_host_compat`)**：基于 Win32 `GetLogicalProcessorInformationEx` 实现 Intel/AMD 混合架构 P/E 核精确调度（`W0–W3`）、卷标 `DCIM` 零写入保护、`pywebview`（Edge WebView2）原生桌面宿主与独立 CUDA 12.9 运行时（无需安装完整 CUDA Toolkit）。
2. **多机身真实原片实测压测（i9-13900KF + RTX 4090）**：913 张多机身原片（23.49 GB）非 AI 选片 **`31.46 s`（`29.02 张/秒`）**；徕卡 60.4MP `.DNG` CUDA 导出 **`102.41 ms`**（`uint8`）/ **`151.28 ms`**（`uint16`）。
3. **Film Lab CUDA 移植 (`win-cuda-port`)**：引入 `accel/xp.py` 统一 MLX Metal 与 CuPy CUDA 后端，`54/54` `--real` 对齐测试全通，60.4MP `.DNG` 全光谱导出 **`4.22 s`**。

---

## [M1 · 2026-11-24 ～ 2026-11-29] Apple Silicon 异构引擎、`1.0-beta-GeRE` 与 `Pre-A-GeRE-G2` 双 App 发布

- **关联仓库**：`GeRE-Studio`、`GeRE-Studio-Core`、`GeRE-Film-Legacy`
- **节点详档**：[milestones/2026-11_Week1_AppleSilicon_and_PreA_G2.md](milestones/2026-11_Week1_AppleSilicon_and_PreA_G2.md)

### 核心变更
1. **Apple Silicon 异构引擎（`2026-11-24`）**：CPython 3.13 + MLX Metal + PyObjC 13，建立 `S0`（8GB M1）至 `S3`（Max/Ultra）四档硬件调度、`pthread` P/E QoS 与单端口统一网关，整卡选片较基线提速 **`2.17×–2.68×`**，索尼 α1 II 196×50MP `.ARW` 仅 **`9.07 s`**。
2. **胶片极速预览与纯银盐三大升级（`2026-11-25 ～ 11-26`）**：`<10 ms` 1440P 嵌入快览、亮度引导保边 RAW 去彩噪 + 纯银盐无彩噪乳剂固定颗粒（50MP `.ARW` 彩噪 **`-68.2%`**）、`lensfun` GPU 网格缓存提速 `4.9×`、松下 `.RW2` 检视提速 `316×`、锁定当前测光与服务端 `/api/view/sync`。
3. **五语国际化、DIT 增强与 `Pre-A-GeRE-G2` 双 App 发布（`2026-11-27 ～ 11-29`）**：上线 `zh-CN / zh-TW / en / ja / ko` 五语（1,114 键）、`DCIM` 100% 零写入保护、伴随视频 APFS `clonefile` 归档、WebGL2 `RGBA16F` 实时暗房（`~1.2 ms`、`sRGB Gamut Warning`），完成 `PhotocullGeRE.app` + 独立 GPLv3 `PhotoCullFilm.app` 双 App 聚合打包发布。

---

## [M0 · 2026-11-10 ～ 2026-11-22] 前代主线 `Photo-cull-RE`（v1.2 – Pre-A）

- **上游关联仓库**：[`Hastin-moe/Photo-cull-RE`](https://github.com/Hastin-moe/Photo-cull-RE)
- **上游原始日志**：[**`Photo-cull-RE / CHANGELOG.md`**](https://github.com/Hastin-moe/Photo-cull-RE/blob/main/CHANGELOG.md) · [`docs/RELEASE-Pre-A.md`](https://github.com/Hastin-moe/Photo-cull-RE/blob/main/docs/RELEASE-Pre-A.md)
- **节点摘要档案**：[milestones/2026-11-22_M0_Photo-cull-RE_Pre-A.md](milestones/2026-11-22_M0_Photo-cull-RE_Pre-A.md)

### 核心演进（GeRE 系列原点）
1. **摄影筛选与编辑双程序底座（`v1.2 – v1.8-beta`）**：建立本地评分 + 多模型 AI 细评 + XMP 星级/色标 + RAW/JPEG 配对整理输出 + 徕卡/富士测光与四面体 3D LUT 编辑管线。
2. **`Pre-A` 里程碑（`2026-11-10 ～ 2026-11-22`）**：推出「Let's start」启动界面、独立审片台（键盘快捷打分同步 XMP 与评语文档）、`AI<YYMMDD-HHMM>-<序号>` 统一编号、高速连拍每组 3–5 张入围、灰度发布与五语文档体系，并将胶片冲印拆分为独立插件（`1.0-beta`），直接承接进入 `M1`（GeRE 异构重构）。
