# Skydive-Robotics: 用电脑操作智能体零样本控机器人的一周（生态记录）

- **arXiv**: 无（生态事件记录：Tutor/CloudChef/Runtime/Sharpa/Tuesday Labs/北大 PyRUA-Skydive 演示 + Awesome Skydive Robotics 清单） · **发布**: 2026-12-14 起 · **机构**: 多方（OpenAI Skydive 为被接对象）
- **路线**: E · 邻线——GUI-as-Embodiment（把机器人当网页点）
- **基座模型**: Skydive（GPT-6.1 Terra 实时电脑操控界面，~5Hz 观察-动作循环） · **动作接口**: 网页按钮/滑块（40mm 步长）→ 运动与夹爪命令；PyRUA-Skydive 变体加深度换算 3D 点击
- **环境**: 🧪sim（MuJoCo、宇树 G1）+ 🤖real（双臂、单臂、灵巧手） · **开源**: 📂open（Awesome Skydive Robotics 清单；PyRUA-Skydive 见 DAGroup）
- **Verif**: ✅ verified（多源报道 + 清单 + 延迟实测）

## 动机
OpenAI 12-14 发布的电脑操控界面被开发者"破圈"接进机器人：把相机流+控制按钮摆上网页，模型把机器人当又一个 app 点——零样本、无专用控制算法。

## 架构与机制
- **最小 harness**：四路相机流 + 按钮面板（移动/旋转/夹爪，点一下移 40mm），模型盯画面点按钮闭环修正。Tutor 演示中 Skydive **自主拖滑块改步长**（40→100mm 提速、临近目标降回 50/40mm 精调）。
- **PyRUA-Skydive**（北大 DAGroup，本库 PyRUA-Coder 同组）：15Hz 多相机流 + 深度把屏幕点击换算 3D 位置，文字指令/快捷键转机器人动作，接进 LIBERO / RoboDojo / RoboCasa365。
- **延迟实测**（42how，MuJoCo）：单步反应中位 0.63s、端到端循环 1.33s、冷启动 1.7s；Runtime 真机画大象 106s（~66 决策步，推理累计 ~40s），比 GPT-6 Astra 端到端快约 2×。

## 工具 / 接口
网页按钮（离散步长）或航点接口（见 SuperServo）；灵巧手侧 Sharpa CraftNet 配 System 0（竖钉子演示）。

## 评测与结果
一周内清单从 77 → **174 项目**（64+ 操作任务），覆盖机械臂/人形/灵巧手，宇树 G1、Galbot G1、节卡、OpenArmX 在列；代表结果：Tutor 双臂积木装盒 66s（首试、未剪辑）、CloudChef 礼盒组装（零样本、自纠）、仿真 G1 汽水罐进抽屉 37s、Tuesday Labs Voxel 分拣垃圾。NUS/NVIDIA 研究员 Jiafei Duan 称"第一次有通过**物理图灵测试**的感觉"。

## 关键结论与局限
验证了 RUA 核心论点（通用模型+视觉闭环+界面化动作=能干活），但只是其最薄形态：**40mm 步长/5Hz 循环/无力控无触觉**；单次演示 ≠ 分布泛化（模型-界面-机器人是联合决定的问题）；云端连续音视频流成本无公开口径。Astra 对照佐证必要性：直出关节角插头插接 11 次全挂。

## 与自改进的关系
**纯 L1（in-episode 恢复）**，无跨回合留存、动作集不扩张，不进 L1–L4 分级（L1 边界参考系）。记录价值：① 证明 RUA 接口层无壁垒（20 分钟搭桥），竞争点收缩到 System 0/1 与验证/资产层；② PyRUA-Skydive 与 SuperServo 是该生态向本库主线（RUA harness / 分层执行）回流的两个正式入口。
