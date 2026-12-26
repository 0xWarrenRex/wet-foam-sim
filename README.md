# 湿泡沫模拟 · Wet Foam Sim

拖动橙球推开水面，急转后停下。迎水面堆起的白浪会沿球体两侧翻卷，脱离后拉成细丝和网孔，最后逐渐散去。

Drag the orange sphere through the water, turn sharply, then stop. Watch the bow wave curl around the sphere and stretch into a web of foam as the wake fades.

![橙球转弯时的白浪、网孔和消散过程 · Foam rolling off the sphere and breaking into filaments](docs/preview.gif)

[中文说明](#中文说明) · [English](#english) · [查看原始动图 · View GIF](docs/preview.gif)

## 中文说明

### 运行

[下载仓库 ZIP](https://github.com/0xWarrenRex/wet-foam-sim/archive/refs/heads/main.zip)，解压后双击 `index.html`。程序可以单文件离线运行，无需安装依赖。建议使用启用硬件加速的桌面浏览器，需要 WebGL 2 和 `EXT_color_buffer_float`。

### 操作

| 操作 | 效果 |
| --- | --- |
| 拖动橙球 | 切换到手动模式，搅动水面 |
| 按住 Shift 拖动水面 | 从任意位置控制橙球 |
| 拖动空白处、滚轮、双击 | 旋转、缩放、恢复视角 |
| 空格、R、H | 暂停或继续、重新演示、隐藏或显示界面 |
| 底部速度菜单 | 选择 0.25×、0.5×、1× 或 1.5× |

### 观察成网过程

1. 选择 **0.25×**，拖动橙球画一个急弯。切到 **粒子** 视图，观察外侧的白沫堆积和内侧的细丝断裂。
2. 切到 **散度**。红色表示局部扩张，蓝色表示汇聚。打开 **参数**，把上涌速度从 4 降到 0，观察网孔如何变化。
3. 切到 **能量**。红、绿、蓝分别表示小、中、大尺度扰动。三档默认半衰期为 0.09、0.20、0.35 秒，可分别调节。点击 **恢复默认** 后按 R 重播。

### 实现与边界

JavaScript 和 GLSL 全部内嵌在 `index.html`。模拟以 1/60 秒的固定步长更新，通过 GPU 纹理保存水面高度、局部流速、三档扰动能量和最多 262,144 个粒子的状态。粒子在寿命末段逐渐缩小并淡出，释放后才会被重新使用。

这是基于高度场的实时视觉近似，没有求解完整三维水体与水下气泡的双向耦合。湿泡沫建模参考了文末论文。

## English

### Run locally

[Download the ZIP](https://github.com/0xWarrenRex/wet-foam-sim/archive/refs/heads/main.zip), extract it and open `index.html`. The entire simulation runs offline in one file with no dependencies. Use a hardware-accelerated desktop browser with WebGL 2 and `EXT_color_buffer_float`. The interface is in Chinese.

| Control | Action |
| --- | --- |
| Drag the sphere | Take manual control and stir the water |
| Shift + drag | Steer the sphere from anywhere on the surface |
| Drag the background, scroll, double-click | Orbit, zoom, reset the view |
| Space, R, H | Pause or resume, restart the demo, toggle the interface |
| Speed menu | Choose 0.25×, 0.5×, 1× or 1.5× |

### Explore the wake

1. Set playback to **0.25×** and drag through a tight turn. In **粒子** (particles), follow the dense outer crest and the breaking strands on the inside.
2. Select **散度** (divergence). Red shows expansion and blue shows convergence. In **参数** (settings), lower **上涌速度** (upwelling speed) from 4 to 0 and compare the openings in the foam.
3. Select **能量** (energy). Red, green and blue correspond to small, medium and large disturbances. Their default half-lives are 0.09, 0.20 and 0.35 seconds. Select **恢复默认** (restore defaults) and press R to replay.

### Implementation and limits

All JavaScript and GLSL are embedded in `index.html`. The simulation advances in fixed 1/60-second steps. GPU textures store wave heights, local velocities, three energy bands and up to 262,144 particles. Each particle shrinks and fades before its slot becomes available again.

The model approximates surface motion with height fields. It does not solve full two-way coupling between a 3D liquid and submerged bubbles.

## 参考文献 · Reference

Joel Wretborn, Sean Flynn and Alexey Stomakhin. *Guided Bubbles and Wet Foam for Realistic Whitewater Simulation*. ACM Transactions on Graphics, 41(4), Article 117, 2022.
