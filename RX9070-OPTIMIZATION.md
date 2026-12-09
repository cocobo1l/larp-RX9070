# LarpCity 个人配置优化补丁说明（RX 9070 / RDNA 4）

> **⚠️ 适用范围声明（重要）**  
> 本分支（`rx9070-v1.3.0-opt`，基于上游 `release/amd-v1.3.0 @ 5abf5e339654`）**仅针对作者个人硬件配置定向优化**：  
> **Windows 11 · Intel i5-12600KF · 16 GB RAM · AMD Radeon RX 9070 16 GB（开启 Resizable BAR）**。  
> 未在 NVIDIA 显卡、旧代 AMD 显卡、无 ReBAR 或其他系统环境中验证，**不保证通用兼容或收益**。所有新增优化均提供独立环境变量开关，任意一项设为 `0` 即可零编译回退至上游默认行为。  
> **开源协议 / License**：GPL-3.0-or-later（与上游 `larpcity/larp` 保持一致）。

---

## ⚠️ 必读提醒：分辨率对齐与 AMD VSR

1. **游戏输出分辨率务必与显示器/桌面分辨率对齐**：
   - 请确保 `settings.ini` 中的 `resolution`（或 `LARP_RESOLUTION`）与当前 Windows 桌面分辨率一致。
   - 若游戏输出分辨率大于当前桌面分辨率（例如 1080p/1440p 桌面直接设 `3840x2160`），会触发 `#2445`（`OVERSIZED_SWAPCHAIN`）告警与 DWM 缩放开销，同时导致 **FSR 帧生成（Frame Generation）为不可见的冗余像素插帧**，造成单帧插帧耗时飙升（20–30 ms）与双帧节拍严重失衡。
2. **需要超采样画质时，请先开启 AMD VSR**：
   - 若希望在较低原生分辨率的显示器上使用更高分辨率（如 `2560x1440` 或 `3840x2160`）换取锐度，请先在 **AMD Software: Adrenalin Edition → 显示器** 中开启 **Virtual Super Resolution (VSR)**，并将 **Windows 桌面分辨率** 设为与游戏输出分辨率一致，再启动游戏。
3. **无边框全屏游玩**：
   - 推荐无边框全屏配合 `LARP_FORCE_TEARING=1` + `LARP_BORDERLESS_EXACT=1` 走 Independent Flip（独立翻转），**请勿按 `Alt+Enter` 切换独占全屏**（高分辨率/超采窗口下易黑屏无信号）。
4. **正式游玩建议关闭探针与冗余日志**：
   - 保持 `LARP_CARD_TIMES` 关闭（开启会带来 ~0.8–0.9 ms/帧的 GPU 时间戳回读开销）；日常游玩可加 `RUST_LOG=off` 减少运行期日志写入。

---

## 优化内容总览

仅修改 `crates/larp-gpu/src/` 下 4 个文件（`bufobj.rs`、`heapfeed.rs`、`host.rs`、`shadow.rs`），针对 RX 9070 16 GB（ReBAR）消除 Copy Queue 拥堵与 CPU 提交开销：

1. **热缓冲懒晋升 `GPU_UPLOAD`（Phase 1 — `shadow.rs`, `bufobj.rs`）**
   - 冷缓冲首次创建沿用 `v1.3.0` 原生 `DEFAULT` / `ownedslab` 路径，不占用上传池；
   - 仅非回读热缓冲收到二次写入（`Upload::Written`）时懒晋升至 `D3D12_HEAP_TYPE_GPU_UPLOAD`，后续直写 WC 显存 + `_mm_sfence()`；
   - 严格遵循 WC 显存只写规则（禁止 CPU 读映射指针、非 diagnostics 构建不暴露 WC 切片）；
   - 新增 `GpuUploadAllocError::CardMemDenied` 无锁退避（`promote_backoff = 256`），消除显存逼近上限时的每帧重试风暴。
2. **`fed_copy` 图形堆直写 `GPU_UPLOAD`（Phase 2.1 — `heapfeed.rs`, `host.rs`, `shadow.rs`）**
   - 开启 `LARP_HEAPFEED_GPU_UPLOAD=1` 后，将 `fed_copy` 底层堆直接建在 `GPU_UPLOAD` 显存上，消除 24–29 MB/帧的 Copy Queue 流量（Copy Wait 压平至 `0.0 ms`）。
3. **前置辅助图形命令列表合批提交（Phase 3 — `host.rs`）**
   - 通过 `merge_prelude_lists` 与 `resolve_deferred_sends` 将前置辅助图形列表合并进主 `ExecuteCommandLists` 一次提交，并在全跳过路径下无条件同步 `sends_at`，避免跨队列竞态并将 CPU `preparing` 压至 `1.1–1.6 ms`。
4. **无边框独立翻转撕裂放行（`host.rs`）**
   - 新增 `LARP_FORCE_TEARING=1`（默认关），配合上游 `LARP_BORDERLESS_EXACT=1` 允许无边框全屏开启 `ALLOW_TEARING`。

---

## 环境变量开关与一键回退

| 环境变量 | 推荐值 | 默认值 | 说明 |
|---|---|---|---|
| `LARP_GPU_UPLOAD_BUFFERS` | `1` | `1` | Phase 1 热缓冲懒晋升 `GPU_UPLOAD`（设为 `0` 关闭） |
| `LARP_GPU_UPLOAD_POOL_MB` | `384` | `384` | 热缓冲 `GPU_UPLOAD` 预算上限（MB，实测稳态 < 100 MB） |
| `LARP_HEAPFEED_GPU_UPLOAD` | `1` | `0` | Phase 2.1 `fed_copy` 堆直写 `GPU_UPLOAD` |
| `LARP_BATCH_PRELUDE_EXEC` | `1` | `1` | Phase 3 前置辅助命令列表合并进主提交 |
| `LARP_FORCE_TEARING` | `1` | `0` | 允许超尺寸/无边框交换链开启 `ALLOW_TEARING` |
| `LARP_BORDERLESS_EXACT` | `1` | `0` | 上游内置：无边框取消 1px 高度裁剪，配合实现 Independent Flip |
| `RUST_LOG` | `off` | `info` | 正式游玩关闭 tracing 日志；排障时删除或改为 `info` |

### 启动脚本参考片段（PowerShell `launch.ps1`）

```powershell
# 上游 CPU 录制优化
$env:LARP_TEXTURE_AT_CACHE = '1'
$env:LARP_COPY_MEMO = '1'
$env:LARP_DESCRIPTOR_STRIPES = '1'

# RX 9070 优化开关（任意项改为 '0' 即可回退）
$env:LARP_GPU_UPLOAD_BUFFERS = '1'
$env:LARP_GPU_UPLOAD_POOL_MB = '384'
$env:LARP_HEAPFEED_GPU_UPLOAD = '1'
$env:LARP_BATCH_PRELUDE_EXEC = '1'
$env:LARP_FORCE_TEARING = '1'
$env:LARP_BORDERLESS_EXACT = '1'

# 正式游玩关闭探针与运行期日志（排查问题时注释掉 RUST_LOG 并取消注释 LARP_CARD_TIMES）
# $env:LARP_CARD_TIMES = '1'
$env:RUST_LOG = 'off'
```

---

## 个人实测数据（RX 9070 16 GB）

- **单元测试**：`cargo test --locked -p larp-gpu` — **468 passed / 0 failed / 0 warnings**。
- **实机表现**（`GI = high`，FSR 平衡）：
  - Copy Queue 等待：`3.1+ ms` → **`0.0 ms`**；
  - CPU `preparing`：`3.7–3.9 ms` → **`1.1–1.6 ms`**；
  - `GPU_UPLOAD` 存活池：**< 350 个 / < 100 MB**（`0 cap fallbacks`），重负载场景原生帧率较 `v1.2.4` 提升 **+8.6%**，长测零崩溃。

---

## 本地编译命令（Windows / MSVC）

```powershell
cargo test --locked -p larp-gpu
cargo build --release --locked -p larp
```

编译产物位于 `target\release\larp.exe`，替换运行目录中的 `bin\larp.exe` 即可（建议先备份原版）。
