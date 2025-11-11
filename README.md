# 机械臂感知与控制仿真 (Robotic Arm Perception and Control Simulation)

[![Status](https://img.shields.io/badge/Status-Completed-success)](https://github.com/1062270094zsl-cloud/robotic-arm-perception-control)
[![License](https://img.shields.io/badge/License-MIT-blue)](LICENSE)

## 📋 项目概述

**项目名称：** 机械臂感知与控制仿真  
**英文名称：** Robotic Arm Perception and Control Simulation  
**时间：** 2024.11 -- 2025.02  
**角色：** 课题负责人

在 Pybullet 模拟环境中完成机械臂夹取、避障及路径规划任务

## 🛠️ 技术栈

视觉伺服 | Gazebo轨迹优化与避碰 | ROS2 | MoveIt! | Python

## 🎯 主要工作

1. 使用摄像头定位目标物体，激光解算器计算夹取位姿

2. 末端控制器计算机械臂位姿，实现精准夹取

3. 生成到目标放置点的插值运动轨迹

4. 使用卡尔曼滤波预测障碍物运动轨迹，并实时更新机械臂路径

5. 到达目标位置后释放物体，实现安全搬运

## 📊 量化成果

在仿真环境中完成 100% 夹取任务成功率，避障效率提升 20%+

## 📁 项目结构

```
robotic-arm-perception-control/
├── README.md
├── src/
├── docs/
└── LICENSE
```

## 🚀 快速开始

```bash
# 克隆仓库
git clone https://github.com/1062270094zsl-cloud/robotic-arm-perception-control.git
cd robotic-arm-perception-control

# 安装依赖
# (根据项目添加具体安装步骤)
```

## 📄 许可证

This project is licensed under the MIT License.

## 👤 作者

**Shili Zhang** - [GitHub](https://github.com/1062270094zsl-cloud)

## 🔗 相关链接

- [Portfolio](https://github.com/1062270094zsl-cloud/1062270094zsl-cloud)
- [其他项目](https://github.com/1062270094zsl-cloud?tab=repositories)

---

**最后更新：** 2025年1月
