# ROG Ally 上的 Flatpak 自动倍数复测

[3e0a40e](https://github.com/AreChen/XStreamingDesktop/commit/3e0a40e8139be718e37d2b4d8a5e745e7b7f5964) 在 ROG Ally（AMD Ryzen Z1 Extreme）上通过了 Xbox 家庭串流复测。设备运行 Bazzite 游戏模式，Gamescope / XWayland，内屏 1920×1080 / 119.93 Hz。通过 Steam 快捷方式启动包内 Zypak / Electron，使用本地诊断脚本从应用管道读取原生展示进程上报的数据。

## 自动选择与硬解直连

更新后复用了已导入的 Lossless.dll。在应用设置页选择自动倍数，游戏原始帧率固定 30 FPS。默认宽高比，FSR 和强制软解关闭，光流网格 `XS_LSFG_FLOW=75`。未设置强制直连或软件 Vulkan 开关。这次验证了自动倍数，未使用原始帧率自动识别。

- [画质增强设置截图](auto-config.png)和[运行记录](auto-device.txt)包含设置值及运行版本。配置中 `metal_factor='0'` 表示自动倍数，`frame_generation_fps='30'` 表示固定 30 FPS。
- 原生进程为 `lsfg-dmabuf`，日志确认 VA-API NV12 2560×1440 → DMA-BUF → Vulkan FP16。展示窗口覆盖整个 1920×1080 屏幕。Chromium 仍解码关键帧以保留 WebRTC 反馈。
- 90 份报告均为 `VA-API · Vulkan 2×`。实际启动的 Flatpak 提交是 `7bbac3f043b5`，与本次打包产物一致。设备记录中也附有安装包 SHA-256。

## GTA 游戏内采样

| 解码 FPS | 采样 FPS | 插帧后 FPS | 绘制 FPS | 平均转换时间 | 平均插帧时间 | 整机 GPU 忙碌率 | 整机显存 |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 59.71 | 29.97 | 59.81 | 59.81 | 0.91 ms | 7.99 ms | 26.7% | 920 MiB |

- [启动阶段](auto-startup.json)的首个读数为 38.82 FPS，下一次为 60 FPS。启动数据与下方的持续采样分开记录。
- [持续采样](auto-live.json)使用约 92 秒内 90 份报告的 direct 字段算术平均，采样指进入插帧器的帧率。最低秒级绘制 56.02 FPS。各秒帧间隔 P50 和 P95 的均值分别为 16.67 和 18.48 ms。最长间隔 90.96 ms，同一份报告中相邻码流到达间隔最大 79.80 ms。累计丢弃从 11 增至 14，帧间隔超过 25 ms 共 77 次，跳过不连续帧对插值 12 次。
- [GPU 数据](auto-live.gpu)按列记录经过的秒数、整机 GPU 忙碌百分比和显存 MiB，每约 250 ms 采样一次。
- [独立的画面变化检查](auto-motion.json)在原生展示窗口内读取 200×120 区域，约 5 秒内采样 926 次，相邻像素校验值变化 299 次，约 59.8 次/秒。此项只反映窗口内容变化，不代表物理屏幕测量，也无法排除局部拖影。

[游戏画面一](auto-live.png) · [游戏画面二](auto-live2.png) · [较早的手动 2× 测试](manual.md)

硬件实测范围为上述 ROG Ally。Steam Deck 使用同一套运行时检测，实际结果取决于 SteamOS 的图形驱动、解码器及 DMA-BUF 互操作支持。
