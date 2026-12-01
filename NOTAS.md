# Native wintab32 for Harmony 25 · Wayland · Wine

WinTab 1.4 shim as an x86-64 PE DLL that reads the tablet from `/dev/input` and
installs as a *native override* in the prefix. No X11, no patching Wine, no
touching `HarmonyPremium.exe`.

## Status in one line

**It works on the host.** Harmony 25 draws with variable pressure under Wayland
(KDE, Wine 11.20 Staging), with a single cursor and no alternating between pen and mouse.
What remains is the compositor's normal delay when forwarding the pen to the pointer: the stroke
and the cursor move together, they only arrive a little late.

Evidence: real tablet with 962 packets and 64 distinct pressures (0–1023),
`WTGetW pktData=0x1fe4` —exactly Qt's mask—, `WTQueueSizeGet = 128`,
a single `WTOpenW` per run, and the pressure stroke confirmed by the user
on screen. Details: `docs/harmony25-lapiz-presion.md`.

> **Finding that changed the design:** Qt 6.4.2 **does not use WinTab** unless
> WM_POINTER is disabled, and Wine **strips** the `QT_*` variables from the environment. Both
> things are solved and verified (sections 2 and 7). Without this, not even the
> best shim in the world would load.
>
> **Second finding:** under XWayland the pen arrives **twice** (tablet and
> synthesized mouse). While the two positions differ, Harmony alternates pen and
> mouse within the same stroke. The fix is in 9.3–9.5.

---

## 1. Why it did not work (diagnosis closed)

Wine's `wintab32` builds its device table with `XListInputDevices`
(XInput 1). Under Wayland, XWayland only answers with virtual pointers:

```
wintab32:load_tablet_info XListInputDevices reports 12 devices
Device 0: Virtual core pointer
Device 4: xwayland-pointer:11
Device 7: xwayland-keyboard:11
```

None of them is the tablet → zero devices → `WTOpen` cannot create a context →
Qt never receives `QTabletEvent` → Harmony draws with a flat stroke. The hardware and
the kernel are fine (`ABS_PRESSURE` 0–2047, 838 samples in 10 s).

Qt 6.4.2 **only** speaks WinTab on Windows (`QWindowsWinTab32DLL`); it does not use
WM_POINTER or Windows Ink. That is why the solution is to give it a WinTab that does not
depend on X.

## 2. The second reason: Qt prefers WM_POINTER

`qwindowsintegration.cpp` (Qt 6.4.2, lines 224-226):

```cpp
if (m_context.initPointer(m_options))
    QCoreApplication::setAttribute(Qt::AA_CompressHighFrequencyEvents);
else
    m_context.initTablet();
```

And `initPointer()` only fails if the `DontUseWMPointer` option was requested
(`qwindowscontext.cpp:297-304`). That is: **by default Qt never calls
`QWindowsTabletSupport::create()`**, never does `LoadLibrary("wintab32")` and
the whole `QWinTabPointingDevice` class stays dead. The option is called
`nowmpointer` and is passed to the platform plugin:

- `qt.conf` next to the .exe: `[Platforms] WindowsArguments = nowmpointer` ✅
- argument: `HarmonyPremium.exe -platform windows:nowmpointer` ✅
- variable `QT_QPA_PLATFORM=windows:nowmpointer` ❌

The variable does not work because **Wine filters the `QT_*` variables** when it builds
the Windows process environment. Verified:

```
$ QT_QPA_PLATFORM=windows:nowmpointer WT_LOG='C:\wt.log' FOO=bar \
    wine cmd /c "echo A=[%QT_QPA_PLATFORM%] B=[%WT_LOG%] C=[%FOO%]"
A=[%QT_QPA_PLATFORM%]  B=[C:\wt.log]  C=[bar]
```

`QT_QPA_PLATFORM` arrives literally (it does not exist in the process); `WT_LOG` and `FOO`
do. That is why `instalar.sh` writes **qt.conf** and does not trust the environment.

## 3. What this shim does

- Exports the WinTab API (46 symbols) and resolves everything from `/dev/input/eventN`.
- Opens the node, does `EVIOCGNAME`/`EVIOCGABS` for the real ranges and starts a reader
  thread with `poll(2)`; on every `SYN_REPORT` it emits a packet.
- Converts `ABS_X/Y`, `ABS_PRESSURE` (0–2047), `BTN_TOUCH`, `BTN_STYLUS`,
  `BTN_STYLUS2`, `BTN_TOOL_PEN/RUBBER` to `pkX/pkY/pkNormalPressure/pkButtons/
  pkCursor`, with a configurable pressure scale.
- Keeps one queue per context and notifies with `PostMessage` (`WT_PACKET`,
  `WT_PROXIMITY`), the same as Wine's `wintab32`.
- Reconnects by itself if the tablet is disconnected; if there is no tablet, `WTInfo`
  answers with default ranges and the app starts anyway (the mouse is not touched).
- Logs every invoked export to `C:\wt.log` (`WT_LOG`, `WT_LOG_LEVEL`).

The syscalls are direct (`openat`, `read`, `poll`, `ioctl`) via the x86-64
`syscall` instruction, not `msvcrt`/`kernel32`: that way we do not depend on Wine's path
translation or on `/dev/input` being visible as `Z:\`.

## 4. Phase 0 — what the app really calls

The names were resolved **statically** in the binary Harmony uses:
`platforms/qwindows.dll` contains the `QWinTabPointingDevice` class and resolves
exactly nine symbols through `GetProcAddress` (there is no static import of
`wintab32.dll` in the exe or in the DLLs of the `bin` tree):

`WTInfoW`, `WTOpenW`, `WTClose`, `WTEnable`, `WTOverlap`, `WTPacketsGet`,
`WTGetW`, `WTQueueSizeGet`, `WTQueueSizeSet`.

Sequence (Qt 6.4.2 `qwindowstabletsupport.cpp` + bench capture):

| # | Call | When | Arguments | What it expects | This shim |
|---|---------|--------|------------|------------|-----------|
| 1 | `WTInfoW(WTI_INTERFACE, IFC_WINTABID, NULL/ptr)` | init | — | size and name | 52 B `"ToonBoom Linux WinTab 1.0"` |
| 2 | `WTInfoW(WTI_DEFSYSCTX, 0, &lc)` | init | `lc` 212 B | system context | 212 B, `lcInExt` = real range |
| 3 | `WTOpenW(hwndDummy, &lc, TRUE)` | init | `CXO_MESSAGES|CXO_CSRMESSAGES`, `lcPktData=0x1FE4`, `lcPktMode=0`, `lcOutExtY=-lcInExtY` | HCTX | valid context + 1 proximity packet if the pen is near |
| 4 | `WTQueueSizeGet(ctx)` | init | — | 128 | 128 |
| 5 | `WTQueueSizeSet(ctx, 128)` | if ≠128 | 128 | TRUE | TRUE (realloc) |
| 6 | `WTGetW(ctx, &lc)` | on cursor change | — | `lc.lcDevice` | `lcDevice=0`, rest of the context |
| 7 | `WTInfoW(WTI_DEVICES+dev, DVC_NPRESSURE)` | same | — | `axMin/axMax` | 0 / 1023 |
| 8 | `WTInfoW(WTI_DEVICES+dev, DVC_TPRESSURE)` | same | — | same | 0 / 1023 |
| 9 | `WTInfoW(WTI_DEFCONTEXT, 0, &lc)` | same | — | `lcInExtX/Y` | real range of the device |
| 10 | `WTInfoW(WTI_CURSORS+cur, CSR_TYPE/PHYSID/SYSBTNMAP)` | cursor change | `cur` ∈ 0..2 | type 0x0802 = stylus | 0x0802, physid 1, map 1/4/2 |
| 11 | `WTInfoW(WTI_DEVICES, DVC_ORIENTATION, AXIS[3])` | constructor | — | `axResolution≠0` = tilt available | 0 ⇒ no tilt (we do not have it) |
| 12 | `WTEnable(ctx, TRUE)` + `WTOverlap(ctx, TRUE)` | on window activation | — | TRUE | TRUE |
| 13 | `WTPacketsGet(ctx, 128, buf)` | per `WT_PACKET` | buffer of 128×44 B | number of packets | packets in pktdef order |
| 14 | `WTPacketsGet(ctx, 1, &p)` | on proximity enter | — | 1 packet | 1 (pushed by `WTOpen`/enter) |
| 15 | `WTClose(ctx)` | on close | — | TRUE | TRUE |

### Confirmed with the real Harmony 25 binary

Running `HarmonyPremium.exe` (the patched one, without modifying it) with the shim
installed and `qt.conf` with `nowmpointer`, `C:\wt.log` recorded this — it is the
real sequence, not a deduction:

```text
=== wintab32 shim start 2026-11-02 21:14:04 pid=32 level=2 ===
[  3817.531 tid=  36] shim init: ToonBoom Linux WinTab 1.0
[  3817.531 tid=  36] evdev: using /dev/input/event20 name="(unnamed)"
                       x=0..15200 y=0..9500 pressure=0..2047 -> 0..1023
[  3817.532 tid=  36] WTInfoW(cat=4 idx=0 out=000000000011b0b0) -> 212
[  3817.532 tid=  36] WTOpenW name="ToonBoom Linux WinTab System" options=0x000d
                       pktData=0x1fe4 moveMask=0x1fe4 rate=100 dev=0
                       in=(0,0,0)+(15200,9500,0) out=(0,0,0)+(15200,-9500,0)
[  3817.532 tid=  36] WTOpenW(hwnd=0000000000010058) -> ctx=00000000086b06f0 enabled=1
[  3817.532 tid=  36] WTQueueSizeGet(00000000086b06f0) -> 128
[  3817.532 tid=  36] WTInfoW(cat=100 idx=17 out=000000000011b190) -> 48
[  3818.528 tid=  36] WTEnable(00000000086b06f0, 1) -> 1
[  3818.528 tid=  36] WTOverlap(00000000086b06f0, 1) -> 1
```

Reading:

- `cat=4` = `WTI_DEFSYSCTX`, `cat=100 idx=17` = `WTI_DEVICES + DVC_ORIENTATION`
  (48 B = 3 × `AXIS`): the Qt constructor asking for tilt, exactly that.
- `pktData = 0x1FE4` is **exactly** Qt's `PACKETDATA` mask
  (`PK_X|PK_Y|PK_BUTTONS|PK_NORMAL_PRESSURE|PK_TANGENT_PRESSURE|PK_ORIENTATION|
  PK_CURSOR|PK_Z|PK_TIME`). It confirms that Harmony uses the standard Qt and that the
  44 B layout of section 5 is the correct one.
- `options=0x000d` = `CXO_SYSTEM|CXO_MESSAGES|CXO_CSRMESSAGES`.
- `WTGetW` and `CSR_TYPE/PHYSID/SYSBTNMAP` do not appear yet: Qt asks for them
  when the pen **enters proximity**. In the container there is no pen, so
  that stretch is left for the host log (section 10).

If on the host the log does not show `WTOpenW`, the app is disabling WinTab on
its own (the symbol `?setWinTabEnabled@BUIAPP_Application@@QEAAX_N@Z` exists
in `ToonBoomBaseUiApplication.dll`): it has to be enabled in the Harmony
preferences.

## 5. ABI: the details that decide whether there is pressure

**44-byte packet.** The order is fixed by `pktdef.h` (context, status, time,
changed, serial, cursor, buttons, x, y, z, pressure, tangent pressure,
orientation, rotation) and Qt's mask is
`PK_X|PK_Y|PK_BUTTONS|PK_NORMAL_PRESSURE|PK_TANGENT_PRESSURE|PK_ORIENTATION|PK_CURSOR|PK_Z|PK_TIME`:

| offset | field |
|---|---|
| 0 | `pkTime` |
| 4 | `pkCursor` |
| 8 | `pkButtons` |
| 12 | `pkX` |
| 16 | `pkY` |
| 20 | `pkZ` |
| 24 | `pkNormalPressure` |
| 28 | `pkTangentPressure` |
| 32..43 | `pkOrientation` (3×int) |

Verified by compiling `pktdef.h` with mingw: `sizeof(PACKET)=44`, `pkX@12`,
`pkNormalPressure@24`. If the order is wrong, Qt reads garbage and the stroke comes out
flat even when the pressure arrives correctly.

**Pressure.** Qt computes
`p = pkNormalPressure / (maxPressure - minPressure)` **only if `pkButtons != 0`**
and the cursor is pen or eraser. Hence the two conditions:
`pkButtons` with bit 0 set while the tip touches, and
`DVC_NPRESSURE.axMax = 1023`. The shim normalizes 0–2047 → 0–1023
(`WT_PRESSURE_MAX` to change it).

**Coordinates.** Qt **ignores** `lcOut*`: it uses `lcInExt` from the **DEFCONTEXT** and
maps the device range to the virtual desktop. That is why the shim returns
raw device coordinates (0..15200 / 0..9500 on the Intuos PT S 2) and declares
those same ranges. Wine does the same (`x11_wintab.c` assigns `axis_data`
directly).

**Proximity.** `WT_PROXIMITY = 0x7FF5` (not 0x7FF1), `wParam`=serial,
`lParam`= `MAKELPARAM(enter,enter)`; Qt checks `LOWORD(lParam) != 0` and on that
message it calls `WTPacketsGet(ctx,1,&p)`, so **there has to be a packet in
the queue** or the cursor is not registered.

**Mode.** If, when the pen comes down, the computed position is more than 20 px from the
mouse, Qt switches to `MouseMode`: it uses the mouse position and **keeps the
pressure**. That is acceptable, but if the stroke appears offset, that is the reason.

## 6. Build

```bash
sudo apt install mingw-w64        # Debian/Ubuntu inside the container
./build.sh                        # -> dist/wintab32.dll
```

`build.sh` does not need Wine: it is `x86_64-w64-mingw32-gcc -shared` with
`wintab32.def`.

## 7. Install / uninstall

```bash
./instalar.sh --todo              # everything, including the udev rule (asks for sudo once)
./instalar.sh                     # without udev: DLL + override + qt.conf
./desinstalar.sh
```

`instalar.sh` does four things:

1. backs up the builtin to `system32/wintab32.dll.wine-builtin` (once) and
   copies the shim to `system32/wintab32.dll`;
2. writes `HKCU\Software\Wine\DllOverrides\wintab32 = native` in the prefix
   (persistent and **without touching** `~/.local/share/applications/harmony25.desktop`);
3. creates (or extends) **`qt.conf` next to `HarmonyPremium.exe`** with
   `[Platforms] WindowsArguments = nowmpointer`. Without this Qt does not load wintab32
   (section 2). In this installation the exe is **inside the prefix**:
   `$PREFIX/drive_c/Program Files/ToonBoom/Harmony25/win64/bin` — that is the
   first place it looks; if that fails, it tries the `BIN=` of the wrapper
   `~/.local/bin/harmony25`, the `Exec=` line of the `.desktop` and a bounded
   search. The directory can be passed as the 2nd argument. It leaves a copy in
   `qt.conf.antes-shim` if one already existed;
4. when done it runs **`verificar.sh`** (self-diagnosis, read-only) and
   warns if the `input` group is missing or if the node is not readable.

### `verificar.sh` — self-diagnosis

```bash
./verificar.sh            # or ./verificar.sh /path/to/prefix
```

It installs nothing: it checks the five things that have really failed in this
project and, when something fails, it prints the exact command that fixes it.

| check | real incident it covers |
|---|---|
| the `system32` DLL is the shim (it looks for the ASCII export `WTShimInfo`) | the builtin was installed, or an old DLL was left behind |
| `wintab32=native` in `user.reg` | override lost when the prefix was recreated |
| `qt.conf` with `nowmpointer` next to the `.exe` | Qt 6.4.2 prefers WM_POINTER and does not load wintab32 |
| the pen node can be opened | permission lost (ACL, `input` group, udev rule) |
| the `wt.log` of the last run says `evdev: using …` | node number changed, or the app did not open a context |

Example output on a healthy machine:

```
1) DLL installed
  ok     it is the shim (369226 bytes)
  ok     matches dist/ (369226 bytes)
2) native override in the registry
  ok     wintab32=native
3) qt.conf next to the .exe
  ok     …/win64/bin/qt.conf has windows:nowmpointer
4) pen node in /dev/input
  ok     /dev/input/event21 readable ("Wacom Intuos PT S 2 Pen")
5) last Harmony run
  ok     evdev: using /dev/input/event21 … pressure=0..2047 -> 0..1023
```

It only reports: it never writes to the prefix or to `/dev`. It exits with 0 if everything is
fine and 1 if there is any FAIL.

Manual equivalent: `WINEDLLOVERRIDES="wintab32=n"` when launching (or `winecfg` →
Libraries → `wintab32` → *Native*) **plus** `qt.conf`, or `-platform
windows:nowmpointer` on the command line.

## 8. Permissions on `/dev/input`

The node is `root:input 0660`; without access the shim reads nothing (it says so in the log:
`evdev: no tablet device found`). Two options:

```bash
# A) group (recommended, survives reboots)
sudo usermod -aG input daniel       # and log in again
#    (while you do not log out, the old group is still active: use option C)
# C) immediate test without relogin (lost on reboot)
sudo setfacl -m "u:daniel:r" /dev/input/event20

# B) udev rule with an ACL for the session user
sudo tee /etc/udev/rules.d/99-wacom-uaccess.rules >/dev/null <<'EOF'
SUBSYSTEM=="input", KERNEL=="event*", ATTRS{name}=="Wacom Intuos PT S 2 Pen*", TAG+="uaccess"
EOF
sudo udevadm control --reload-rules && sudo udevadm trigger
```

Verify: `test -r /dev/input/event20 && echo ok`.

## 9. Bench verification (done, in the container)

There is no `/dev/input` in the container, so a FIFO with the exact format of
`struct input_event` (`tools/mkfake.py`) was used, plus Wine 8:

```bash
./run_wine_test.sh
```

Result:

```
WTInfo id: 52 bytes -> ToonBoom Linux WinTab 1.0
spec=0x0104 devices=1 cursors=3
DVC_X min=0 max=15200   DVC_Y min=0 max=9500   DVC_NPRESSURE min=0 max=1023
DEFSYSCTX: options=0xd pktData=0x3fff inExt=(15200,9500,0) outExt=(15200,-9500,0)
WTOpenW -> 0x...800      queue: 128 -> 128      WTEnable=1 WTOverlap=1
WTGetW: dev=0 pktData=0x1fe4
  proximity enter (packets=1)
  packet x=389  y=4847  btn=0x1 pressure=51
  packet x=779  y=4944  btn=0x1 pressure=104
  ...
total packets=1376 distinct pressures=20 min=0 max=996
```

That is: correct exports, context, queue, messages and **scaled pressure**. What the
bench does **not** test: the real node, the Intuos ranges and the consumption by
Harmony.

Note on the Harmony log in the container (section 4): there
`/dev/input/event20` exists as a node inherited from the host but `EVIOCGNAME`
fails, which is why `name="(unnamed)"` appears and the 15200×9500 ranges are the
fallback ones. On the host the name and the real ranges are read from the ioctl; if not, they are
forced with `WT_X_RANGE`/`WT_Y_RANGE`/`WT_PRESSURE_RANGE`.

### 9.1 Why there are no raw syscalls or ioctls (v3)

v1 read `/dev/input` with the `syscall` instruction (openat/read/ioctl/poll).
In the container it worked; on the host, every open returned
**-1073741822 = 0xC0000002 `STATUS_NOT_IMPLEMENTED`**. Cause: Wine 11 installs a
*syscall dispatcher* in ntdll and treats a PE's `syscall` instruction as a
Windows system call, which does not know `openat`; it never reaches the Linux
kernel. Nothing to do with permissions: permissions were the second problem.

v3 uses only the Win32 layer, which Wine does translate to real syscalls:

| operation | before | now |
|---|---|---|
| open node | `syscall(openat)` | `CreateFileA("Z:\\dev\\input\\eventN")` |
| read events | `syscall(read)` | `ReadFile` (blocking) |
| wait | `poll()` | blocking `ReadFile` |
| close | `syscall(close)` | `CloseHandle` |
| node name | `EVIOCGNAME` | `/sys/class/input/eventN/device/name` |
| axis ranges | `EVIOCGABS` | Intuos defaults + `WT_*_RANGE` |

Verified with a test `.exe` under Wine 8: `CreateFileA("Z:\\dev\\urandom")`
+ `ReadFile` returns bytes, and `Z:\\sys\\class\\input\\event20\\device\\name`
returns `Wacom Intuos PT S 2 Pen`. That is, Wine's file layer does
reach `/dev` and `/sys`.

Trade-off: without `EVIOCGBIT`/`EVIOCGABS` the detection is by name (sysfs) and
the ranges are fixed unless they are passed through the environment. For this tablet that is
enough and the pen node name is always available.

### 9.2 Node detection (v3: by name in sysfs)

1. Lists `/sys/class/input` with `FindFirstFileA("Z:\\sys\\class\\input\\event*")` — the
   node numbers change on reboot (on this host the pen went from `event20` to
   `event260`, and a fixed 0..63 sweep did not see it). Then it reads
   `<node>/device/name` with `CreateFileA`+`ReadFile`.
2. Scores: `wacom`/`intuos` +100, `pen`/`stylus`/`tablet` +50, and subtracts for
   `pad`/`touch`/`keyboard`/`mouse`/`consumer`/`control` (-200). The pen
   node of the Intuos PT S 2 ends with **score 150**; the `… Pad` and the `… Finger`
   end negative and do not compete.
3. Opens the candidates from highest to lowest; the first one that opens wins.
4. If none opens, the log says how many candidates there were and why it failed:

```
evdev: /dev/input/event20 is "Wacom Intuos PT S 2 Pen" (score 150)
evdev: /dev/input/event20 looks right but open failed (err 5)
   -> err 5 = ERROR_ACCESS_DENIED: input group / ACL.
   -> err 3 = ERROR_PATH_NOT_FOUND: the node does not exist (container, tablet disconnected).
evdev: 1 candidate(s) found, none could be opened; grant read access (udev rule or
       `usermod -aG input <user>`) or force WT_DEV=/dev/input/eventN
```

`WT_DEV=/dev/input/eventN` skips all detection; `WT_DEV=none` disables it.

### 9.3 The pointer follows the pen (`WT_MOUSE_SYNC`)

In X11 the tablet moves the *core pointer*: that is why Qt compares the pen
position with the mouse position and, if they are close, stays in `PenMode`. Under XWayland
the pen does not exist for X, so the pointer stayed still and **two cursors**
appeared: the brush one (with pressure, where the pen is) and the mouse one
(separate). When the canvas was touched with the mouse, the app went back to a flat stroke.

That is why the shim moves the pointer itself: on every `SYN_REPORT`, and only if there is
a pen in proximity, it computes the screen position with the same mapping Qt uses
(device extent over the virtual desktop, without inverting Y) and
calls `SetCursorPos`, which Wine translates to `XWarpPointer`.

```
evdev: pointer sync on (WT_MOUSE_SYNC, 12 ms)
evdev: sync wants 0,0 and the pointer landed at 0,0 (virtual 0,0 1280x1024)
```

The second line is written once: it serves to detect DPI scaling (if
`wants` and `landed` differ a lot, Wine is scaling the coordinates and it has to be
adjusted). Effects:

- A single cursor while the pen moves; the mouse still rules when it is
  the mouse that moves (last device to speak wins: the same as a real
  tablet).
- With the pen out of proximity nothing is touched: normal mouse.
- `WT_MOUSE_SYNC=0` disables it; `WT_MOUSE_SYNC_MS` (12 by default) limits the
  warp rate.

**v4 — this was not enough.** The warp fixes the cursor but *generates*
`WM_MOUSEMOVE`, and XWayland moves the pointer on its own at the same time. Result in
Harmony: the stroke alternates between pen (with pressure) and mouse (flat) within the
same stroke. The definitive fix is the two following sections; the warp
stays off by default (`WT_MOUSE_SYNC=0`) and is used only if the pointer drifts.

### 9.4 The packet position is the pointer position (`WT_POS_CURSOR`)

Under XWayland the pen does not move the *core pointer*: the absolute device
position and the visible cursor position are two different truths. Qt compares both
when the pen comes down (`qwindowstabletsupport.cpp:630`, threshold `m_absoluteRange = 20`)
and, if they do not match, enters `MouseMode` and **replaces the pen position with
the mouse position** (`:638`). Hence the jumps.

Instead of fighting two positions, the packet reports the pointer one: it reads
`GetCursorPos()`, inverts the same mapping Qt applies (virtual desktop ->
device extent) and that goes into `pkX`/`pkY`. Consequences:

- Qt computes `globalPos == mouseLocation`, that is `PenMode` always, with no jumps.
- The brush sits exactly under the cursor the user sees.
- The pressure is still the pen one: it is the only thing the shim contributes.
- `WT_POS_CURSOR=0` goes back to the absolute device position (to compare).

The cursor is moved by the compositor when it forwards the pen; if that re-delivery
is delayed, the stroke is delayed just like the cursor, they never separate.

### 9.5 A single device: mouse message filter (`WT_MOUSE_BLOCK`)

Even when the positions match, Harmony receives **two streams**: `QTabletEvent`
(with pressure, from the shim) and the mouse events XWayland synthesizes from the
pointer. Its stroke engine changes source according to the last event, and that is the
"sometimes it uses pressure, sometimes it does not".

The shim installs a `WH_GETMESSAGE` hook on the GUI thread when it opens the context
(`WTOpenW`) and discards `WM_MOUSEMOVE`, buttons, `WM_MOUSEWHEEL` and `WM_MOUSELEAVE`
while the pen is in proximity. Only one device remains, the pen, with the
cursor position (9.4). It is the same behavior of a real tablet on
Windows: with the pen near, the mouse does not rule.

```
evdev: mouse filter installed (WT_MOUSE_BLOCK)
```

- `WT_MOUSE_BLOCK=0` disables it (if some dialog needed the mouse with the
  pen down).
- The hook is per thread and belongs to the process itself; it is removed in `DLL_PROCESS_DETACH`.

### 9.6 Permissions: the ACL falls off, the udev rule does not

`setfacl` is good for testing on the spot, but **the ACL lives in the inode**: if the
tablet is reconnected, if udev recreates the node or if the machine reboots, it disappears and the
shim goes back to `open failed (err 5)` / `present=0` / zero packets. The symptom is
identical to "there is no pressure": Harmony opens and draws flat.

The stable way is a udev rule with `uaccess`, which systemd-logind translates to an
ACL for the session user (and re-applies it by itself):

```bash
cd /var/home/daniel/dsh-sandbox/workspace/tb/wintab
sudo ./instalar.sh --udev          # /etc/udev/rules.d/70-wacom-wintab.rules
getfacl -p /dev/input/event20 | grep "$USER"
```

```
SUBSYSTEM=="input", KERNEL=="event*", ATTRS{name}=="Wacom*", TAG+="uaccess", MODE="0664"
```

The number matters: the `uaccess` builtin of systemd-logind is queued in
`73-seat-late.rules`, so a `99-*` rule arrives late and the ACL is not applied.
Hence `70-wacom-wintab.rules`; `MODE="0664"` stays as a safety net in case
the seat is not available (a pen node is not a keyboard).

Alternative: `sudo usermod -aG input daniel` + log out and log in (the group does not
enter the current process). To revert the rule: `sudo ./desinstalar.sh --udev`.

### 9.7 What the shim costs (`docs/LATENCIA.md`)

The meter (`WT_METRICS`) writes a CSV when the app closes with `t_ev`, `t_read`,
`t_post` per packet, the queue and the drops. Measured on the bench: 8 µs per
packet of its own cost, but 207 µs with `WT_POS_CURSOR=1`, because
`GetCursorPos()` is a round-trip to X and one is done per packet. `WT_POS_CACHE=1`
does it once per burst (same coordinates) and brings the cost back to 8 µs.

Coalescing (`WT_COALESCE=1`) drops from 173 to 24 messages/s but the last stretch of
a burst waits for the next event (up to 244 ms on the bench), and since the queue
never went over 43/128 with 0 drops, it does not pay off: it stays off. Details,
commands and limits in `docs/LATENCIA.md`.

## 10. Verification on the host (the missing step)

```bash
cd /var/home/daniel/dsh-sandbox/workspace/tb/wintab
./instalar.sh                     # DLL + override + qt.conf
./probar_shim.sh 10               # shim against the pen, without Harmony
```

With the pen near the tablet, the host log must also show the
calls that could not happen in the container:

```bash
grep -E "WTGetW|cat=200|WTOpenW|evdev: using" "$WINEPREFIX/drive_c/wt.log"
```

`probar_shim.sh` runs `wtprobe.exe` (it imitates Qt: same 9 exports, same
context, same queue) against the real tablet and prints
`evdev: using /dev/input/event20 name="Wacom Intuos PT S 2 Pen" x=0..15200 ...`
plus the pressure range seen.

Then, with Harmony open and one stroke:

```bash
grep -E "evdev: using|WTOpenW|WTInfoW\(cat=4" "$WINEPREFIX/drive_c/wt.log"
grep -c "evdev packet" "$WINEPREFIX/drive_c/wt.log"
```

Success criterion: the log shows `WTOpenW` with `pktData=0x1fe4`, and the
`evdev packet` lines have `p=` varying while drawing; on screen the stroke
thickens and thins.

### 10.1 The two runs that decide (v4)

With the 338182 B DLL (22:55), a single stroke per run:

```bash
# A: default behavior (pointer position + mouse filter)
WT_LOG_LEVEL=3 ~/.local/bin/harmony25
```

- If it draws with stable pressure and a single cursor: done, that is the configuration.
- If it **draws nothing** with the pen: the Harmony stroke engine uses the mouse,
  not `QTabletEvent`. Try `WT_MOUSE_BLOCK=0` and take note.
- If it draws but **the stroke is offset from the pen**: the compositor does not forward
  the pen to the pointer. Try `WT_MOUSE_SYNC=1` (the shim moves the pointer) and see
  whether the offset disappears.

**Result on the host (2026-11-02):**

- A with the default values: stable pressure and a single cursor; the
  compositor delay remains. This is the configuration that stays.
- `WT_POS_CURSOR=0 WT_MOUSE_SYNC=1`: **erratic strokes**, the same fight as
  v3. Discarded: the warp and the XWayland pointer add up and, between warp and warp,
  packet and cursor separate (Qt enters `MouseMode`). The mouse filter does not
  fix it because the problem is the position, not the event stream.

```bash
# B: control, absolute device position (like v3)
WT_POS_CURSOR=0 WT_LOG_LEVEL=3 ~/.local/bin/harmony25
```

Comparing A against B answers whether the problem was the position or the double event
stream. In the log, `evdev: position from …` says which one is active and
`mouse filter installed` confirms the hook.

## 11. Environment variables

| variable | effect |
|---|---|
| `WT_DEV` | `/dev/input/eventN` forces the node; `none` disables the reader |
| `WT_LOG` | log path (default `C:\wt.log`) |
| `WT_LOG_LEVEL` | 0 off, 1 init, 2 calls, 3 packets |
| `WT_PRESSURE_MAX` | cap of `pkNormalPressure` (1023) |
| `WT_PRESSURE_RANGE` | input `min:max` if the ioctl does not work |
| `WT_X_RANGE` / `WT_Y_RANGE` | axis `min:max` |
| `WT_INVERT_X` / `WT_INVERT_Y` / `WT_SWAP_XY` | orientation |
| `WT_POS_CURSOR` | 1 | `pkX`/`pkY` come from the inverted `GetCursorPos()` (9.4) |
| `WT_MOUSE_BLOCK` | 1 | discards the mouse messages while the pen is in proximity (9.5) |
| `WT_MOUSE_SYNC` | 0 | moves the pointer to the absolute pen position (v3; only if the cursor drifts) |
| `WT_MOUSE_SYNC_MS` | 12 | warp throttle |
| `WT_POS_CACHE` | 0 | queries the pointer once per burst instead of per packet: same coordinates, 207 µs -> 8 µs per packet; **recommended 1** (see `docs/LATENCIA.md`) |
| `WT_RECHECK_MS` | auto-detection retry (1000) |
| `WT_METRICS` | meter CSV path (off if missing); `/tmp/x` -> `Z:\tmp\x` |
| `WT_METRICS_LEVEL` | 1 summary, 2 one row per packet |
| `WT_COALESCE` | 0 | coalesces several packets into one `WT_PACKET`; reduces messages 7× but adds a wait queue, and the queue never filled up: it stays off |
| `WT_COALESCE_MS` | 4 | coalescing window |

## 12. Limitations

- **No tilt or rotation**: `DVC_ORIENTATION.axResolution = 0`; the Intuos PT S 2
  does not report inclination through evdev anyway.
- **One device**: the best scored one is chosen (name with `wacom`/`pen`,
  penalizes `pad`/`touch`/`mouse`); there is no simultaneous multi-tablet.
- **No manager API** (`WTMgr*`): stubs that return FALSE. Qt does not use them.
- **Own `pkSerialNumber`/`pkTime`** (counter and `GetTickCount`), not the kernel
  ones; enough for the order and the Qt timestamps.
- **Does not map `lcOut*`**: the same as Wine; Qt does not use it either.
- The shim does not filter by window: it delivers packets to every enabled context.

## 13. If something fails

| symptom | what to look at |
|---|---|
| back to 0 packets after working | the ACL fell off (reconnect/reboot): `sudo ./instalar.sh --udev`; the shim retries every 1 s, no need to restart Harmony |
| `evdev: … open failed (err 5)` | `ERROR_ACCESS_DENIED`: missing `input` group or ACL on the node |
| `evdev: … open failed (err 3)` | `ERROR_PATH_NOT_FOUND`: `/dev/input/eventN` does not exist (container, tablet disconnected) |
| no `evdev:` in the log and an old `build:` | the prefix DLL is not the new one: run `./instalar.sh` again and compare the `build:` that `probar_shim.sh` prints |
| Harmony opens but the stroke is flat | `wt.log` without `WTOpenW` → WinTab disabled in the app, or the override did not take (`winecfg` → Libraries) |
| `evdev: scanned … none exposes ABS_PRESSURE` | no node is a pen: set `WT_DEV=/dev/input/eventN` by hand |
| `evdev: scanned 0 nodes (N denied)` | permissions: `id -nG`, `input` group or ACL |
| Cursor jumps or goes to the corner | wrongly declared ranges: `WT_X_RANGE`/`WT_Y_RANGE` according to `EVIOCGABS` |
| Offset stroke | Qt in `MouseMode` (>20 px from the mouse): move the pen over the canvas when coming down |
| Pressure always 0 | `pkButtons` without bit 0 (`BTN_TOUCH` not arriving?) or `DVC_NPRESSURE.axMax=0` |
| Harmony does not start | the override points to a missing DLL: `./desinstalar.sh` and check |
| `instalar.sh` does not find the exe | pass it the directory: `./instalar.sh "$WINEPREFIX" "$HOME/.local/share/wineprefixes/harmony25/drive_c/Program Files/ToonBoom/Harmony25/win64/bin"` |

## 14. Rollback

```bash
./desinstalar.sh                  # removes the override and restores the builtin
```

`HarmonyPremium.exe` was not modified, nor its DLLs, nor the system Wine, nor the
menu launcher.
