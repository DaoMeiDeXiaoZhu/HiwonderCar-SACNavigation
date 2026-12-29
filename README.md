# MecanumCar-SACNavigation

麦轮小车走廊避障 · ROS 2、Gazebo 仿真训练与 SAC 激光雷达导航。

策略根据激光雷达观测在走廊中绕开静态和移动障碍物。训练使用 Gazebo 定位真值，实车部署依赖 SLAM，定位误差和通信延迟都会影响避障表现。

## 走廊避障演示

https://github.com/user-attachments/assets/5e40f69c-c284-4839-8dde-206e5527fed6

## 运行方式

使用 Ubuntu 22.04、ROS 2 Humble 和 Python 3.10.12。退出 Conda，加载 ROS 2 环境，并将 [hallway_pkg](hallway_pkg/) 放到工作空间的 `src/` 下。在工作空间根目录编译。

```bash
colcon build --packages-select hallway_pkg
source install/setup.bash
```

| 场景 | 启动命令 | 程序入口 |
|---|---|---|
| Gazebo 训练 | `ros2 launch hallway_pkg simulation.launch.py` | [run_simulation.py](hallway_pkg/hallway_pkg/run_simulation.py) |
| 真机推理 | `ros2 launch hallway_pkg reality.launch.py` | [run_reality.py](hallway_pkg/hallway_pkg/run_reality.py) |

部署前核对 [策略权重](hallway_pkg/checkpoint/actor_prama.pth) 的加载路径和雷达话题。先在可控环境检查底盘响应。

## 仿真与实车的雷达差异

[lidar_bridge.py](hallway_pkg/hallway_pkg/lidar_bridge.py) 将 `/scan_raw` 中数量不固定的距离值重采样为 360 点，再发布到 `/scan`。实车可能把超出量程和距离过近都报告为零。仿真侧也将无穷远转换为零，并用启发式规则区分两种情况，误判会影响训练稳定性。

## 项目结构

<img width="3735" height="730" alt="yuque_diagram" src="https://github.com/user-attachments/assets/57ea2699-7720-4e5d-967f-9ba64bd90cf0" />

- [仿真节点与 SAC 实现](hallway_pkg/hallway_pkg/) 包括移动障碍物控制、话题收发、经验回放和策略更新。
- [场景](hallway_pkg/world/) 与 [底盘模型](hallway_pkg/urdf/) 定义训练环境。[安装脚本](hallway_pkg/setup.py) 负责注册程序和资源。

## 已知限制

- 仿真与真机在地面摩擦、雷达精度和时延上存在差异，训练奖励仍有波动。
- 可通过注入定位噪声和时延来测试策略鲁棒性。若服务器往返通信耗时较长，可对比车载推理的延迟。
