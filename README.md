# 司谦

浙江工业大学自动化专业 2027 届本科，方向是**机器人控制、状态估计和嵌入式软件**。  
连续三年参加智能车竞赛，做过空地协同系统的飞控软件、阿克曼小车的跟踪控制，以及可以部署到 MCU 的强化学习路径规划器。

目前正在找机器人控制、飞控或嵌入式软件方向的实习/校招机会。

## 代表项目

### [rl-pipeline](https://github.com/sq4250/rl-pipeline) — 强化学习路径规划与 MCU 部署

- 面向带运动学约束的多目标访问，把全局访问顺序和局部连续控制拆开处理。
- 搭建“冷启动 → 示范 → PPO 续训 → 蒸馏”的训练流程。
- 将 76.7K 参数教师策略蒸馏为 8.99K 参数学生网络，学生网络使用 ReLU 适配 MCU，并将输入归一化合并进第一层，导出 C 权重供 MCU 调用。
- 技术分享：[B站视频](https://www.bilibili.com/video/BV1RtbS6METf/)

### [空地协同智能车系统](https://github.com/sq4250/ackermann-uav-showcase) — 飞控软件与状态估计

- 团队项目，负责软件总体集成与联调，以及飞控状态估计、视觉坐标处理、强化学习规划器接入和双核通信调试。
- 使用 EKF/IEKF 融合 IMU、ToF 和视觉数据；实现四元数 EKF、卡方门控、ToF 安装角标定和 ZYZ 相机模型。
- 项目报告记录：实车横向跟踪误差约 1.4 cm，加速度前馈使无人机对车模加减速的跟随响应提升约 40%。
- 硬件由队友完成，我主要做软件。

### 阿克曼小车路径规划与跟踪 — 控制系统综合设计

- 横向采用 LQR 加前馈/增益调度，纵向采用 LADRC/降阶 LESO。
- 搭建包含规划器、车辆动力学、轮胎侧偏力和执行器延迟的仿真，用实车数据校准模型并分析横向扰动下的可观测性。

## 技术栈

- **控制与估计：** LQR、LADRC、串级 PID、EKF/IEKF、四元数姿态估计、IMU/ToF/视觉融合
- **规划与学习：** PPO、示范学习、策略蒸馏、TSP、MPC/SOCP（基础）
- **嵌入式：** C、Infineon CYT4BB7/CYT2BL3、IAR、UART/SPI/I2C、双核 IPC、实车调试
- **机器人软件：** C++、ROS Noetic、OpenCV、Eigen、Linux、Docker
- **工具：** Python、PyTorch、NumPy、Git、LaTeX

## 链接

- GitHub：[sq4250](https://github.com/sq4250)
- 技术分享：[B站视频](https://www.bilibili.com/video/BV1RtbS6METf/)
- 项目：[rl-pipeline](https://github.com/sq4250/rl-pipeline) · [空地协同展示](https://github.com/sq4250/ackermann-uav-showcase) · [beta](https://github.com/sq4250/beta) · [schuk](https://github.com/sq4250/schuk)
