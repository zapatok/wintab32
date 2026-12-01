# The canvas does not repaint: full diagnosis and fix

This document explains why, under Wine on Linux, the canvas of a Qt application
with its own GPU surface can keep showing the state of the previous action — or
stay black at startup — and how this shim fixes it. It is written so that another
AI or another person can reproduce the diagnosis without walking the same dead
ends.

Reference case: Toon Boom Harmony 25 Premium (Qt 6.4.2, its own Vulkan engine)
under Wine 11.21 on Bazzite/Fedora with the proprietary NVIDIA driver. Other
programs with the same architecture — a child window with its own GPU context —
may show the same symptom.

## 1. The symptom, measured

- The action **is** applied on the first click: the object does get selected.
- What is missing is the **pixel**: the selection box, a layer visibility change
  or the result of a command only show up on the **next** event (move the mouse,
  click elsewhere, press Alt, change tool).
- When the application opens, the canvas can stay **black** indefinitely: it is
  not slow loading, it is a stuck state that any real event releases.
- Drawing with the tablet *is* live. The difference is that a stroke produces a
  continuous stream of events; a selection produces a single one.

## 2. What it is not

Every one of these was ruled out with a measurement, not by reasoning:

| hypothesis | how it was ruled out |
|---|---|
| Cross-GPU buffer copy (PRIME) | With **all** outputs connected to the NVIDIA card the defect persists. |
| The monitor or its scale | Moving the window to the discrete GPU's monitor changes nothing. |
| The compositor (KWin) | Under Wine's Wayland driver the problem disappears with the same KWin. |
| The shim's mouse filter | Disabled, and with Wine's own `wintab32`, identical. |
| The executable or its licence patch | Compared byte by byte against the original: only 29 licence bytes differ. |
| The Wine prefix, preferences or installation | A clean install into a fresh `WINEPREFIX` reproduces the defect. |
| Vulkan swapchain / renderer | Forcing CPU rendering or `UseEGL=N` changes nothing; the canvas still starts black. |
| A specific Win32 message that "triggers" the paint | The queue was instrumented: `WM_PAINT`, `WM_NCPAINT`, `WM_SYSTIMER` do not correlate. |

## 3. The cause

Wine 11.x, in `winex11.drv`, **defers the presentation of a surface** to the next
pass through the message loop (`flush_window_surfaces` on idle, `win32u/dce.c`).
For a top-level window that is invisible, because the loop always spins. For a
**child window with its own GPU surface** — the canvas — the freshly painted
frame is queued and does not reach the graphics server until another X event
arrives. The result is exactly the symptom: you see the result of the *previous*
action, and the first frame after loading is never delivered.

With Wine's native Wayland driver (`winewayland.drv`) that path does not exist,
which is why the canvas paints itself there.

## 4. The fix

After processing the action, invalidate the canvas so Wine recomposes it **now**:

```c
HWND cv = /* child window, class Qt642QWindowOwnDCIcon in Harmony */;
InvalidateRect(cv, NULL, FALSE);
UpdateWindow(cv);
```

It fires at three moments, each covering a different case:

1. **On pen tip release** (evdev reader thread): covers the tablet.
2. **On any mouse button release** (hook `WH_GETMESSAGE`): covers real and posted
   clicks.
3. **Once at startup** (with retries): kills the black canvas.

The invalidation runs on its own thread with a short delay (`WT_INVAL_MS`,
30 ms by default) because rendering happens after the message has been
processed; invalidating at the same instant does nothing.

### How to find the canvas

The WinTab context opens on a Qt helper window (`Qt642TabletDummyWindow`), so you
cannot reach the canvas by walking up with `GetAncestor`. The search is
cascaded:

1. `EnumChildWindows` from `GetForegroundWindow()` looking for the canvas class.
2. If that fails, `EnumWindows` over the top-level windows.

## 5. Five-minute verification

The classic mistake is measuring with the wrong instrument. Rules that cost hours:

- **Do not use `import -window`** to judge the canvas: over an obscured window it
  returns the pixels of the window on top, and over a GPU surface it can return
  the stale map. Use a full-screen capture (`spectacle -b -n -f -o out.png` on
  KDE) or crop from it.
- **Do not use `ffmpeg -f x11grab` on the root**: under Xwayland the root window
  does not contain the windows' content.
- **Require a positive control in the same run**: before measuring, check that the
  instrument sees something (for example, that opening a menu changes the
  capture). Without it, a zero may be a broken bench.
- **Do not use absolute pixel count as the criterion for "a box appeared"**: a
  full repaint produces differences of hundreds of thousands of pixels with the
  same content. Look for a structural change (a frame with corners) in the
  magnified image.
- **Watch the coordinates**: mixing window-client coordinates with screen
  coordinates sends the clicks somewhere else, and the result reads as "the
  application does not respond".

Minimal procedure:

1. Open the application and **touch nothing**. Capture. If the canvas is black,
   you already have the defect.
2. Activate the selection tool and make **one** click on an element. Capture 1.5 s
   later, with no other event. With the fix the box is there; without it, it is
   not.
3. For the black canvas: one click anywhere releases it in ~2 s (that is what the
   startup thread does on its own).

## 6. Environment variables

| variable | default | what it does |
|---|---|---|
| `WT_INVAL` | `1` | Master switch of the fix. `0` disables it (for comparison). |
| `WT_INVAL_MS` | `30` | Delay between the action and the invalidation. Values from 0 to 90 give the same result; 30 leaves room for the loop. |
| `WT_INVAL_BOOT` | `1` | Invalidation at startup (black canvas). |
| `WT_CURSOR_POST` | `1` | Posts `WM_SETCURSOR` on hover so Qt changes the cursor shape. **Never with the tip down**: it cuts the stroke. |

## 7. Side effects to avoid

- **Do not inject synthetic clicks** into the canvas to "force" the selection. In
  Harmony it leaves the pointer dead in some combinations and breaks dragging.
  The correct fix needs no injection: the application already received the
  action; only the pixel was missing.
- **Do not post mouse messages with the tip down.** Harmony switches the stroke
  source depending on which event came last; a `WM_MOUSEMOVE` in the middle of a
  stroke aborts it (measured: 0 px of ink with the ping on, 209,811 without it).
  The cursor ping is hover-only for that reason.
- **Do not move the window** as a trigger (`SetWindowPos` ±1 px): it works by
  hand but it is visible and unreliable when there is no pending frame.

## 8. What remains open

- Pen pressure: the shim passes it through as it comes from the `ABS_PRESSURE`
  axis. Verify with real hardware; a synthetic device does not reproduce the
  stroke engine's behaviour.
- Cursor shape: the signal (`WM_SETCURSOR`) already reaches the application. The
  compositor cursor does not appear in captures, so the final effect can only be
  checked by eye.
- Menus and popups: they were not clipped in any test under X11; the clipping
  observed belonged to the `winewayland` stage, which was abandoned.
