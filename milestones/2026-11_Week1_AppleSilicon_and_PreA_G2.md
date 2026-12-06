# 节点日志 M1 · 2026-11-24 ～ 2026-11-29：Apple Silicon 异构架构与 `Pre-A-GeRE-G2` 双 App 发布

- **节点日期**：`2026-11-24 ～ 2026-11-29`
- **涉及仓库**：`GeRE-Studio`、`GeRE-Studio-Core`、`GeRE-Film-Legacy`

## 核心变更
1. **`2026-11-24` · Apple Silicon 异构硬件框架立项**：
   - 基于 CPython 3.13 + MLX Metal + PyObjC 13 构建 `S0`（8GB M1）至 `S3`（Max/Ultra）四档硬件调度、`pthread` P/E 核 QoS 路由、`sysctlbyname` 内存压力门控与单端口统一网关；
   - 整卡本地选片提速 **`2.17×–2.68×`**，索尼 α1 II 196×50.2MP `.ARW` 耗时 `9.07 s`（`21.61 张/秒`），徕卡 M11 272×60.1MP 峰值内存 `979 MB`。
2. **`2026-11-25 ～ 11-26` · 胶片极速预览与纯银盐三大升级 (`1.0-beta-GeRE`)**：
   - 实现 `<10 ms` 1440P 原片嵌入快览 + 粘性「冲印」按钮；
   - 落地四级零彩噪纯银盐管线（Metal 亮度引导保边 RAW 去彩噪 + 负片密度残差正交投影纯银盐颗粒 + 保色相亮度锐化），50MP `.ARW` 彩噪降低 **`-68.2%`**；
   - `lensfun` GPU 网格缓存提速 `4.9×`，松下 `.RW2` 检视提速 `316×`（`4.23 ms`），新增锁定当前测光与 `/api/view/sync` 放大查看器同步。
3. **`2026-11-27 ～ 11-29` · 五语国际化、DIT 增强与 `Pre-A-GeRE-G2` 双 App 发布**：
   - 全线支持 `zh-CN / zh-TW / en / ja / ko` 五语（1,114 键逐一校验）；
   - WebGL2 `RGBA16F` 浮点暗房（`~1.2 ms` 滑块、18% 中性灰 `B`、斑马纹 `J`、实时 `sRGB` 超色域警告 `G`、39 款 3D LUT 实时小样）；
   - `DCIM` 存储卡 100% 零写入保护、伴随视频 APFS `clonefile` 零空间归档，以及 `PhotocullGeRE.app` + 独立 GPLv3 `PhotoCullFilm.app` 双 App 聚合打包发布。
