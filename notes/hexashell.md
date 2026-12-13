# HexaShell: A Thin Harness for Exploring the Limits of VLM Agents as Robot Coding Agents

- **arXiv**: [2610.23479](https://arxiv.org/html/2610.23479v1) · **v1**: 2026-10（背景基准） · **机构**: 未在摘要中列明
- **路线**: A · 薄 harness + CaP（背景基准，后续 Harness²/2612.12633 由此演化）
- **基座模型**: Codex + GPT-6-Astra（medium reasoning），acting agent 与 optimizer agent 同模型 · **动作接口**: 每轮一个 Python cell 操作小 robot API
- **环境**: 🧪sim（RoboDojo，四仿真共享）+ 🤖real（同循环；无 SAM3 时模型自挑像素） · **开源**: ⚠️ 未注明
- **Verif**: ✅ full（HTML 方法 + 实验片段）

## 动机
追问：coding agent 像写代码一样在机器人上干活，能走多远、卡在哪？harness 刻意做薄——agent 拿到一条命令 `robo`、三张带标定的 RGB 图、一页手册；harness 只负责把命令转成关节运动，不替 agent 做决策。

## 架构与机制
- **Acting agent** 用当前工具试一个布局；**失败后 optimizer agent**（同模型）像读失败测试一样读 episode，写/修一个带单元测试的工具，再重试同一布局。
- 学到的东西存为**工具**（小程序，给 `robo` 加命令），只能用机器人可观测信息；下一轮 episode 加载。
- **定位走三角化而非深度网络**：标定相机 + 已知腕部位置，两相机射线交汇定 3D 点；桌面点用射线-平面交汇；单视角不足时移动腕部相机主动感知。
- 工具在每任务 10 个布局上构建、冻结，再在 10 个新布局上测。

## 工具 / 接口
SAM 3 分割、NumPy/OpenCV 几何、三角化定位工具、可插拔小工具库；服务端校验命令、2cm 间距直线笛卡尔插值、cuRobo 逐路点 IK、梯形轮廓限时，25 Hz 采样。

## 评测与结果
- RoboDojo 42 任务：**39.7%** SR，进度分 **48.0**（榜单 SOTA）。
- 接触决定成败：推送 92.5%、记忆任务 65.0%，紧密插入仅 8.3%；杂乱（+13–18 物体）保持 95% 成功率。
- 同 harness/loop/模型下，三角化比 Depth Anything V2 高 **8.7 分**；成对布局 57 胜 23 负。
- 修复一轮中位 6.3 分钟；无需机器人数据、训练或改模型。

## 关键结论与局限
- 边界在接触而非感知/记忆：定位可靠的任务强，紧密插入弱。
- 失败分两类：感知缺口（agent 自称成功被检查器拒）vs 执行缺口（步数耗尽）。

## 与自改进的关系
工具带单元测试、跨 episode 加载，但新增工具只是**封装现有 API 的小程序**，未见此前做不到的新动作技能 → **L2 边界**（工具库留存，动作集基本不变）；其 optimizer 修复 loop 是 Harness²/URAI 类 L3 路线的直接前身。
