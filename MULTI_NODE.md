# MULTI_NODE.md — timing-qemu/ (timing fork)

This file documents what this QEMU fork (the **timing** binary, `vanilla-qemu-system-aarch64` once staged) contributes to QFlex multi-node and how it leans on the other submodules. The cross-cutting overview is in [../MULTI_NODE.md](../MULTI_NODE.md). Read that first if you haven't.

For this submodule's general context (role, build, layout) see [CLAUDE.md](CLAUDE.md).

## What this submodule contributes to PDES

- **Compiles the PDES code from [../qemu-pdes/](../qemu-pdes/)**, like [../fw-qemu/](../fw-qemu/): same singleton `PDESEngine`, same `PDESWWT`, same wire format, same shm naming, by construction.

- **Provides virtual time during phase 4 (timing) — but the clock source is not icount.** Time-discipline args here are the bare `-icount shift=0,align=off,sleep=off` (no quantum / check_period — see `quantum_args()` in [../commands/qemu.py](../commands/qemu.py)), and the actual ns-per-tick comes from **Flexus's cycle count** via the middleware `tick` callback. PDES asks "what time is it?"; the answer ultimately came from [../flexus/](../flexus/) through [middleware/](middleware/). This is *the* multi-node distinction between the two forks — same PDES, different clock source.

- **Honours pause/resume from PDES.** When WWT decides this node has run past a sync boundary, the engine asks the middleware to pause; the middleware pauses both QEMU's main loop and Flexus. The hooks for this are in `softmmu/icount.c` (around line 101 — the `CONFIG_LIBQFLEX`-guarded path that lets icount accumulate from Flexus rather than self-update) and in `softmmu/vl.c` (the `libqflex_init`/`snapvm_init` startup at lines 3732/3737).

- **`snapvm-external` is the per-node CPU+memory checkpoint mechanism** that participates in distributed snapshots — file-based, bypassing QEMU's internal block-device-internal snapshot path. Wired in via [middleware/snapvm-external/](middleware/snapvm-external/) when `--enable-snapvm-external` is set.

## How this submodule uses the other submodules

- **[middleware/](middleware/)** (sub-submodule) — embedded into the build via `subdir('middleware')` ([meson.build](meson.build)) when `--enable-libqflex` and `--enable-snapvm-external` are set. The middleware is what:
  - turns Flexus's `tick` callback into the value PDES reads as virtual time, and
  - exposes `pause`/`resume`/`is_paused` (in `FLEXUS_API_t`) so PDES can halt the timing model.

- **[../flexus/](../flexus/)** — `dlopen`'d via the middleware ([middleware/libqflex/libqflex-module.c](middleware/libqflex/libqflex-module.c)). Flexus *is* the clock source. Flexus implements pause/resume/is_paused so PDES can stall it on a sync boundary.

- **[../fw-qemu/](../fw-qemu/)** — the other fork. Both compile the PDES sources from [../qemu-pdes/](../qemu-pdes/), so FW and timing cannot drift apart on the wire format or sync protocol.

- **[../WormCache/](../WormCache/)** — loaded here too (`-plugin ../../lib/libworm_cache.so -libqflex`, `mode=timing`), but only to record the bx_* statistics and ASID snapshots that `collect.py` turns into `timing.csv`; the long-term warming it does in fw-qemu is not repeated. The FW checkpoints are loaded via `snapvm-external` at the start of each sampling unit.

## Phase-specific PDES invocation

The timing fork is launched per sampling unit (or per partition of sampling units) by the run scripts produced during the partition phase. Time-discipline args:

```
-icount shift=0,align=off,sleep=off
```

The MNQ on each link is its `latency_ns`; `quantum_size` never reaches the timing phase. The PDES backend wiring (`-netdev pdes,…` + the matching guest NIC) comes from the same `setup_nic_args()` ([../commands/config.py](../commands/config.py)) that fw-qemu uses, so per-link config is identical.

## See also

- [../MULTI_NODE.md](../MULTI_NODE.md) — the comprehensive cross-cutting overview.
- [../qemu-pdes/](../qemu-pdes/) — the PDES sources both forks compile.
- [../fw-qemu/MULTI_NODE.md](../fw-qemu/MULTI_NODE.md) — the FW fork; FW-phase clock source.
- [middleware/MULTI_NODE.md](middleware/MULTI_NODE.md) — pause handshake and Flexus `tick` → virtual time (lives inside this submodule).
- [../flexus/MULTI_NODE.md](../flexus/MULTI_NODE.md) — the cycle-count clock that drives PDES in the timing phase.
- [../WormCache/MULTI_NODE.md](../WormCache/MULTI_NODE.md) — the FW plugin that produces the checkpoints `snapvm-external` ingests.
