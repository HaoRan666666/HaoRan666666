<h1 align="center">Haoran Xu</h1>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com/?size=22&amp;duration=2600&amp;pause=1200&amp;color=4F76BA&amp;center=true&amp;vCenter=true&amp;width=480&amp;height=48&amp;lines=Robotics%3BReinforcement%20Learning%3BLocomotion%20Control" alt="Robotics · Reinforcement Learning · Locomotion Control">
</p>

<p align="center">
  <a href="https://haoran666666.github.io/"><img src="https://img.shields.io/badge/Portfolio-315A8A?style=flat-square" alt="Portfolio"></a>
  <a href="https://github.com/HaoRan666666"><img src="https://img.shields.io/badge/GitHub-344054?style=flat-square&amp;logo=github&amp;logoColor=white" alt="GitHub"></a>
  <a href="https://space.bilibili.com/150174163"><img src="https://img.shields.io/badge/Bilibili-8A345B?style=flat-square&amp;logo=bilibili&amp;logoColor=white" alt="Bilibili"></a>
</p>

---

## 👋 About Me

I'm an undergraduate at Nanchang Hangkong University focused on reinforcement learning for robot locomotion. I work with quadrupeds, four-wheeled legged robots, and humanoids. My work spans model-based control, policy training, Sim-to-Sim validation, and deployment on wheeled-legged hardware.

<details>
<summary>中文个人简介</summary>

我目前就读于南昌航空大学本科，专注于机器人强化学习运动控制。项目涵盖四足、四轮足及人形机器人，涉及传统模型控制、强化学习策略训练、Sim-to-Sim 验证与轮足机器人实机部署。

</details>

---

## 🔬 Current Research

**Reinforcement Learning for Legged Robots** · **Perceptive Locomotion** · **Agile Locomotion & Parkour** · **Teacher–Student Policy Distillation** · **Sim-to-Real Transfer**

---

## 📊 Highlights

**Simulation results**

- **Robocon WheelDog** — climbed an **85 cm** platform, traversed **25 cm** steps without vision, balanced and drove on its rear wheels, and recovered autonomously from a fall. [Isaac Lab and MuJoCo demos](https://github.com/HaoRan666666/Robocon_Wheeldog_2026#motion-showcase)
- **Unitree Go2** — climbed **25 cm** steps using depth vision and crossed gaps up to **80 cm** wide.
- **21-DoF humanoid** — reached **2 m/s** walking speed and achieved a **95%** get-up success rate.

**Hardware deployment** — C++ and ROS 2 runtime for ONNX policy inference and CAN motor control on the four-wheeled legged robot. [Dog_deploy](https://github.com/HaoRan666666/Dog_deploy)

---

## 🤖 Selected Projects

| Project | Approach | Core work | Repository |
| --- | --- | --- | --- |
| **Wheel-Legged Robot Locomotion** | Isaac Lab, PPO, asymmetric actor–critic, terrain curriculum and terrain-adaptive rewards | Sim-to-Sim validation in MuJoCo and C++/ROS 2 deployment with ONNX Runtime | [Robocon_Wheeldog_2026](https://github.com/HaoRan666666/Robocon_Wheeldog_2026) · [Dog_train](https://github.com/HaoRan666666/Dog_train) · [Dog_deploy](https://github.com/HaoRan666666/Dog_deploy) |
| **Perceptive Quadruped Locomotion** | MJLab, Unitree Go2, CNN + GRU depth encoding, teacher–student training inspired by Extreme Parkour | Vision-based stair climbing and gap crossing in simulation, with exploratory work on stepping-stone terrain | [Dog_mjlab (visual stair training)](https://github.com/HaoRan666666/Dog_mjlab) |
| **Humanoid Robot Locomotion** | Isaac Lab, AMP, Mimic, motion retargeting | Human-like gait, dance imitation, and autonomous get-up with Sim-to-Sim validation | — |
| **Model-Based Motion Control** | LQR, VMC, state-space and dynamics modeling, state observers | Wheeled-leg chassis stabilization and rough-terrain traversal, plus quadruped gait control | [Balance_chassis](https://github.com/HaoRan666666/Balance_chassis) · [Dog_VMC](https://github.com/HaoRan666666/Dog_VMC) |

<a href="https://github.com/HaoRan666666/Robocon_Wheeldog_2026#motion-showcase"><img src="https://raw.githubusercontent.com/HaoRan666666/Robocon_Wheeldog_2026/main/docs/media/platform_mujoco.gif" width="400" alt="WheelDog climbing an 85 cm platform in MuJoCo simulation"></a>

*WheelDog platform climbing in MuJoCo.*

---

## 🛠 Technical Stack

### Reinforcement Learning

![PyTorch](https://img.shields.io/badge/PyTorch-315A8A?style=flat-square) ![PPO](https://img.shields.io/badge/PPO-315A8A?style=flat-square) ![AMP](https://img.shields.io/badge/AMP-315A8A?style=flat-square) ![Mimic](https://img.shields.io/badge/Mimic-315A8A?style=flat-square) ![Teacher–Student](https://img.shields.io/badge/Teacher%E2%80%93Student-315A8A?style=flat-square)

### Simulation

![Isaac Lab](https://img.shields.io/badge/Isaac%20Lab-28615D?style=flat-square) ![Isaac Sim](https://img.shields.io/badge/Isaac%20Sim-28615D?style=flat-square) ![MuJoCo](https://img.shields.io/badge/MuJoCo-28615D?style=flat-square) ![MJLab](https://img.shields.io/badge/MJLab-28615D?style=flat-square)

### Motion Control

![LQR](https://img.shields.io/badge/LQR-5E4B83?style=flat-square) ![VMC](https://img.shields.io/badge/VMC-5E4B83?style=flat-square) ![PID](https://img.shields.io/badge/PID-5E4B83?style=flat-square) ![Dynamics](https://img.shields.io/badge/Dynamics-5E4B83?style=flat-square) ![MATLAB](https://img.shields.io/badge/MATLAB-5E4B83?style=flat-square)

### Programming & Deployment

![Python](https://img.shields.io/badge/Python-344054?style=flat-square) ![C](https://img.shields.io/badge/C-344054?style=flat-square) ![C++](https://img.shields.io/badge/C%2B%2B-344054?style=flat-square) ![ROS 2](https://img.shields.io/badge/ROS%202-344054?style=flat-square) ![ONNX](https://img.shields.io/badge/ONNX-344054?style=flat-square) ![Linux](https://img.shields.io/badge/Linux-344054?style=flat-square) ![Git](https://img.shields.io/badge/Git-344054?style=flat-square) ![STM32](https://img.shields.io/badge/STM32-344054?style=flat-square) ![CAN](https://img.shields.io/badge/CAN-344054?style=flat-square)

---

## 📫 Connect with Me

[![GitHub](https://img.shields.io/badge/GitHub-344054?style=flat-square&logo=github&logoColor=white)](https://github.com/HaoRan666666) [![Portfolio](https://img.shields.io/badge/Portfolio-315A8A?style=flat-square)](https://haoran666666.github.io/) [![Bilibili](https://img.shields.io/badge/Bilibili-8A345B?style=flat-square&logo=bilibili&logoColor=white)](https://space.bilibili.com/150174163) [![Email](https://img.shields.io/badge/Email-28615D?style=flat-square)](mailto:3126718011@qq.com)
