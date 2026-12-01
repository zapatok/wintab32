# Shim latency

What the shim adds between the kernel and the Qt message queue, measured —not estimated—, and
what was decided with the numbers.

The full path is:

```
tablet → HID → evdev (/dev/input/event20) → shim reader thread → context queue
        → PostMessage(WT_PACKET) → Qt thread → QTabletEvent → Harmony engine
```

Two stretches are measured here:

- `d_shim_us` = `t_post − t_read`: the time the shim takes from pulling the packet out of
  `ReadFile` until it publishes it with `PostMessage`.
- `d_visible_us` = `t_post` of the message that **really** carries it − `t_read`. If the
  packet was coalesced with others, that message is later; without this, the coalesced
  packets would look instantaneous.

What happens after Qt (Harmony engine) is not measured: it would require instrumenting the app.

Measured build: `dist/wintab32.dll` 369 226 B (including the `/sys/class/input` enumeration)
for the host, and 365 572 B for the bench tables; both include `wtmetrics.c`.

## How to enable it

Everything is off by default; without `WT_METRICS` the hot path does not pay even one
`QueryPerformanceCounter` (only the `if` of `wtm_on()`, which reads an already loaded variable).

| Variable | Effect |
|---|---|
| `WT_METRICS=/path.csv` | Turns the meter on and sets the CSV (`/tmp/x` is translated to `Z:\tmp\x`). |
| `WT_METRICS_LEVEL=1` | Summary only: `packets,posts,coalesced,level,elapsed_us`. |
| `WT_METRICS_LEVEL=2` | One row per packet (default when `WT_METRICS` is present). |
| `WT_COALESCE=1` | Coalesces: one `WT_PACKET` per burst instead of one per packet. **Off.** |
| `WT_COALESCE_MS=4` | Coalescing window in ms. |
| `WT_POS_CACHE=1` | Queries the pointer position once per burst. **Recommended.** |

The CSV is written in `DLL_PROCESS_DETACH`, that is **when the app closes**, not while you draw.

Columns: `n, epoch_us, t_ev_us, t_read_us, t_post_us, d_kernel_us, d_shim_us, queue,
posted, dropped`. `posted=0` = coalesced into a later message (its `d_shim_us` is 0, and
that is why the analyzer computes `d_visible_us`). `t_ev_us=0` = the node does not report a
timestamp, like the bench FIFO.

## Exact commands

Bench (container: FIFO with synthetic events, Wine 8, Xvfb; no real tablet):

```bash
./build.sh
WT_METRICS=/tmp/wt.csv SECONDS_RUN=8 ./run_wine_test.sh
WT_POS_CACHE=1 WT_METRICS=/tmp/wt-cache.csv SECONDS_RUN=8 ./run_wine_test.sh
WT_COALESCE=1 WT_METRICS=/tmp/wt-coal.csv SECONDS_RUN=8 ./run_wine_test.sh
python3 tools/wtmetrics.py /tmp/wt.csv --per-second
```

Real tablet, without opening Harmony:

```bash
WT_METRICS=/tmp/wt.csv ./probar_shim.sh 10
python3 tools/wtmetrics.py /tmp/wt.csv
```

Real tablet, drawing in Harmony (the case that matters):

```bash
./tools/medir_latencia.sh                # opens Harmony, draws ≥10 s, closes
./tools/medir_latencia.sh --coalesce     # the other half of the A/B
```

## Measured results

### Cost per packet (bench, 8 s, bursts of ~40 events per `ReadFile`)

| configuration | per packet p50 | p95 | `d_shim` p50 | p95 | msg/s |
|---|---|---|---|---|---|
| default (`WT_POS_CURSOR=1`) | **173 µs** | 240 µs | 1.352 ms | 2.720 ms | 173.0 |
| `WT_POS_CACHE=1` | **8 µs** | 13 µs | 0.274 ms | 0.729 ms | 173.3 |
| `WT_POS_CURSOR=0` (no pointer position) | 8 µs | 78 µs | 0.075 ms | 0.517 ms | 173.3 |

The cost per packet comes from `t_post[k] − t_post[k−1]` within the same burst, so
it does not drag the rest of the burst along. The difference between the first and the third row
is a single call: `GetCursorPos()`, one round-trip to X per packet.

**Conclusion:** the pointer position costs ~20× more than everything else together, and it is
queried 40 times per burst to obtain the same value. `WT_POS_CACHE=1` queries it
once per burst: same coordinates (the pointer does not move by itself between two consecutive
`ReadFile` calls) and the cost goes back to 8 µs. With the default mode, the last sample of a
burst of 40 arrives ~7 ms late; with the cache, ~0.3 ms.

### Does the shim add less than 1 ms?

With the recommended configuration (`WT_POS_CACHE=1`), **yes**: `d_visible` p95
**0.729 ms** and p99 **0.792 ms** per burst, that is ~8 µs per packet.

With the current default (no cache), **no**: p95 **2.720 ms** and p99 **3.531 ms**, and all the
excess is `GetCursorPos()`. That is why the recommendation below is to enable `WT_POS_CACHE`
in the launcher while there is no host measurement.

### Message coalescing (`WT_COALESCE`)

| configuration | rows | posted | msg/s | `d_visible` p50 | p95 | p99 | max |
|---|---|---|---|---|---|---|---|
| no coalescing | 1386 | 1386 | 173.0 | 1.352 ms | 2.720 ms | 3.531 ms | 15.629 ms |
| `WT_COALESCE=1` | 1386 | 193 | 24.1 | 2.520 ms | 5.277 ms | **243.527 ms** | 244.465 ms |
| `WT_COALESCE=1 WT_POS_CACHE=1` | 1386 | 104 | 13.0 | 0.519 ms | 1.271 ms | **249.767 ms** | 250.240 ms |

The delivered packets do not go down (1386 in all three), but coalescing **adds a wait
queue**: the last stretch of a burst is published only when the next event
arrives. On the bench that is up to 244 ms (the generator pauses between passes); in
a real stroke it is the gap between two movements.

**Conclusion: coalescing stays off.** The reason for the assignment was the pressure on
the message queue, and that pressure does not exist: the queue never went past 43 of 128 packets and
`dropped` was 0 in every run, also with the pen at a synthetic 200 Hz. Trading
1.5 ms of latency per burst for 3–240 ms of queue does not pay off. If some day Harmony looks
msg-bound (it would show in `queue` growing and `dropped > 0`), the flag is already there and this
paragraph is the measurement of what it costs.

### Probe against the bench, 5 s, DLL installed in the prefix

881 rows, 175.8 pkt/s, max queue 43, 0 dropped, `d_shim` p50 0.976 ms / p95 1.992
/ p99 8.029 / max 9.171 ms. Per second:

```
  0s   180 pkt   180 msg   8.029 ms   34
  1s   155       155       1.968 ms   40
  2s   168       168       1.817 ms   40
  3s   168       168       1.903 ms   35
  4s   168       168       2.026 ms   43
  5s    42        42       1.823 ms   41
```

The spike of the first second is the startup (first `GetCursorPos` + context creation).

### With the meter off

Same build, without `WT_METRICS`: 1403 packets, 20 pressure levels 0..996, no CSV.
The behavior is the previous one; the meter only costs an `if`.

## Measured on the host (Bazzite, wine-11.20 staging, Harmony open)

Two runs drawing for real, roughly the same drawing, 24 s each:

| run | rows | pkt/s | msg/s | max queue | dropped | `d_shim` p50 | p95 | p99 | `d_kernel` p50 | p95 | p99 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| `WT_POS_CACHE=1` (the launcher) | 3025 | 127.3 | 127.3 | 67 | 0 | **4 µs** | **9 µs** | 96 µs | 41 µs | **60 µs** | 130 µs |
| `WT_POS_CACHE=0` | 3243 | 131.1 | 131.1 | 52 | 0 | **5 µs** | **10 µs** | 99 µs | 42 µs | **60 µs** | 133 µs |

The first thing that stands out: **the cache changes nothing on the host**. The difference
we measured on the bench (173 → 8 µs) was from Xvfb: there `GetCursorPos()` was a
socket round-trip to a remote X server inside the container. Against XWayland, the
query is already served from local state and costs the same as everything else.
`WT_POS_CACHE` stays in the launcher because it does not get in the way, but **it is not what fixed
the stroke**: what fixed it was reading the pointer position (`WT_POS_CURSOR`) and filtering
the synthesized mouse (`WT_MOUSE_BLOCK`).

Real per-packet breakdown, with the tablet at 133 Hz (7.5 ms between packets):

```
kernel (event timestamp) --60 µs (p95)--> ReadFile --9 µs (p95)--> PostMessage
```

That is, **~70 µs in total at p95** from when the kernel stamps the event until the
message is in the Qt queue: less than **1 %** of the interval between packets. The shim is not
the bottleneck, and there is nothing left to optimize there.

Details that confirm there is no pressure:

- `pkt/s` = `msg/s` in both runs: there is no coalescing, and the rate (127–133) is
  exactly the Intuos PT S 2 report rate, so no sample is lost.
- `dropped` = 0 and the queue spends 99 % of the time between 1 and 8 of 128.
- The queue peaks (67 and 52) and the `d_shim` jumps (0.09–0.3 ms) fall in the last
  two seconds, when the app is saving and closing; there the Qt thread does not drain.
- The isolated maxima (12.6 ms of `d_shim`, 102 ms of `d_kernel`) are from startup and
  shutdown, not from the stroke: in the drawing window the distribution is flat.

### How far it can go

From the DLL everything is already there: the measurable stretch adds up to 70 µs. What remains below the eye
is the trip `PostMessage → QTabletEvent → Harmony engine → compositor frame`, which
is not measured from the shim and which on Wayland costs at least one frame (16.7 ms at 60 Hz). That
is the "normal pen delay" that is felt while drawing and **cannot be reduced without patching
Qt or the compositor**, which is outside the agreed scope.

To go further on that side the app would have to be instrumented: either an own Qt with
`QElapsedTimer` in `QWindowsTabletSupport::translateTabletPacketEvent`, or measure the
interval between `WT_PACKET` and the repaint with a high-speed capture. Neither of
the two is a DLL.

## How to reproduce it

```bash
cd ~/dsh-sandbox/workspace/tb/wintab
./tools/medir_latencia.sh          # draws 20-30 s and closes Harmony
WT_POS_CACHE=0 ./tools/medir_latencia.sh
```

## Limits of this measurement

- The bench is a FIFO with synthetic events: no kernel timestamps (`d_kernel_us` cannot
  be measured there) and no real HID latency.
- Xvfb + `llvmpipe` exaggerate scheduler queues; the bench p99 are not the host
  ones. The absolute `GetCursorPos` values are also from Xvfb.
- The Qt → Harmony engine stretch is not measured.
- The bench bursts are ~40 events; with the real tablet the size depends on the
  kernel and on the pen rate, and the cost per packet is distributed differently.
- The figures vary between runs (±20 % in this container with Xvfb); what holds
  is the order of magnitude and the proportion between configurations.
