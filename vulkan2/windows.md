## Windows x64 · Xbox 实机串流

使用本地正版 lsfg-vk.dll（Steam Build 24979361），LSFG 3.1 · Vulkan 2.0。原始帧率与倍数均自动选择，FSR 已开启，H.264 Baseline 输入 2560×1440。截图为应用窗口原始像素 1266×765，未裁掉黑边。窗口比例和场景黑边会影响可见画面大小。

| 游戏内截图 | 串流 FPS | 识别 | 采样 | 插帧后 | 实际绘制 | 接收掉帧 / 丢包 |
|---|---:|---:|---:|---:|---:|---:|
| windows-closeup.png | 59 | 30 FPS · 2× | 30 | 60 | 60 | 0 / 0 |
| windows-street.png | 60 | 30 FPS · 2× | 27 | 54 | 54 | 0 / 0 |
| windows-truck.png | 60 | 30 FPS · 2× | 27 | 53 | 52 | 0 / 0 |

以上为独立时刻的面板读数。采集的 6 张截图中实际绘制为 52–60 FPS。静态截图用于证明后端和帧率配置，无法单凭截图评价动态拖影或长期稳定性。

## Windows 本机对比

[RTX 3080 Ti 的合成运动测试](windows-worker.csv) 使用 Node 22.18 和 `node native/video/test.cjs vulkan`。两种 DLL 均通过 720p、1080p、1440p 的 2×、3×、4× 检查。计时单位为毫秒，含共享内存传输。all phases 读回全部中间帧，60Hz 只读回 4× 的中间相位。以上耗时与 Xbox 串流时的帧率分别测量。
