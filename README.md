# XStreaming Desktop · Vulkan LSFG 4.0

[Watch or download the 32-second demo](XStreaming-LSFG4.mp4) · [Tested source](https://github.com/AreChen/XStreamingDesktop/commit/2eb36a780a4f91aeae20717dbca4dd2d98211c57)

Both devices connected to the same Xbox console through home streaming. GTA, fixed 30 FPS sampling, LSFG 4.0, FSR off. Desktop first, handheld second. The camera movement and lighting differ. This is a functional demonstration, not a GPU benchmark between machines.

| Client | Stream | Multiplier | Sampled | Output | Client draw or present requests |
| --- | --- | --- | ---: | ---: | ---: |
| Windows · RTX 3080 Ti | 1440p | 2× | 30.00 | 59.67 | 59.33 |
| Windows · RTX 3080 Ti | 1440p | 3× | 30.11 | 90.00 | 59.89 |
| ROG Ally · Z1 Extreme · Bazzite | 1080p HQ | 2× | 29.70 | 59.20 | 59.25 |
| ROG Ally · Z1 Extreme · Bazzite | 1080p HQ | 3× | 30.00 | 89.73 | 89.73 |

Values in FPS. Output includes sampled originals. Figures above use client counters and do not measure physical panel scanout. The demo retains the original playback speed, with edits at scene boundaries, a 60 FPS delivery timeline, music and graphics. Capture may miss or repeat frames. The Windows 2× capture in particular contains 900 frames over 19 seconds. No extra frame interpolation was applied in editing.

## Windows

[2×](windows-2x.jpg) · [3×](windows-3x.jpg) · [Settings](windows-menu.jpg) · [HUD crops](samples.png) · [CSV](windows.csv)

Two 19-second window captures. Nine HUD readings per mode at 1, 3, …, 17 seconds, evenly weighted. The crop sheet shows 2× above 3× in chronological order. The receiver drop counter reads zero at each point.

**Windows 3× · 00:09–00:15** — LSFG delivered **90.00 FPS** including originals. Drawing follows the display refresh and Chromium compositor callbacks. The client drew **59.89 FPS** on this setup. This counter measures draw calls, not the panel’s physical refresh rate. The exported video is also limited to 60 FPS.

## Linux

[2×](linux-2x.jpg) · [3×](linux-3x.jpg) · [Settings and notification](linux-menu.jpg)

VA-API, DMA-BUF, 100% optical flow. Separate camera-pan passes with recording off. The captured HUD can differ from these averages. Mean of all worker reports in each window. The difference between the last and first cumulative drop counters was 3 and 1 respectively.

| Mode | Window | Reports | Decode FPS | AMD PPT | GPU busy | Distinct X Present MSC / s |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| [2×](pr2.jsonl) | 20 s | 20 | 59.65 | 11.47 W | 68.85% | [1195 / 20 = 59.75](pr2.present) |
| [3×](pr3.jsonl) | 24 s | 23 | 59.91 | 12.25 W | 69.91% | [2127 / 24 = 88.63](pr3.present) |

X11 Present was observed on the native video child under XWayland. Counts can differ from worker requests, and compositor timing can vary. The 2× trace includes a 150.85 ms maximum interval alongside a 173.59 ms compressed-input gap. Power is the amdgpu PPT sensor, excluding a whole-device power measurement. These short captures do not establish battery life or sustained performance.
