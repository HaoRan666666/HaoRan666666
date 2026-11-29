<h1 align="center">Haoran Xu</h1>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com/?size=22&amp;duration=2600&amp;pause=1200&amp;color=4F76BA&amp;center=true&amp;vCenter=true&amp;width=480&amp;height=48&amp;lines=%E6%9C%BA%E5%99%A8%E4%BA%BA%E6%8A%80%E6%9C%AF%3B%E5%BC%BA%E5%8C%96%E5%AD%A6%E4%B9%A0%3B%E8%BF%90%E5%8A%A8%E6%8E%A7%E5%88%B6" alt="机器人技术 · 强化学习 · 运动控制">
</p>

<p align="center">
  <a href="https://haoran666666.github.io/"><img src="https://img.shields.io/badge/Portfolio-315A8A?style=flat-square" alt="个人作品集"></a>
  <a href="https://github.com/HaoRan666666"><img src="https://img.shields.io/badge/GitHub-344054?style=flat-square&amp;logo=github&amp;logoColor=white" alt="GitHub"></a>
  <a href="https://space.bilibili.com/150174163"><img src="https://img.shields.io/badge/Bilibili-8A345B?style=flat-square&amp;logo=bilibili&amp;logoColor=white" alt="哔哩哔哩"></a>
</p>

<p align="center"><a href="./README.md">English</a> · <strong>简体中文</strong></p>

---

## 👋 个人简介

我目前就读于南昌航空大学本科，专注于机器人强化学习运动控制。项目涵盖四足、四轮足及人形机器人，涉及基于模型的控制、强化学习策略训练、Sim-to-Sim 跨仿真验证与轮足机器人实机部署。

---

## 🔬 研究方向

**足式机器人强化学习** · **视觉感知运动控制** · **敏捷运动与跑酷** · **教师–学生策略蒸馏** · **Sim-to-Real 仿真到实机迁移**

---

## 📊 代表成果

**仿真结果**

- **Robocon WheelDog 四轮足机器人**攀上 **85 cm** 高台，无视觉通过 **25 cm** 台阶，实现后双轮平衡行驶，并在翻倒后自主起身。[Isaac Lab 与 MuJoCo 演示](https://github.com/HaoRan666666/Robocon_Wheeldog_2026#motion-showcase)
- **Unitree Go2 四足机器人**利用深度视觉攀爬 **25 cm** 台阶，并跨越最宽 **80 cm** 的沟壑。
- **21 自由度人形机器人**最高行走速度达到 **2 m/s**，自主起身成功率为 **95%**。

**轮足实机部署**使用 C++ 和 ROS 2 运行 ONNX 策略推理，通过 CAN 控制电机。[Dog_deploy](https://github.com/HaoRan666666/Dog_deploy)

---

## 🤖 代表项目

| 项目 | 技术路线 | 核心工作 | 代码仓库 |
| --- | --- | --- | --- |
| **四轮足机器人运动控制** | Isaac Lab、PPO、非对称 Actor–Critic、地形课程学习、地形自适应奖励 | 在 MuJoCo 中进行 Sim-to-Sim 验证，使用 C++、ROS 2 和 ONNX Runtime 完成轮足实机部署 | [Robocon_Wheeldog_2026](https://github.com/HaoRan666666/Robocon_Wheeldog_2026) · [Dog_train](https://github.com/HaoRan666666/Dog_train) · [Dog_deploy](https://github.com/HaoRan666666/Dog_deploy) |
| **四足机器人视觉感知运动控制** | MJLab、Unitree Go2、CNN + GRU 深度图像编码、参考 Extreme Parkour 的教师–学生训练框架 | 在仿真中验证视觉台阶攀爬和跨沟，探索梅花桩地形通行 | [Dog_mjlab（视觉台阶训练）](https://github.com/HaoRan666666/Dog_mjlab) |
| **人形机器人运动控制** | Isaac Lab、AMP、Mimic、动作重定向 | 拟人步态、舞蹈动作模仿、自主起身及 Sim-to-Sim 验证 | — |
| **基于模型的运动控制** | LQR、VMC、状态空间建模、动力学建模、状态观测器 | 轮腿底盘平衡控制与复杂地形通行，以及四足步态控制 | [Balance_chassis](https://github.com/HaoRan666666/Balance_chassis) · [Dog_VMC](https://github.com/HaoRan666666/Dog_VMC) |

---

## 🛠 技术栈

### 强化学习

![PyTorch](https://img.shields.io/badge/PyTorch-315A8A?style=flat-square) ![PPO](https://img.shields.io/badge/PPO-315A8A?style=flat-square) ![AMP](https://img.shields.io/badge/AMP-315A8A?style=flat-square) ![Mimic](https://img.shields.io/badge/Mimic-315A8A?style=flat-square) ![Teacher–Student](https://img.shields.io/badge/Teacher%E2%80%93Student-315A8A?style=flat-square)

### 仿真

![Isaac Lab](https://img.shields.io/badge/Isaac%20Lab-28615D?style=flat-square) ![Isaac Sim](https://img.shields.io/badge/Isaac%20Sim-28615D?style=flat-square) ![MuJoCo](https://img.shields.io/badge/MuJoCo-28615D?style=flat-square) ![MJLab](https://img.shields.io/badge/MJLab-28615D?style=flat-square)

### 运动控制

![LQR](https://img.shields.io/badge/LQR-5E4B83?style=flat-square) ![VMC](https://img.shields.io/badge/VMC-5E4B83?style=flat-square) ![PID](https://img.shields.io/badge/PID-5E4B83?style=flat-square) ![Dynamics](https://img.shields.io/badge/Dynamics-5E4B83?style=flat-square) ![MATLAB](https://img.shields.io/badge/MATLAB-5E4B83?style=flat-square)

### 编程与部署

![Python](https://img.shields.io/badge/Python-344054?style=flat-square) ![C](https://img.shields.io/badge/C-344054?style=flat-square) ![C++](https://img.shields.io/badge/C%2B%2B-344054?style=flat-square) ![ROS 2](https://img.shields.io/badge/ROS%202-344054?style=flat-square) ![ONNX](https://img.shields.io/badge/ONNX-344054?style=flat-square) ![Linux](https://img.shields.io/badge/Linux-344054?style=flat-square) ![Git](https://img.shields.io/badge/Git-344054?style=flat-square) ![STM32](https://img.shields.io/badge/STM32-344054?style=flat-square) ![CAN](https://img.shields.io/badge/CAN-344054?style=flat-square)

---

## 📫 联系方式

[![GitHub](https://img.shields.io/badge/GitHub-344054?style=flat-square&logo=github&logoColor=white)](https://github.com/HaoRan666666) [![个人作品集](https://img.shields.io/badge/Portfolio-315A8A?style=flat-square)](https://haoran666666.github.io/) [![哔哩哔哩](https://img.shields.io/badge/Bilibili-8A345B?style=flat-square&logo=bilibili&logoColor=white)](https://space.bilibili.com/150174163) [![邮箱](https://img.shields.io/badge/Email-28615D?style=flat-square)](mailto:3126718011@qq.com)
