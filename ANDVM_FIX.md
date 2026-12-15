# Fix: nested PID namespace (AndVM / GSI) — init not at PID 1

## Symptom

`NyaZygisk v2.7` fails to arm on an AndVM GSI (Android 16, kernel `5.4.0-andvm-umk`):

```
zygisk-core64: attaching to pid 1 in init_agent mode
zygisk-core64: attempting trace_seize on PID 1
zygisk-core64: PTRACE_SEIZE failed (errno: 3) failed with 3: No such process
zygisk-core64: cannot enter init ptrace backend after: bootstrap 0x100 exited with 1
/data/adb/zygisksu/.abort_msg: ❌ Failed to inject init
module.prop: [Monitor: OK, NyaZygisk 64-bit: NO]
```

`init_agent=0` does not help: the ptrace fallback also seizes PID 1 and gets `ESRCH`.

## Root cause

On this device `/proc` is virtualized over a nested PID namespace. Two `init` entries appear
(`1` and `22636`), `/proc/1/status` reports `Pid: 1`, but the kernel task number readable from
`/proc/1/stat` field 1 is `22636`:

```
1     (init) S 22589 22636 ...     <- /proc/1/stat
22636 (init) S 22589 22636 ...     <- /proc/22636/stat (same task)
27075 (main) S 22636 ...           <- zygote64, ppid 1 in status, 22636 in stat
```

`PTRACE_SEIZE` / `PTRACE_INTERRUPT` / `PTRACE_DETACH` accept the kernel pid, not the
namespace-local `1`, so `1` returns `ESRCH`. Hooking the real pid works:
`zygisk-ptrace64 trace 22636 --init-agent` → `successfully attached and injected into PID: 22636`.

Upstream hardcodes `1` in ~20 call sites of `zygiskd` (ptrace bus, bridge mapping checks, tracer
spawn, status output, bridge credential checks).

## Change

* `zygiskd/src/monitor/proc_utils.rs`: added `init_pid()` (reads `/proc/1/stat` field 1, falls back to `1`)
  and `is_init_pid(pid)`.
* `ptrace_bus.rs`, `mod.rs`, `stage.rs`, `ctl.rs`, `init_bridge.rs`: all init-target call sites now use
  `init_pid()` / `is_init_pid()`.
* Behaviour on a normal device is unchanged (`init_pid() == 1`).
* `libzygisk.so`, `zygisk-ptrace64`, `libsys_bridge.so` are untouched — the C++ tracer already takes the
  target pid as an argument.

## Build

Requires Android SDK 37 + NDK 27.2 + Rust (see upstream CI) or simply:

```
git clone --recursive https://github.com/ttwyce/NyaZygisk-andvm.git
cd NyaZygisk-andvm
./gradlew :module:assembleRelease
```

## Verify on device

```
su -c 'zygisk-ptrace64 status'          # monitor_socket=alive, init_tracer_pid!=0
su -c 'grep -i nyazygisk /data/adb/modules/zygisksu/module.prop'  # NyaZygisk 64-bit: YES
```
