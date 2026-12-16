# Linux · ROG Ally 上的 Xbox 实机串流

[PR #80](https://github.com/Geocld/XStreamingDesktop/pull/80) · [Linux 渲染改动](https://github.com/AreChen/XStreamingDesktop/commit/a7cdf2f2c4d722a523a742d414a8528d083d1c31) · [构建和复测](https://github.com/AreChen/XStreamingDesktop/blob/a7cdf2f2c4d722a523a742d414a8528d083d1c31/native/video/README.md)

2026-12-16，Bazzite 45、Ryzen Z1 Extreme、RADV PHOENIX、Mesa 26.2.4、Vulkan 1.4.354。掌机内屏为 1920×1080、120 Hz。确认 worker 使用 Radeon 驱动，未允许软件 Vulkan。测试客户端另带本地 LAN 候选排序补丁，用于选通 Xbox 局域网路径。该补丁未纳入 PR。数据来自开发期间的不同构建，均在掌机上运行。

## Xbox 游戏画面

![Xbox H.264 1440p 游戏画面和 VA-API Vulkan 2× 实时面板](ally-1440p.png)

H.264 输入 2560×1440，固定采样 30 FPS，Vulkan LSFG 2×，关闭 FSR，默认宽高比。运动估计网格按宽高的 75% 计算，输入和合成仍为 1440p。截图来自 XWayland 下的 1280×642 窗口，实际视频区域 1141×642。截图反映单个时刻，表格给出整段均值。各组均为实时游戏，场景及网络条件有差异。

## 常规路径与可选路径

- [Chromium 解码和共享内存传输](stable75.csv)使用 `XS_LSFG_FLOW=75`，100 个窗口平均绘制 59.77 FPS，最低 54。常规路径默认使用全尺寸运动网格，仍传输 RGBA。此组是优化过程中的采样。
- 以下各组使用原生 VA-API 硬解、DMA-BUF 导入和 Vulkan 呈现。构建加 `XS_DMABUF=ON`，运行加 `XS_DMABUF=1 XS_LSFG_FLOW=75` 和 `--ozone-platform=x11`。双路对照刻意保留 Chromium 视频解码。单路首测之后减少了压缩数据的拼包复制。安装版原生进程的 SHA-256 为 `a6b2b66bf23dc9b76b3360559ff3056833d84c18c54785304023ebb1b16184dc`。

| 场景 | Chromium 解码增量 | 采样 FPS | 输出 / 提交 FPS | 全机 GPU | 全机显存 |
|---|---:|---:|---:|---:|---:|
| [双路对照 100 秒](pair100.csv) | [5965](pair100-browser.csv) | 29.99 | 59.99 | [39.4%](pair100-gpu.csv) | 995 MiB |
| [单路首测 120 秒](single120.csv) | [0](single120-browser.csv) | 29.98 | 59.95 | [30.6%](single120-gpu.csv) | 862 MiB |
| [单路安装版 100 秒，含扫描](single100.csv) | [0](single100-browser.csv) | 29.49 | 58.81 | [30.7%](single100-gpu.csv) | 876 MiB |
| [单路安装版 40 秒，无扫描](steady40.csv) | [0](steady40-browser.csv) | 30.00 | 60.00 | [30.8%](steady40-gpu.csv) | 876 MiB |

按各自采样窗口求算术平均。原生、浏览器和 GPU 的采样时间独立，按时间戳对齐。GPU 和显存为整机读数。原生输出包括原帧，提交统计成功的 Vulkan 呈现调用，不能衡量物理屏幕扫描或输入延迟。

- 原生 CSV 的 decode、input、output、display 依次为 VA 解码、采样、输出、提交 FPS。p50、p95、max 为该窗口的提交间隔统计，时间和耗时以毫秒计。dropped 是选中后从有界队列丢弃的累计样本数。100 秒记录从 0 增至 51，随后 40 秒保持 51。
- browser 表中 framesDecoded 为 Chromium 累计视频解码数，lost 为区间 RTP 丢包数。单路接管后该视频解码计数不再增长。GPU 表记录利用率及已用显存。
- [系统扫描记录](scan.csv)与提交率降至 50.92、31.66、34.63、32.16 FPS 的四个窗口重合，随后恢复至约 60。期间压缩帧到达管道的最大间隔 203.15 ms，呈现调用最长 1.52 ms。没有记录到 RTP 丢包。只观察到时间相关性，另有一次较短波动未定位。未改动系统网络策略。

## 较早的基线验证

[优化前 a70d8e0 的 34 组 H.264 WebRTC 回环](loopback-a70d8e0.csv)包含 720p、1080p 和 1440p、FSR 开关、自动选择、切换与重启。20 组满足全部脚本断言，14 组未通过。通过断言也不保证达到目标帧率。新版尚未重跑完整矩阵。另在掌机上使用运动方块检查了 2×、3×、4× 的插入位置和顺序。

本页仅发布截图与筛选后的性能数据。仓库根目录的 JPEG 和 xbox-samples.csv 沿用此前 Windows 实测。
