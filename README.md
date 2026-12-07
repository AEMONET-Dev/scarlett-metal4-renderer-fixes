# ARM64 Metal 4 Daemon — Sparse Tile Mapping, Queue Safety-Valve & Wave32 Fixes

Original engineering fixes and patch series targeting D3D12-on-Metal 4 (`MTL4CommandQueue` sparse tile mapping, GPU submission queue scheduling, and Wave64-on-Wave32 shader lowering) on Apple Silicon (verified on **Apple M5 Max**).

> **Note**: This repository contains **only original patch files (`.patch`) and engineering benchmarks/documentation**. No third-party game assets, shader caches, or proprietary binaries are included.

---

## Key Results (Before vs. After on Apple M5 Max)

| Metric / Issue | Before | After | Patch |
| :--- | :---: | :---: | :---: |
| `xmem::map_alias` 50–90 ms slow remaps | `810` | **`0`** | `0002` |
| `10s` GPU queue safety-valve misfires | `261` | **`0`** | `0001` |
| Daemon SHM OOM (`out of SHM data space`) | `24` | **`0`** | `0002` + `VICTORY_DIRECT_ALIASES=1` |
| Full-white flashes | `31` | **`0`** | Sync + `VICTORY_GPU_VIEWS=0` |
| Pixel-level frame-to-frame flicker (`320×180` ABA) | `84.2%` | **`0.0%` (`0/39` frames)** | `0002` + `VICTORY_GPU_VIEWS=0` |
| Missing indoor walls / misplaced outdoor geometry | Frequent | **Eliminated** | `0002` |
| Steady Metal GPU frame time (`1280×720`) | `~108 ms` | **`34.3 ms`** | Combined |

---

## Patch Series Overview

### 1. `0001-fix-gpu-prevent-premature-10s-safety-valve-misfires-.patch`
- **Root Cause**: `Hold::force_older_than` fired even on entries with `waits.is_empty()`, and `pump_unlocked` / `pump_work` checked the `10s` safety valve *before* draining ready items. Any transient worker stall caused Direct/Copy batches to be forced past unsatisfied fences, reading uninitialized or dirty resources.
- **Fix**:
  - Ignore empty wait lists in `Hold::force_older_than` (with unit test `the_valve_ignores_empty_waits`).
  - Drain ready work first in `pump_unlocked` and `pump_work`; only invoke the safety valve when no ready work can be taken.

### 2. `0002-fix-d3d12-gpu-daemon-fix-MTL4-sparse-tile-mapping-or.patch`
- **Root Cause**:
  1. `TilesQueue::wait_kicked` waited `50 ms` before waking stalled sparse mappings (causing 810× 50–90 ms stalls), while `KICK_AGAIN` could silently replay `NO_HAZARD` mappings on `second_mtl4` *ahead* of pending `waitForEvent` dependencies on the primary `MTL4CommandQueue`, causing old mappings to overwrite new ones out of order.
  2. In `reserved.rs`, CPU-waited `NO_HAZARD` mappings did not wait for prior async unmaps/remaps, committed CPU tile-table updates even on `wait_cpu` timeout, and `boundary()` did not hold `TILES_SESSION_LOCK`.
  3. In `direct.rs`, `apply()` emitted `Run::Zeros` and `Run::Tiles` in ascending virtual page order (allowing physical tiles moving from high to low addresses to be dual-mapped), `back()` published `pending` tiles before registering 2 GiB window buffers (causing concurrent `direct::take()` to silently drop `Run::Tiles`), and `retiled()` could miss `LOOKUP_CACHE` invalidation for remote aliased pages.
- **Fix**:
  - `metal.rs`: Lower `KICK_PATIENCE_MS` to `10 ms` and remove `KICK_AGAIN` from the default kick mask (`KICK_HEARTBEAT | KICK_MTL4_COMMIT | KICK_SECOND_QUEUE`).
  - `reserved.rs`: Track `LAST_ASYNC_SIGNAL` so `on_cpu` waits for prior async mappings; only update CPU tile tables when `wait_cpu` returns `true`; guard `boundary()` with `TILES_SESSION_LOCK`.
  - `direct.rs`: Strictly order `Run::Zeros` and overwrites before fresh `Run::Tiles` in `apply()` (clearing `NO_HAZARD` on mixed batches); pre-register 2 GiB window buffers in `back()`; check global `shared.len()` and `PART_SHARED | PART_FOREIGN` in `retiled()`.

### 3. `0003-fix-shader-use-wave-elected-atomics-for-Wave64-on-Wa.patch`
- **Root Cause**: `half_meet` shared memory mixed non-atomic loads/stores with `dx.op.barrier(8)`, and all 32 lanes hammered the same threadgroup atomic addresses during spin-waits (32× contention and intra-wave split exits).
- **Fix**:
  - Make all `half_meet` shared-memory reads/writes (`epoch`, `resolved`, `value`) atomic.
  - Elect a single wave leader (`waveIsFirstLane` + `waveReadLaneFirst.i32`) in `meet_start` and `meet_halves` to publish and spin once per 32-lane wave.
  - Align `first_meet` empty-EXEC fallback with `first_lane_across`, include the 1-dword `wave_ticket` in LDS budget checks, and bump `halves-meet` cache keys to `v2`.

---

## How to Apply

Apply all three patches cleanly on top of a compatible base commit (`c0427674`):

```bash
git am patches/0001-*.patch patches/0002-*.patch patches/0003-*.patch
```

### Recommended Stable Runtime Flags
- Enable `VICTORY_DIRECT_MEMORY=1`, `VICTORY_DIRECT_WINDOWS=1`, `VICTORY_DIRECT_WHOLE_COMMITS=1`, `VICTORY_DIRECT_ALIASES=1`, `VICTORY_D3D12_TILES=1`, `VICTORY_D3D12_TILES_CPU_WAIT=1`.
- Keep `VICTORY_GPU_VIEWS=0`, `VICTORY_STALE_LEFT=0`, `VICTORY_SYNC_EARLY=0`, `VICTORY_SKIP_BINK=0`, `VICTORY_DAEMON_FENCE_MODE=all`, `VICTORY_BARRIER_SKIP=0`, `VICTORY_ATOMIC_RACY=0`.

---

## 中文摘要

本仓库整理了在 **Apple Silicon (M5 Max)** 上针对 ARM64 Metal 4 Daemon 渲染器完成的三组原创底层修复补丁（仅含原创 `.patch` 与技术说明，不含任何第三方游戏文件）：

1. **`0001` 安全阀误触发修复（261 → 0）**：修复 `Hold::force_older_than` 对空等待队列误触发，并在 `pump_unlocked`/`pump_work` 中优先排空就绪队列再检查 `10s` 安全阀；
2. **`0002` MTL4 稀疏页表同步与错映根治（810 → 0 慢重映射、0 缺墙、0 错位几何体）**：`metal.rs` 将唤醒耐心降至 `10 ms` 并默认禁用 `KICK_AGAIN` 防 `second_mtl4` 乱序覆盖页表；`reserved.rs` 补齐 `LAST_ASYNC_SIGNAL`、`wait_cpu` 超时不更新页表及 `boundary()` 锁；`direct.rs` 严格先 `Run::Zeros` 后 `Tiles`、锁前注册 2 GiB 窗口防首次丢页、补齐远端共享页缓存失效；
3. **`0003` Wave64→Wave32 `halves-meet` 原子化与单代表 lane**：消除 `half_meet` 非原子读写重排与 32× 共享内存原子竞争风暴。
