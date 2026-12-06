# 节点日志 M2 · 2026-12-02：Windows 11 + NVIDIA CUDA 移植底座与 Film CUDA 初版

- **节点日期**：`2026-12-02`
- **涉及仓库**：`GeRE-Studio-Win`、`GeRE-Studio-Win-Core`、`GeRE-Film-Legacy`（`win-cuda-port`）

## 核心变更
1. **Windows 宿主兼容层 (`win_host_compat`)**：
   - 基于 Win32 `GetLogicalProcessorInformationEx` 精确识别混合架构 P/E 核并建立 `W0–W3` 分档调度；
   - 基于 `GetVolumeInformationW` 实现卷标级 `DCIM` 存储卡 100% 零写入保护与 `VIDEO/` 归档；
   - 以 `pywebview`（Microsoft Edge WebView2）替代 macOS `WKWebView` 宿主，桌面自检 `6/6` 全通；
   - 独立 `.venv` 打包 CUDA 12.9 运行时 DLL，用户无需单独安装完整 CUDA Toolkit。
2. **多机身真实原片压测（i9-13900KF + RTX 4090）**：
   - 913 张多机身真实原片（23.49 GB：徕卡 M11 `.DNG`、索尼 α1 II `.ARW`、松下 `.RW2+.JPG` + 20 段视频）非 AI 选片 **`31.46 s`（`29.02 张/秒`）**；
   - 徕卡 60.4MP `.DNG` CUDA 导出 **`102.41 ms`**（`uint8`）/ **`151.28 ms`**（`uint16`）。
3. **Film Lab CUDA 跨平台适配**：引入 `accel/xp.py` 屏蔽 Apple MLX Metal 与 NVIDIA CuPy CUDA 差异，3 组自定义 CUDA `RawKernel` + `cuFFT` 柔光镜通过 **`54/54` `--real` 对齐测试**，60.4MP `.DNG` 光谱导出 **`4.22 s`**。
