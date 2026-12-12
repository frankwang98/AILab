# AILab

**AI Engineering Laboratory · 人工智能工程实验室**

[![quality](https://github.com/frankwang98/AILab/actions/workflows/quality.yml/badge.svg)](https://github.com/frankwang98/AILab/actions/workflows/quality.yml)

AILab 是面向人工智能工程的实践项目，覆盖模型训练、视觉感知、C++ 推理部署和端到端驾驶闭环验证。以可运行、可复现、可测试的实验为核心，与 [ROS2Drive](https://github.com/frankwang98/ROS2Drive) 的机器人系统工程方向互补。

当前重点是 PyTorch、MNN、NCNN、TensorRT 和 ROS 工程集成；ONNX Runtime 与可视化 Studio 属于后续规划；LLM/Agent 已建立知识地图和实验路线，尚未实现运行时代码。

> 理论知识地图见 [awesome_hub](https://github.com/frankwang98/awesome_hub)。本仓库对应其中“感知 → 部署”的动手实验；两者可以配合学习。

## 技术方向

| 方向 | 实践入口 |
| --- | --- |
| Learning | [入门教程](tutorials/) · [PyTorch](pytorch_example/) |
| Perception | [视觉与端到端驾驶](projects/end_to_end_driving/) |
| Inference | [C++ 推理部署](docs/cpp-inference.md) |
| Agents | [知识地图与实验路线](agents/README.md) · [工程指南](docs/agent-engineering.md)（规划阶段） |

## 从哪里开始

| 阶段 | 你会学到 | 实践入口 |
| --- | --- | --- |
| 0. 准备环境 | Python、虚拟环境、CPU/GPU 的区别 | [环境搭建](docs/environment.md) |
| 1. 第一个模型 | 张量、训练集、损失、梯度、验证、推理 | [10 分钟训练线性模型](docs/first-model.md) |
| 2. 第一个分类器 | 概率、交叉熵、准确率、混淆矩阵 | [二维三分类实验](docs/first-classifier.md) |
| 3. 图像分类 | 数据加载、分类与神经网络 | `pytorch_example/01-basics` |
| 4. 视觉网络 | CNN、RNN、ResNet、GAN、VAE | `pytorch_example/02-intermediate`、`03-advanced` |
| 5. 自有数据 | 训练和加载嘴部分类模型 | `pytorch_example/lenet_mouth` |
| 6. C++ 推理 | 模型文件、前后处理、MNN / NCNN | [C++ 部署](docs/cpp-inference.md) |
| 7. 端到端学习 | 行为克隆、开环与闭环评测 | [端到端驾驶实验](projects/end_to_end_driving/README.md) |
| 8. 工程部署 | TensorRT、YOLO、BEV、ROS | `tensorrt_example`、`pytorch_example/yolov5`、`yolop` |

完整顺序、每阶段目标和练习见 [AI 学习路线](docs/learning-path.md)。第一次学习建议只运行第一课，不要一次安装所有子项目的依赖。

## 10 分钟跑通第一课

```bash
python3 -m venv .venv
source .venv/bin/activate             # Windows: .venv\Scripts\activate
python -m pip install -r tutorials/requirements.txt \
  --index-url https://download.pytorch.org/whl/cpu
python tutorials/01-first-model/train.py
```

程序会学习接近 `y = 2x + 1` 的规律，在 `runs/first-model/` 保存模型与训练指标，再重新加载模型预测 `x=3`。逐行讲解和实验题见 [第一课](docs/first-model.md)。

完成后运行第二课，第一次直观看到分类边界：

```bash
python tutorials/02-first-classifier/train.py
python tutorials/02-first-classifier/infer.py --x 1.4 --y -0.7
```

## C++ 推理快速入口

公共构建入口默认只编译不依赖推理框架的回归测试：

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j
ctest --test-dir build --output-on-failure
```

选择一个后端，再给出已经安装的 SDK：

```bash
cmake -S . -B build-mnn -DDEMO_BUILD_MNN=ON -DMNN_ROOT=/opt/MNN
cmake --build build-mnn -j
./build-mnn/mnn_example/src/mnn_classifier \
  --image photo.jpg --models /path/to/mnn-models --output result.jpg

cmake -S . -B build-ncnn -DDEMO_BUILD_NCNN=ON -Dncnn_DIR=/opt/ncnn/lib/cmake/ncnn
cmake --build build-ncnn -j
./build-ncnn/ncnn_example/src/ncnn_classifier \
  --image photo.jpg --models /path/to/ncnn-models --output result.jpg
```

命令默认保存结果，只有传 `--show` 才打开窗口，适合服务器和 CI。模型清单与转换来源见 [模型文件说明](docs/models.md)，故障排查见 [常见问题](docs/troubleshooting.md)。

## 仓库结构

```text
AILab/
├── agents/             # Agent 知识地图与实验规划
├── tutorials/          # CPU 入门实验
├── pytorch_example/    # 模型训练与视觉案例
├── projects/           # 端到端驾驶闭环实验
├── mnn_example/        # MNN C++ 推理
├── ncnn_example/       # NCNN C++ 推理
├── tensorrt_example/   # GPU 推理与 ROS 部署
├── common/             # 公共组件
├── cmake/              # 构建辅助
├── tests/              # 回归测试
└── docs/               # 学习与部署文档
```

- `tutorials/`：为初学者新增的、可独立运行的小实验；前两课都只需要 CPU。
- `projects/end_to_end_driving/`：状态到控制、图像到控制、图像到轨迹点及外部数据契约。
- `pytorch_example/`：作者历史训练示例，以及 YOLOP / YOLOv5 等完整项目。
- `mnn_example/`、`ncnn_example/`：轻量 C++ 端侧推理。
- `tensorrt_example/`：TensorRT、BEV、PointPillars 和 ROS 部署案例。
- `common/`、`tests/`：统一 CLI、标签解析及回归测试。

## 验证范围

原有示例来自作者过去的本地真实测试，旧说明保存在各模块的 `README.legacy.md`。此前维护记录显示已验证两节 CPU 入门课、端到端策略的训练与闭环评测、公共回归测试，以及 MNN 2.9.3 的完整编译与生命周期测试；深层目录包含若干上游项目，各自依赖、模型和硬件不同，需按对应目录说明运行。CI 负责重复检查代码格式、公共 C++ 测试、入门训练和端到端闭环指标，不会把缺少模型权重或 GPU 的项目标为已验证。

## 发展路线

- 优先统一实验入口、依赖说明和测试规范，保持现有案例可用。
- 按需增加 ONNX Runtime 等推理后端，避免重复封装。
- 按 [Agent 实验路线](agents/README.md) 逐步实现最小执行循环、MCP 和工具调用；探索无需额外服务器的实验可视化。

## 参与维护

新增教程时请说明学习目标、前置知识、运行命令、预期现象和练习；新增部署案例时请记录框架版本、模型来源、预处理、输出格式与验证环境。C++ 提交运行 `clang-format -i`，仓库格式由 `.clang-format` 统一。
