# 幻尔小车走廊避障 · Soft Actor-Critic

[![Gazebo 走廊仿真与幻尔小车真机避障，点击观看有声原片](docs/preview.webp)](https://daomeidexiaozhu.github.io/HiwonderCar-SACNavigation/)

**[▶ 播放完整视频](https://daomeidexiaozhu.github.io/HiwonderCar-SACNavigation/)**　·　[下载 MP4 原片](https://daomeidexiaozhu.github.io/HiwonderCar-SACNavigation/SAC.mp4)　·　720p / 25 fps / 1 分 34 秒

在 Gazebo 中训练麦轮小车穿过有静态和移动障碍物的走廊，再把 SAC 策略部署到幻尔 ROS 2 小车。视频开头展示仿真场景，随后切换到真实走廊，可以观察小车遇到行人和移动纸板时的转向与减速。

## 策略如何控制小车

策略每次接收 **95 维状态**，输出前进速度和转向角速度。默认目标点为起点坐标系中的 `(7.3, 0)` 米。

| 输入 | 维度 | 含义 |
|---|---:|---|
| 激光扫描 | 90 | 不同方向的归一化障碍物距离 |
| 相对目标 | 3 | 目标在 X、Y 方向的归一化位置差，以及航向误差 |
| 当前运动 | 2 | 前向线速度和绕竖直轴的角速度 |

训练时，[SAC 智能体](hallway_pkg/hallway_pkg/sac_simulation.py) 用经验回放更新 Actor、双 Q 网络和熵系数。奖励综合考虑接近目标的进度、朝向、通行间隙、速度以及靠近障碍物的风险。在仿真中，距终点不超过 0.2 米为到达条件；碰撞、车体倾斜超限或达到 500 步也会结束回合。

## 仿真和真机的差异

- **雷达。** [雷达桥接节点](hallway_pkg/hallway_pkg/lidar_bridge.py) 将点数变化的 `/scan_raw` 重采样为 360 点并发布到 `/scan`。[真机环境节点](hallway_pkg/hallway_pkg/nodes_reality.py) 再取 90 点供策略使用。实车的零值可能表示过近或超出量程，预处理中的启发式判断会影响避障。
- **定位。** 仿真使用 Gazebo 状态，实车从 `map → base_link` 的 TF 变换读取位姿，以启动时的位姿为参考，并从 `/odom` 读取速度。
- **控制。** [真机推理循环](hallway_pkg/hallway_pkg/run_reality.py) 按 10 Hz 调用 Actor，使用策略均值，将第一维动作乘以 0.5，再通过 `/cmd_vel` 下发线速度与角速度。实际响应还受定位和通信延迟影响。

## 运行 Gazebo 训练

原实验环境为 Ubuntu 22.04、ROS 2 Humble 和 Python 3.10。使用已安装 Gazebo Classic、`gazebo_ros`、Xacro、PyTorch、NumPy 和 Matplotlib 的环境。以下命令在独立的 ROS 2 工作空间中执行。

```bash
source /opt/ros/humble/setup.bash
mkdir -p ~/sac_ws/src
cd ~/sac_ws
git clone https://github.com/DaoMeiDeXiaoZhu/HiwonderCar-SACNavigation.git src/HiwonderCar-SACNavigation
colcon build --symlink-install --packages-select hallway_pkg
source install/setup.bash
ros2 launch hallway_pkg simulation.launch.py
```

[仿真启动文件](hallway_pkg/launch/simulation.launch.py) 加载[走廊场景](hallway_pkg/world/hallway.world)和[麦轮底盘](hallway_pkg/urdf/mecanum.xacro)，启动[移动障碍物](hallway_pkg/hallway_pkg/obstacle_move.py)与[训练循环](hallway_pkg/hallway_pkg/run_simulation.py)。默认训练 5,000 回合，每 100 回合保存一次 `checkpoint.pth`。保存目录按运行时的 `sac_simulation.py` 所在目录确定。

## 真机部署前的检查

仓库附带 [actor_prama.pth](hallway_pkg/checkpoint/actor_prama.pth)。当前版本的启动配置、Python 导入和权重路径存在以下差异，按原样启动可能无法加载策略。

| 检查项 | 需要对齐的地方 |
|---|---|
| 节点名称 | [reality.launch.py](hallway_pkg/launch/reality.launch.py) 调用 `inference_actor`，而 [setup.py](hallway_pkg/setup.py) 注册的是 `run_reality`。将启动文件中的可执行名改为 `run_reality`。 |
| 包内导入 | 将 `run_reality.py` 中的 `from sac_reality import *` 改为 `from .sac_reality import Actor, get_state, load_actor`。 |
| 权重安装 | `setup.py` 从 `checkpoint_pth/*.pth` 收集文件，现有权重位于 `checkpoint/`。将源匹配规则改为 `checkpoint/*.pth`，保留安装目标目录 `checkpoint_pth`。 |
| 权重加载 | [sac_reality.py](hallway_pkg/hallway_pkg/sac_reality.py) 的 `load_actor` 查找 `real_env_navigation_pkg`。本仓库的包名为 `hallway_pkg`，需要同步修改。 |

完成上述调整后重新编译并加载工作空间。启动文件会重置里程计、运行雷达桥接和 `slam_toolbox`，随后自动启动推理。先确认雷达安装偏移、目标方向、速度限制及独立急停，再在隔离场地验证。**仿真中的到达判定没有直接用于真机自动停车。**

```bash
cd ~/sac_ws
colcon build --symlink-install --packages-select hallway_pkg
source install/setup.bash
ros2 launch hallway_pkg reality.launch.py
```

<details>
<summary>查看原项目结构图</summary>

![hallway_pkg 项目结构](https://github.com/user-attachments/assets/57ea2699-7720-4e5d-967f-9ba64bd90cf0)

</details>
