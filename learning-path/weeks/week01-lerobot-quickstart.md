# Week 01｜LeRobot 快速开始（建立“可跑通”的最小闭环）

本周目标：**先跑起来**。你要在本周结束时拿到：checkpoint、评估指标、可复现实验记录。

---

## 时间分配（10h）

- 阅读（1h）：LeRobot 快速开始与训练/评估命令
- 动手（7h）：装环境 → 看数据 → 训练 → 评估 → 记录产物
- 复盘（2h）：填实验记录 + 周复盘

---

## 必读（本仓库）

- LeRobot 总入口与介绍：`README.md`（第 7 章）
- 快速开始（安装/训练/评估/数据集）：`README.md`（7.2–7.4）
- 环境与复现规范（先扫一遍即可）：`files/foundations/3.5-工程环境.md`

---

## 动手任务（Checklist）

### A. 环境与安装

- [ ] 创建环境并安装 LeRobot（照 `README.md` 7.2 的命令跑）
- [ ] 验证 Python 能 import：`python -c "import lerobot; print('lerobot ok')"`
- [ ] 记录依赖与 GPU 信息（写进实验记录模板）

### B. 数据集先看懂（不要直接训练）

- [ ] 跑通数据集可视化（照 `README.md` 7.2 的 Python 片段）
- [ ] 记下你看到的 `frame['observation'].keys()` 与 `frame['action']` 的形状/范围（写进实验记录）
- [ ] 明确一句话：这个数据集在学什么任务、动作是什么单位/尺度（哪怕是“我还不确定，但猜测是…”也行）

### C. 训练与评估（先短跑，再长跑）

- [ ] 跑一次训练（照 `README.md` 7.2 的训练命令）
- [ ] 找到训练输出目录（通常在 `outputs/` 或类似路径），把 checkpoint 路径记下来
- [ ] 跑一次评估（照 `README.md` 7.2 的评估命令，至少 `eval.n_episodes=10`）
- [ ] 如果训练时间过长：先确保“训练能跑 + eval 能跑”，再在空闲时间长跑

### D. 记录（这是你后续教程的底座）

- [ ] 用模板写一份实验记录：`learning-path/templates/experiment-log-template.md`
- [ ] 用模板写一份周复盘：`learning-path/templates/weekly-log-template.md`

---

## 验收标准（本周必须全勾）

- [ ] `LeRobotDataset("lerobot/pusht")` 能正常读取，且你记录了观测/动作字段
- [ ] 至少完成 1 次 `train` + 1 次 `eval`（10 episodes）
- [ ] 你能指出：checkpoint 在哪里、日志怎么看、指标叫什么
- [ ] 你留下了 1 份“别人照着能复现”的实验记录（命令 + 环境 + 结果 + 产物路径）

---

## 常见坑（12GB 显存优先看）

- OOM：先降 batch size / 分辨率 / 序列长度；能用就开 AMP（fp16/bf16）
- 训练很慢：先“短跑验证链路”，不要一上来追最优
- 数据下载卡住：确认网络与 Hugging Face 访问；必要时换 dataset（先跑通最重要）

---

## 下周衔接

下周你要把“LeRobot 在全栈里处于哪一层、你到底在优化什么指标”讲清楚：见 Week 02。

