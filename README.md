# spaitial-mllm（解决3D）
Spatial-MLLM，用于从纯 2D 观测中进行基于视觉的空间推理模型有两个视觉编码器：
语义编码器（2D）：用 CLIP 或 ViT 提取语义特征。
空间编码器（3D）：从视觉几何模型主干初始化，提取 3D 结构特征。
然后，这两个特征会被一个连接器整合，生成统一的视觉 token。
提出了一种空间感知的帧采样策略
构建了 Spatial-MLLM-120k 数据集（SFT和GRPO训练）

释放由前馈视觉几何基础模型提供的强大结构先验 
1.Dust3R 一个通用的 两图像几何理解模型（双图）
2.VGGT 大统一模型（多图）
3.MegaSAM 从动态视频恢复3D结构（视频）

首先将相对较多的帧输入空间编码器，并将生成的 3D 特
征解码为体素网格。随后，帧选择任务被重新表述为这些体素上的最大覆盖问题，我们采用
贪心算法来解决这一问题。

<img width="1230" height="601" alt="image" src="https://github.com/user-attachments/assets/4308e4bc-5190-4afc-8835-bd90fee39dbe" />

Spatial-MLLM 基于Qwen2.5-VL和VGGT构建
