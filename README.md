# 基于 CUDA 的 PBF 流体仿真复现与可视化

围绕 Position Based Fluids（PBF）开展流体仿真复现，串联 CUDA 粒子仿真、逐帧缓存、Houdini 曲面重建与 Karma XPU 渲染，完成从粒子运动到水体动画的可视化流程。

本目录保存项目的渲染脚本、缓存分析工具、阅读笔记。CUDA 仿真工程、完整 CSV 缓存和 Houdini 场景位于原独立工程中，未包含在当前目录内；运行渲染流程前需另行准备。

## 效果展示

![PBF 粒子缓存经 Houdini 重建后的水体渲染效果](video_review_v5_frames/frame_425.png)

展示内容包括水体主体、飞溅液滴和透明水材质。渲染使用已有粒子缓存，喷雾与泡沫通过粒子邻域、速度等属性筛选生成展示几何。

## 项目内容

- **PBF 复现与理解**：围绕位置预测、邻域搜索、密度约束迭代和速度更新，梳理论文算法与 CUDA 工程的对应关系。
- **数据衔接**：将逐帧粒子位置、速度及编号导入 Houdini，建立仿真帧与渲染帧的映射。
- **曲面重建**：使用粒子流体曲面及 VDB/SDF，将离散粒子转换为连续水面；分别处理主体与稀疏液滴，调整重建半径和平滑强度。
- **材质与渲染**：搭建透明水体材质、相机和灯光，通过 Karma XPU 输出图像序列，并使用 FFmpeg 合成动画。
- **结果检查**：使用辅助脚本比较缓存的位置、速度差异，检查帧衔接、粒子分布及曲面生成耗时。

## 技术栈

| 环节 | 技术 |
| --- | --- |
| 仿真工程 | CUDA、PBF |
| 数据交换 | CSV 粒子序列 |
| 场景自动化 | Python、Houdini Python API（`hou`） |
| 曲面与属性处理 | Houdini SOP、VEX、VDB/SDF |
| 渲染 | Solaris、MaterialX、Karma XPU |
| 动画合成 | FFmpeg、PowerShell |

## 算法与数据流程

PBF 将不可压缩性表示为密度约束：

$$
C_i(\mathbf{p}) = \frac{\rho_i}{\rho_0} - 1 = 0
$$

其中，$\rho_i$ 为粒子的局部密度，$\rho_0$ 为静止密度。算法通过迭代计算约束乘子与位置修正，使粒子密度接近目标密度。

```text
施加外力 → 预测位置 → 邻域搜索 → 密度约束与位置修正 → 更新速度、位置
                                      ↓
                              导出逐帧 CSV 缓存
                                      ↓
                  Houdini 导入 → 曲面重建 → 材质与灯光
                                      ↓
                         Karma XPU → PNG → MP4
```

V5 渲染脚本进一步根据邻域数量和高度调整主体粒子的重建尺度，并分别生成液滴、喷雾和泡沫几何。这些处理作用于可视化阶段，保留输入缓存中的粒子运动轨迹。

## 主要文件

| 文件 | 用途 |
| --- | --- |
| [create_houdini_particle_scene.py](create_houdini_particle_scene.py) | 读取 CSV，创建基础粒子、水面、相机和预览场景 |
| [create_water_v5_scene.py](create_water_v5_scene.py) | 基于 V4 场景生成 V5 水面、喷雾、泡沫与 XPU 渲染设置 |
| [cache_houdini_water_surface.py](cache_houdini_water_surface.py) | 将基础场景的水面几何缓存为 `.bgeo.sc` |
| [compare_pbf_sequences.py](compare_pbf_sequences.py) | 比较两组缓存的粒子位置与速度差异 |
| [find_pbf_splice_frame.py](find_pbf_splice_frame.py) | 搜索两段缓存中位置接近的帧，辅助检查衔接 |
| [scan_pbf_bbox.py](scan_pbf_bbox.py) | 扫描粒子高度范围，辅助选择观察帧 |
| [benchmark_v4_cook.py](benchmark_v4_cook.py) | 记录 V4 指定帧的曲面生成耗时及几何数量 |
| [convert_water_v3_mp4.ps1](convert_water_v3_mp4.ps1) | 将 V3 图像序列合成为 MP4 |
| [docs/position_based_fluids_reading_guide.md](docs/position_based_fluids_reading_guide.md) | PBF 论文与工程阅读笔记 |
| [pbf_grid_neighbor_flow.drawio](pbf_grid_neighbor_flow.drawio) | 网格邻域搜索流程图 |
| [PBF_与_Houdini渲染_四分钟汇报.pptx](PBF_与_Houdini渲染_四分钟汇报.pptx) | 项目汇报材料 |

## 运行说明

### 1. 准备环境与缓存

- 仿真部分需要另行准备原 CUDA 工程及其构建环境。
- 渲染部分需要支持相关 SOP、Solaris、MaterialX 和 Karma XPU 的 Houdini 环境；使用 Houdini 自带的 `hython` 执行依赖 `hou` 的脚本。
- 视频合成需要 FFmpeg，并将其加入 `PATH`。
- 修改相关脚本中的 `CACHE_DIR`、`SOURCE`、`OUTPUT`、`TEST_DIR`、`SEQUENCE_DIR` 等绝对路径；基础场景脚本内嵌的 `loader_code` 中也包含缓存路径，需要同步修改。

CSV 文件按 `pbf_00001.csv`、`pbf_00002.csv` 等名称连续编号，至少提供以下表头：

```csv
id,Px,Py,Pz,vx,vy,vz
```

`id` 为粒子编号，`Px/Py/Pz` 为位置，`vx/vy/vz` 为速度。缓存比较脚本按行比较编号相同的粒子，两组数据应保持粒子行顺序一致。

### 2. 创建 Houdini 场景

在已配置 `hython` 的 Houdini 命令行环境中执行。各版本脚本读取前一阶段保存的场景，首次生成 V5 时按以下顺序运行：

```powershell
hython .\create_houdini_particle_scene.py
hython .\fix_houdini_render_scene.py
hython .\create_and_test_karma_scene.py
hython .\create_water_v2_scene.py
hython .\create_water_v3_xpu_scene.py
hython .\create_v3_new814_scene.py
hython .\create_water_v4_scene.py
hython .\create_water_v5_scene.py
```

部分脚本会执行测试帧渲染。运行前应检查输入场景与输出路径，已有同名场景可能被保存覆盖。若已具备所需的 V4 场景，可从 V5 脚本开始。

现有后期版本按 **814 帧输入缓存、407 帧输出**设置，帧映射为 `min($F * 2 - 1, 814)`。更换缓存长度或播放节奏时，需要同步调整导入表达式、播放范围和渲染范围。

### 3. 渲染与合成

打开生成的 `pbf_water_karma_v5_final_xpu.hipnc`，检查 `/stage/render_water` 的输出路径和帧范围，再执行序列渲染。V5 脚本将正式序列设置为 1280 × 720，命名为 `water_v5.0001.png` 等。

在图像序列所在目录执行以下示例命令，以 24 fps 合成视频：

```powershell
ffmpeg -framerate 24 -start_number 1 -i "water_v5.%04d.png" -c:v libx264 -crf 18 -pix_fmt yuv420p -movflags +faststart "pbf_water_v5.mp4"
```

## 复现范围与说明

本项目侧重 PBF 算法复现学习及仿真到渲染的完整流程。当前目录未提供完整 CUDA 求解器与输入数据，以上步骤用于说明已有脚本的依赖和运行方式，仍需在原仿真工程及 Houdini 环境中执行验证。

项目保留了多版曲面与渲染效果，尚未提供统一环境下的仿真性能、密度误差或加速比基准。局部邻域数量用于辅助视觉分类，不直接等同于物理密度误差；喷雾和泡沫属于基于已有粒子的视觉处理。
