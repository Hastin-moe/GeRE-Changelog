# 节点日志 M4 · 2026-12-07：全家族命名统一 & `GeRE-Film 2.0-alpha` 独立脱离自启动

- **节点日期**：`2026-12-07`
- **涉及仓库**：`GeRE-Studio`、`GeRE-Studio-Core`、`GeRE-Studio-Win`、`GeRE-Studio-Win-Core`、`GeRE-Film`（新建）、`GeRE-Film-Legacy`、`GeRE-Changelog`（新建）

## 1. GitHub 家族仓库统一重命名
为消除 `Photo-cull-GeRE` / `-for-win-srs`（拼写错误）与旧插件命名的割裂，完成全家族统一品牌收口：
- `Photo-cull-GeRE` → **`GeRE-Studio`**（Public · 跨平台统一枢纽）
- `Photo-cull-GeRE-src` → **`GeRE-Studio-Core`**（Private · 统一跨平台核心源码）
- `Photo-cull-GeRE-for-win-release` → **`GeRE-Studio-Win`**（Public · Windows CUDA 文档与基准）
- `Photo-cull-GeRE-for-win-srs` → **`GeRE-Studio-Win-Core`**（Private · Windows 过渡源码）
- `Photo-cull-GeRE-film` → **`GeRE-Film-Legacy`**（Public · 旧插件历史归档）
- 新建 **`GeRE-Film`**（Private · 独立脱离版光谱胶片暗房）与 **`GeRE-Changelog`**（Public · 本里程碑日志仓）。

## 2. `GeRE-Film 2.0-alpha` 10× 效率独立自启动架构落地
- **零阻塞冷启动（`gere_film/boot.py` + `runtime/warmup.py`）**：启动路径零引入 `numpy/PIL/matplotlib/scipy/spektrafilm/mlx/cupy`，实测子进程冷启动由 `9,890.2 ms` 降至 **`49.3 ms`**（进程内 `26.3 ms`，**`200.8×` 提速**）。
- **常驻预热 GPU 单例（`pipeline/resident.py`）+ 三阶段重叠并发冲印罐（`pipeline/tank.py`）**：Decode Pool → 有界队列（`maxsize=2`，8GB M1 `< 250 MB`）→ Resident GPU → Encode Pool + 零临时 PNG 内存直通拼接（12 帧 120 `6×6` 全产出实测 **`4.197 s`**）。
- **单仓双端统一 HAL（`gere_film/hal/xp.py`）**：合并 macOS Apple Silicon Metal (`MLX`) 与 Windows NVIDIA CUDA (`CuPy`) 至单一 `main` 分支；独立数据根目录 `~/.gere-film/` 与 `DCIM` 零写入保护。

## 3. 全家族五语文档规范化
参照 `Photo-cull-RE` 为全部 6 个 `GeRE-*` 仓库及本日志仓统一补齐 `README.md` / `README.zh-TW.md` / `README.en.md` / `README.ja.md` / `README.ko.md` 五语对应文档与 `仓库说明.md`，并将 GitHub 侧栏 About 精简为纯英文。

## 4. 验证指标
- `gere-film --selftest`：**`10/10`** 通过；
- `tests/run.py`：**8 套测试、`39/39`** 通过；真实 Metal GPU 下 `test_standalone_10x.py` `4/4`、`test_classic.py` `8/8` 通过。
