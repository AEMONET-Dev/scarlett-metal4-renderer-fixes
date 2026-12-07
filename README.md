# GTA VI on Apple Silicon Mac: VIctory Metal 4 Renderer Research

Unofficial compatibility research for **GTA VI on Apple Silicon Mac**, focused on the ARM64 **VIctory / Wine / D3D12-on-Metal 4** rendering path.

> **Project status:** This repository contains three renderer and synchronization patches plus engineering notes. A successful in-game first frame and end-to-end GTA VI gameplay on macOS have **not yet been confirmed**. This is not a standalone Mac port, launcher, or copy of the game.

The benchmark figures below describe the documented VIctory renderer test runs; they do not establish that the full game is playable on a Mac.

> **Language / 语言**: [English](#english) | [简体中文](#简体中文)

---

<a id="english"></a>
## English

### What this project is

This project investigates the rendering compatibility work needed to run **GTA VI on Apple Silicon Mac** through VIctory's ARM64 D3D12-on-Metal 4 path. It publishes three original fixes for GPU queue synchronization, sparse tile mapping, and Wave64-on-Wave32 shader synchronization.

- **Target:** GTA VI compatibility research on Apple Silicon and macOS
- **Implementation area:** VIctory / Wine, D3D12 translation, and Metal 4
- **Available here:** source patches and engineering documentation only
- **Current milestone:** renderer-level fixes and measurements are documented; a successful GTA VI first frame and end-to-end gameplay on macOS are not yet verified

This is an unofficial research project. It does not include GTA VI files, game assets, a macOS game port, or a ready-to-run installer.

### Overview

This repository publishes an original, self-contained **3-patch series** developed and tested on **Apple Silicon (Apple M5 Max, macOS)** for the **VIctory** (`arm64-metal-daemon`) D3D12-on-Metal 4 translation layer, as part of the work toward GTA VI compatibility on Mac.

During renderer testing with next-generation game workloads through VIctory's ARM64 Metal 4 daemon (`victory-metal-daemon` + `victory-d3d12` + `victory-gpu` + `victory-shader`), we identified four rendering and stability issues:
1. **Cutscene freezes & garbled frames**: 261 premature `10s` GPU queue safety-valve misfires forcing Direct/Copy work past unsatisfied fences.
2. **50–90 ms sparse remap stalls**: 810× `xmem::map_alias slow remap` pauses caused by `TilesQueue::wait_kicked` waiting `50 ms` before waking stalled MTL4 sparse updates.
3. **Missing walls, misplaced outdoor geometry & disappearing character clothing**: out-of-order `MTL4CommandQueue` sparse tile mapping replays (`KICK_AGAIN`), missing async-to-sync tile ordering in `reserved.rs`, mixed unmap/map ordering and 2 GiB window registration races in `direct.rs`, plus 24× Daemon SHM OOMs under refused host copies.
4. **Wave64-on-Wave32 `halves-meet` shared-memory contention**: non-atomic shared-memory reads/writes and 32-lane atomic spin storms in `meet.rs`.

This repo contains **only our original `.patch` files and engineering documentation** — no third-party game assets, shader caches, or proprietary binaries are included.

---

### Measured Before vs. After (Apple M5 Max, `1280×720`)

| Metric / Symptom | Before | After | Fix Source |
| :--- | :---: | :---: | :--- |
| `xmem::map_alias` 50–90 ms slow remaps | `810` | **`0`** | Patch `0002` |
| `10s` GPU queue safety-valve misfires | `261` | **`0`** | Patch `0001` |
| Daemon SHM OOM (`out of SHM data space`) | `24` | **`0`** | Patch `0002` + `VICTORY_DIRECT_ALIASES=1` |
| Full-white frame flashes | `31` | **`0`** | Strict sync + `VICTORY_GPU_VIEWS=0` |
| Pixel-level frame-to-frame flicker (`320×180` ABA) | `84.2%` | **`0.0%` (`0/39` frames)** | Patch `0002` + `VICTORY_GPU_VIEWS=0` |
| Missing indoor walls / misplaced outdoor meshes | Frequent | **Eliminated** | Patch `0002` |
| Steady Metal GPU frame time (`1280×720`) | `~108 ms` | **`34.3 ms`** | Combined |

---

### Detailed Technical Breakdown

#### Patch `0001`: Prevent Premature `10s` Safety-Valve Misfires
- **File**: `patches/0001-fix-gpu-prevent-premature-10s-safety-valve-misfires-.patch`
- **Touched crates**: `crates/victory-gpu/src/hold.rs`, `crates/victory-gpu/src/queue.rs`
- **Root Cause**:
  - `Hold::force_older_than(VALVE)` fired even on entries whose `waits` list was already empty (`queue=0 waits=[]`).
  - Both `pump_unlocked` and `pump_work` called `held.force_older_than(VALVE)` **before** draining ready work. Whenever a transient worker stall exceeded `10s`, the valve stripped `queue=2` (Copy) fence waits before ready `queue=0` (Direct) work could execute and signal them, causing out-of-order GPU execution on unready/dirty resources (black/garbled cutscene frames and collapsed ambient estimates).
- **Fix**:
  - Add `&& !waits.is_empty()` guard in `Hold::force_older_than` (covered by new unit test `the_valve_ignores_empty_waits`).
  - Drain ready work first in `pump_unlocked` and `pump_work`, and only invoke `force_older_than(VALVE)` when no ready work can be taken (`item.is_none()` / `pumped.segments == 0 && !held.is_empty()`), then retry once.

#### Patch `0002`: Fix MTL4 Sparse Tile Mapping Ordering, Out-of-Order Kick & Window Race
- **File**: `patches/0002-fix-d3d12-gpu-daemon-fix-MTL4-sparse-tile-mapping-or.patch`
- **Touched crates**: `apps/victory-metal-daemon/src/metal.rs`, `crates/victory-d3d12/src/tiles/reserved.rs`, `crates/victory-gpu/src/direct.rs`
- **Root Cause**:
  1. **Out-of-order `KICK_AGAIN` replay (`metal.rs`)**: `direct::apply` mixes `!NO_HAZARD` mappings (queued asynchronously behind `Direct` queue `waitForEvent(after)`) and `NO_HAZARD` mappings (CPU-waited). When `Direct` took `12–62 ms`, `KICK_AGAIN` silently replayed the newer `NO_HAZARD` mapping on `second_mtl4` without waiting for `after`; milliseconds later the primary `MTL4CommandQueue` ran the older mapping and **overwrote the newer page-table entries with stale tiles** (causing missing walls and misplaced roofs/geometry). Meanwhile, the original `50 ms` `KICK_PATIENCE_MS` caused 810× `50–90 ms` slow remap stalls.
  2. **Missing async-to-sync ordering & lock (`reserved.rs`)**: `mapped_daemon` (`on_cpu == true`) waited only on `LAST_BOUNDARY` and ignored prior async `on_cpu == false` tile mappings; it also marked `mapped = true` before `wait_cpu` finished, updating the CPU tile table even on timeout; `boundary()` allocated `VALUES` without holding `TILES_SESSION_LOCK`, allowing signal value inversion.
  3. **Mixed-batch unmap/map ordering & window registration race (`direct.rs`)**:
     - `apply()` emitted `Run::Zeros` and `Run::Tiles` in ascending virtual page order, allowing a physical tile moving from a higher virtual page to a lower one to be mapped at the new address before being unmapped at the old address.
     - `back()` published `pending` tiles under `STATE` before calling `register_span()` for a newly touched 2 GiB window; a concurrent `direct::take()` consumed `pending` and silently dropped the entire `Run::Tiles` when `buffer_of(page)` returned `None`.
     - `retiled()` only checked local `shares()` before/after, missing `LOOKUP_CACHE` invalidation when a remap aliased a remote page.
- **Fix**:
  - `metal.rs`: Set `KICK_PATIENCE_MS = 10` (`KICK_STAGE_MS = 25`) and remove `KICK_AGAIN` from the default kick mask (retaining safe wakeups `KICK_HEARTBEAT | KICK_MTL4_COMMIT | KICK_SECOND_QUEUE`).
  - `reserved.rs`: Add `LAST_ASYNC_SIGNAL` so `on_cpu` waits for prior async mappings; set `mapped = true` only when `wait_cpu` returns `true`; wrap `boundary()` in `with_tiles_session`.
  - `direct.rs`: Sort `groups` in `apply()` strictly as `Run::Zeros` → non-fresh overwrites → fresh `Run::Tiles`, and clear `NO_HAZARD` on fresh groups whenever the batch contains any unmap/overwrite; pre-register 2 GiB window buffers in `back()` before publishing `pending`; check global `shared.len()` and `PART_SHARED | PART_FOREIGN` in `retiled()`.

#### Patch `0003`: Wave-Elected Atomics for Wave64-on-Wave32 `halves-meet`
- **File**: `patches/0003-fix-shader-use-wave-elected-atomics-for-Wave64-on-Wa.patch`
- **Touched crates**: `crates/victory-shader/src/emit/lower/meet.rs`, `crates/victory-gpu/src/shader_cache.rs`
- **Root Cause**:
  - `half_meet` shared memory mixed non-atomic/non-volatile loads and stores (`epoch`, `resolved`, `value`) with `dx.op.barrier(8)` (fence without group sync), risking AIR/AGX reordering and stale reads.
  - All 32 lanes of a host wave simultaneously hammered the same threadgroup atomic addresses during `meet_start` and the `meet_halves` spin loop (32× atomic bank contention and intra-wave split exits).
  - `first_meet` did not check `hi_here != 0` on empty EXEC, and `lay_out_meet` omitted the 1-dword `wave_ticket` from LDS budget validation.
- **Fix**:
  - Convert all `half_meet` shared-memory reads/writes to atomic operations (`Rmw::Add`, `Rmw::Xchg`, `Rmw::Or`).
  - Elect a single leader lane (`waveIsFirstLane` + `waveReadLaneFirst.i32`) in `meet_start` and `meet_halves` so only 1 lane per 32-lane wave publishes, spins, and updates `resolved`.
  - Align `first_meet` empty-EXEC fallback with `first_lane_across`, add `+ 1` dword for `wave_ticket` in `lay_out_meet`, and bump `halves-meet` cache keys to `v2`.

---

### How to Apply & Recommended Runtime Flags

1. **Apply patches** on top of a compatible VIctory `arm64-metal-daemon` base (`c0427674`):
   ```bash
   git am patches/0001-*.patch patches/0002-*.patch patches/0003-*.patch
   ```
2. **Run offline unit tests** (all 691 tests pass across `victory-gpu`, `victory-shader`, `victory-formats`):
   ```bash
   cargo test -p victory-gpu -p victory-shader --lib
   ```
3. **Recommended zero-flicker runtime configuration** (eliminates `VICTORY_GPU_VIEWS=1` live-memory descriptor races, Bink green-screen planes, and SHM OOM):
   - **Enable**: `VICTORY_DIRECT_MEMORY=1`, `VICTORY_DIRECT_WINDOWS=1`, `VICTORY_DIRECT_WHOLE_COMMITS=1`, `VICTORY_DIRECT_ALIASES=1`, `VICTORY_D3D12_TILES=1`, `VICTORY_D3D12_TILES_CPU_WAIT=1`, `VICTORY_D3D12_LEAN=2`, `VICTORY_D3D12_ENCODER_ORDER=d3d12`, `VICTORY_D3D12_DISPATCH_BARRIERS=d3d12`, `VICTORY_D3D12_COPY_ENCODERS=merge`, `VICTORY_CLAMP_GROUPS=1`.
   - **Keep disabled for correctness**: `VICTORY_GPU_VIEWS=0`, `VICTORY_STALE_LEFT=0`, `VICTORY_SYNC_EARLY=0`, `VICTORY_SKIP_BINK=0`, `VICTORY_BARRIER_SKIP=0`, `VICTORY_ATOMIC_RACY=0`, `VICTORY_DAEMON_FENCE_MODE=all`.

---

<a id="简体中文"></a>
## 简体中文

### GTA VI Mac 兼容性研究

本项目研究 **GTA VI 在 Apple Silicon Mac 上运行所需的图形兼容性工作**，重点是 VIctory / Wine 的 ARM64 D3D12-on-Metal 4 渲染链路。仓库公开三份 GPU 队列同步、稀疏页映射和 Wave64-on-Wave32 Shader 同步修复补丁及工程记录。

- **目标**：GTA VI 在 Apple Silicon 与 macOS 上的兼容性研究
- **技术范围**：VIctory / Wine、D3D12 转译与 Metal 4
- **仓库内容**：源码补丁与工程文档
- **当前进度**：已记录渲染器层面的修复与测试数据；尚未确认 GTA VI 在 macOS 上成功显示首帧或实现端到端游戏运行

这是非官方研究项目，不包含 GTA VI 游戏文件、游戏资产、完整 Mac 移植版或可直接运行的安装包。

### 补丁说明

本仓库整理并公开了我们在 **Apple Silicon（Apple M5 Max，macOS）** 上，针对 **VIctory**（`arm64-metal-daemon`）D3D12-on-Metal 4 渲染与同步底座完成的 **3 份原创核心修复补丁**，作为 GTA VI Mac 兼容性研究的一部分。

在 VIctory 的 ARM64 Metal 4 Daemon（`victory-metal-daemon` + `victory-d3d12` + `victory-gpu` + `victory-shader`）渲染测试中，我们通过逐帧像素级视频流检测与源码审计，定位并修复了 4 类底层缺陷：
1. **过场卡死与画面崩坏**：`10s` GPU 队列安全阀误触发 `261` 次，把仍在等 fence 的 Direct/Copy 工作强行越过栅栏提交，导致读取未就绪/脏资源；
2. **高频 50–90 ms 稀疏重映射停顿**：`TilesQueue::wait_kicked` 默认等满 `50 ms` 才唤醒，引发 `810` 次 `xmem::map_alias slow remap` 阻塞；
3. **室内双墙消失、室外错位几何体与人物服饰随机消失**：`MTL4CommandQueue` 的 `KICK_AGAIN` 在 `second_mtl4` 上静默乱序抢跑覆盖页表、`reserved.rs` 同步映射超车前序异步映射、`direct.rs` 混发 unmap/map 乱序与 2 GiB 窗口锁外注册丢页，以及 refused host copies 引发的 `24` 次 Daemon SHM OOM；
4. **Wave64-on-Wave32 `halves-meet` 共享内存竞争**：`meet.rs` 混用非原子共享内存读写与 32 lane 并发自旋风暴。

> **声明**：本仓库**仅包含原创 `.patch` 补丁文件与工程技术文档**，不包含任何第三方游戏资产、Shader 缓存或专有二进制文件。

---

### Apple M5 Max 实测对比（`1280×720`）

| 指标 / 缺陷现象 | 修复前 | 修复后 | 对应补丁 |
| :--- | :---: | :---: | :---: |
| `xmem::map_alias` 50–90 ms 慢重映射 | `810` 次 | **`0` 次** | `0002` |
| `10s` GPU 队列安全阀误触发 | `261` 次 | **`0` 次** | `0001` |
| Daemon SHM 空间耗尽（`out of SHM data space`） | `24` 次 | **`0` 次** | `0002` + `VICTORY_DIRECT_ALIASES=1` |
| 全白爆闪帧数 | `31` 帧 | **`0` 帧** | 严格同步 + `VICTORY_GPU_VIEWS=0` |
| `320×180` 像素级逐帧 A-B-A 闪烁 | `84.2%` | **`0.0%`（`0/39` 帧）** | `0002` + `VICTORY_GPU_VIEWS=0` |
| 室内缺墙 / 室外错位屋顶 / 人物服饰缺失 | 高频复现 | **彻底消除** | `0002` |
| 稳态 Metal GPU 单帧耗时（`1280×720`） | `~108 ms` | **`34.3 ms`** | 综合生效 |

---

### 三份补丁详细技术拆解

#### 补丁 `0001`：修复 `10s` 安全阀误触发导致过场错乱
- **文件**：`patches/0001-fix-gpu-prevent-premature-10s-safety-valve-misfires-.patch`
- **涉及代码**：`crates/victory-gpu/src/hold.rs`、`crates/victory-gpu/src/queue.rs`
- **根因**：
  - `Hold::force_older_than` 对 `waits.is_empty()` 的条目也会误触发；
  - `pump_unlocked` 与 `pump_work` 在排空就绪队列**之前**就先检查 `10s` 安全阀。只要提交线程出现瞬时阻塞，安全阀就会在就绪的 `queue=0`（Direct）发出 fence 信号前，强行剥离 `queue=2`（Copy）的 fence 等待并越序提交，导致渲染直接读到未就绪/脏资源。
- **修复**：
  - 在 `Hold::force_older_than` 增加 `&& !waits.is_empty()` 校验并补充单元测试 `the_valve_ignores_empty_waits`；
  - 将 `pump_unlocked` 与 `pump_work` 中的安全阀检查挪至“无就绪工作可推进时”才触发并重试一次。

#### 补丁 `0002`：根治 MTL4 稀疏页表乱序覆盖、慢重映射与窗口注册竞态
- **文件**：`patches/0002-fix-d3d12-gpu-daemon-fix-MTL4-sparse-tile-mapping-or.patch`
- **涉及代码**：`apps/victory-metal-daemon/src/metal.rs`、`crates/victory-d3d12/src/tiles/reserved.rs`、`crates/victory-gpu/src/direct.rs`
- **根因**：
  1. **`metal.rs` 的 `KICK_AGAIN` 静默页表倒挂覆盖**：`direct::apply` 同批混发异步 `!NO_HAZARD` 映射（挂在 `Direct` 队列 `waitForEvent(after)` 后）与同步 `NO_HAZARD` 映射。当 `Direct` 正常执行 `12–62 ms` 时，`KICK_AGAIN` 会把新映射扔给无依赖的 `second_mtl4` 抢跑写入页表，随后主 `MTL4CommandQueue` 才执行旧映射**把新页表倒过来覆盖回旧页表**（直接引发缺墙与错位几何体）；同时原 `50 ms` 耐心导致 810 次慢重映射。
  2. **`reserved.rs` 跨队列与信号保序漏洞**：`on_cpu == true` 仅等 `LAST_BOUNDARY`、不等前序异步映射；`wait_cpu` 超时仍更新 CPU 页表导致后续 diff 永久跳过；`boundary()` 未持 `TILES_SESSION_LOCK` 易导致 `VALUES` 信号值倒挂。
  3. **`direct.rs` 搬迁乱序、锁外注册丢页与缓存漏失效**：
     - `apply()` 按虚拟页升序发送导致高地址搬往低地址的物理页先新映后卸载（触发双挂）；
     - `back()` 先发布 `pending` 再锁外注册 2 GiB 窗口缓冲，首次触达新窗口时并发 `direct::take()` 会静默永久丢弃整段 `Run::Tiles`；
     - `retiled()` 遗漏对远端被别名共享页的 `LOOKUP_CACHE` 失效通知。
- **修复**：
  - `metal.rs`：将 `KICK_PATIENCE_MS` 降至 `10 ms`（`KICK_STAGE_MS = 25`）并从默认 kick 掩码移除 `KICK_AGAIN`，仅保留安全唤醒 `KICK_HEARTBEAT | KICK_MTL4_COMMIT | KICK_SECOND_QUEUE`；
  - `reserved.rs`：新增 `LAST_ASYNC_SIGNAL` 阻止同步 `NO_HAZARD` 映射超车前序异步映射；仅在 `wait_cpu` 返回 `true` 时提交 CPU 页表；为 `boundary()` 补齐 `TILES_SESSION_LOCK`；
  - `direct.rs`：`apply()` 严格按 `Run::Zeros` → 覆盖重映射 → `fresh` 新映射排序，含搬迁/卸载的批次清掉后续 `NO_HAZARD`；`back()` 锁前先注册 2 GiB 窗口缓冲；`retiled()` 检测全局 `shared.len()` 与 `PART_SHARED | PART_FOREIGN` 变化。

#### 补丁 `0003`：Wave64-on-Wave32 `halves-meet` 全原子化与单代表 Lane
- **文件**：`patches/0003-fix-shader-use-wave-elected-atomics-for-Wave64-on-Wa.patch`
- **涉及代码**：`crates/victory-shader/src/emit/lower/meet.rs`、`crates/victory-gpu/src/shader_cache.rs`
- **根因**：`half_meet` 共享内存混用普通非原子 load/store 与仅 fence 的 `dx.op.barrier(8)`；且 32 个 lane 在自旋循环里并发猛砸同一 threadgroup 原子地址，造成 32× 原子竞争风暴与波内分裂退出。
- **修复**：
  - 将 `epoch`、`resolved`、`value` 全部改为原子操作；
  - 在 `meet_start` 与 `meet_halves` 中通过 `waveIsFirstLane` + `waveReadLaneFirst.i32` 选举单条代表 lane 执行发布与自旋；
  - 对齐 `first_meet` 空 EXEC 回退语义，在 LDS 预算中补齐 `wave_ticket`（+1 dword），并将 `halves-meet` 缓存键升级至 `v2`。

---

### 合入方法与推荐稳定运行参数

1. **在兼容的 VIctory `arm64-metal-daemon` 基线（`c0427674`）上一键合入**：
   ```bash
   git am patches/0001-*.patch patches/0002-*.patch patches/0003-*.patch
   ```
2. **离线单元测试验证**（`victory-gpu` / `victory-shader` 全部通过）：
   ```bash
   cargo test -p victory-gpu -p victory-shader --lib
   ```
3. **推荐无闪烁稳定运行开关**（同步消除 `VICTORY_GPU_VIEWS=1` 活内存描述符竞态、Bink 绿屏与 Daemon SHM OOM）：
   - **建议开启**：`VICTORY_DIRECT_MEMORY=1`、`VICTORY_DIRECT_WINDOWS=1`、`VICTORY_DIRECT_WHOLE_COMMITS=1`、`VICTORY_DIRECT_ALIASES=1`、`VICTORY_D3D12_TILES=1`、`VICTORY_D3D12_TILES_CPU_WAIT=1`、`VICTORY_D3D12_LEAN=2`、`VICTORY_D3D12_ENCODER_ORDER=d3d12`、`VICTORY_D3D12_DISPATCH_BARRIERS=d3d12`、`VICTORY_D3D12_COPY_ENCODERS=merge`、`VICTORY_CLAMP_GROUPS=1`；
   - **建议保持关闭**：`VICTORY_GPU_VIEWS=0`、`VICTORY_STALE_LEFT=0`、`VICTORY_SYNC_EARLY=0`、`VICTORY_SKIP_BINK=0`、`VICTORY_BARRIER_SKIP=0`、`VICTORY_ATOMIC_RACY=0`、`VICTORY_DAEMON_FENCE_MODE=all`。
