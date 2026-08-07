# Vln_nav

面向宇树 Unitree G1 的视觉-语言导航（VLN）实验项目。系统把离线视觉记忆、向量检索、LLM 语义理解和 ROS 导航连接起来，并包含 G1 底盘控制、Livox MID360 驱动和 FAST-LIO/Open3D 定位方案。

## 项目结构

| 目录 | 作用 |
| --- | --- |
| `memory/` | rosbag 图像/里程计提取、视觉记忆向量库、LLM 检索与 ROS1/ROS2 导航入口 |
| `FAST_LIO_LOCALIZATION_HUMANOID/` | 针对 G1 头部倒置 MID360 的驱动、FAST-LIO、Open3D 定位和 move_base 配置 |
| `g1_base_controller/` | G1 行走控制与遥控器急停脚本 |
| `unitree_sdk2_python/` | Unitree SDK2 Python 代码及示例（保留其上游许可证） |
| `memory/src/prompts/` | 意图分析和答案生成提示词 |

运行生成的 rosbag、图像、向量数据库、点云地图、日志和大体积演示媒体不纳入版本库，详见 `.gitignore`。请使用自己的数据生成这些文件。

## 环境

推荐 Ubuntu 20.04、ROS Noetic、Python 3.10 和 NVIDIA GPU。ROS2 入口需要对应的 ROS2 发行版。定位模块还依赖 PCL、Eigen、Livox-SDK/Livox-SDK2、Open3D 和 catkin；具体依赖以各 ROS package 的 `package.xml` 为准。

Python 依赖（按需安装）：

```bash
pip install pyyaml numpy opencv-python sentence-transformers transformers==4.51.3 \
  accelerate qwen-vl-utils[decord] modelscope dashscope openai==0.28
```

Unitree SDK2 的安装和网络配置请参考其 [上游文档](https://github.com/unitreerobotics/unitree_sdk2_python)。

## 配置密钥

```bash
cp .env.example .env
set -a; source .env; set +a
cp memory/src/config/config.example.yaml memory/src/config/config.yaml
```

不要把 `.env` 或 `memory/src/config/config.yaml` 提交到 Git。`config.yaml` 中的路径默认相对于 `memory/src`，可按实际数据位置修改。

## 使用流程

### 1. 生成视觉记忆

在 ROS 环境中从 rosbag 提取图像和位姿：

```bash
cd memory/src
python rosbags_process.py BAG_FILE --image_topic IMAGE_TOPIC --odom_topic ODOM_TOPIC
```

使用 DashScope Qwen-VL API 或本地 Qwen-VL 模型构建向量库：

```bash
python build_database_QwenAPI.py
# 或
python build_database_QwenLocalModel.py
```

输出写入 `memory/data/`，该目录默认被忽略。

### 2. 构建定位与导航工作区

将 `FAST_LIO_LOCALIZATION_HUMANOID/` 放入独立 catkin workspace 的 `src/`，安装 Livox SDK 后构建：

```bash
cd ~/ros_ws
catkin_make -DROS_EDITION=ROS1 \
  -DOpen3D_DIR=/path/to/open3d/lib/cmake/Open3D
source devel/setup.bash
```

修改 `livox_ros_driver2/config/MID360_config.json` 中的网卡 IP 和 MID360 外参，并在 `open3d_loc/launch/open3d_loc_g1.launch` 中指定自己的 `.pcd`/`.ply` 地图。

### 3. 启动机器人导航

```bash
roslaunch navigation nav_test.launch
roslaunch livox_ros_driver2 msg_MID360.launch
roslaunch open3d_loc localization_3d_g1.launch
```

在 RViz 中使用 `2D Pose Estimate` 初始化定位。启动 G1 底盘控制：

```bash
cd g1_base_controller/loco
./g1_base_control.sh start
# 停止：./g1_base_control.sh stop
```

### 4. 启动 VLN

```bash
cd memory/src
python navigator_with_api.py config/config.yaml
python multi_step_navigation_ros.py       # 多目标（实验性）
python multi_step_navigation_test.py      # 不连接真实导航的检索测试
python navigator_with_api_audio.py config/config.yaml <network-interface>
```

ROS2 使用对应的 `*_ros2.py` 入口，并先 source ROS2 工作区。

## 安全与数据

本项目涉及真实机器人运动。请先在空旷区域验证速度、坐标系、急停和 `move_base` 状态，再连接机器人。API 密钥、机器人网络配置、rosbag、相机图像、地图和向量数据库可能包含敏感信息，不要公开上传。

## 致谢与许可证

定位部分基于 [FAST-LIO2](https://github.com/hku-mars/FAST_LIO)、[FAST_LIO_LOCALIZATION_HUMANOID](https://github.com/deepglint/FAST_LIO_LOCALIZATION_HUMANOID) 和 Livox 驱动；Unitree SDK2、RapidJSON 及其他第三方组件保留各自目录中的许可证文件。项目自有代码的发布许可请以仓库维护者后续声明为准。
