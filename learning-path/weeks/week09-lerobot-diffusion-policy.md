# Week 09｜LeRobot Diffusion Policy（复现 + 1 个最小对比）

本周目标：在 LeRobot 上稳定复现 Diffusion Policy，并做 **最小对比实验**。  
在 10h/周条件下，推荐对比项是：**不同 seed 的方差**（最稳、最容易写进教程）。

---

## 时间分配（10h）

- 阅读（1h）：回看 LeRobot 训练/评估命令与产物结构
- 动手（7h）：baseline（seed=0）→ ablation（seed=1）→ eval
- 复盘（2h）：写结果表格 + 结论

---

## 必读（本仓库）

- LeRobot 训练与评估命令：`README.md`（7.2）
- Diffusion Policy 综述（需要时再回看）：`README.md`（5.2）
- 复现实验 SOP（照 Week04 执行）：`learning-path/weeks/week04-reproducibility-sop.md`

---

## 动手任务（Checklist）

### A. Baseline：seed=0

- [ ] 按 `README.md` 7.2 跑通训练（baseline）
- [ ] 跑通评估（episodes 固定，例如 10）
- [ ] 记录：checkpoint 路径、指标、耗时、显存占用（大概即可）

### B. Ablation：seed=1（推荐最小对比）

- [ ] 保持所有配置不变，只改 seed=1 再跑一遍
- [ ] 跑同样的评估协议
- [ ] 记录同样的指标与产物路径

### C. 汇总成一张表（写进你的教程）

- [ ] 做一个对比表：seed=0 vs seed=1
- [ ] 至少包含：成功率、评估耗时/帧率（任选其一）、你观察到的失败模式差异

示例模板（直接填）：

| run | seed | success@N | eval episodes | 备注 |
|---|---:|---:|---:|---|
| baseline | 0 |  |  |  |
| ablation | 1 |  |  |  |

---

## 验收标准（本周必须全勾）

- [ ] 你有 2 个可复现 run（seed=0/1），并能清晰定位产物路径
- [ ] 你有一张对比表 + 2–3 条结论（写人话，不要堆术语）
- [ ] 你留下了 2 份实验记录（每个 run 一份）

---

## 常见坑（你很可能会遇到）

- 显存不够：优先减 batch / 分辨率 / 序列长度；先短跑验证；必要时用更小模型
- 指标抖动：先确认 eval 协议固定；再看 seed 方差（这也是你本周要做的对比）

---

## 下周衔接

下周做 VLA 最小闭环：不追 SOTA，只把“指令条件→动作”的数据与评测链路跑通。  

