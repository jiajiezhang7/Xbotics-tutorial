# Week 07｜Transformer 为控制/序列策略打底（能讲清 + 能跑 toy）

本周目标：把 Transformer 的核心机制讲清楚，并跑通一个“序列回归/预测”的 toy 训练。  
你不需要从零实现全部细节，但要能解释 QKV、多头、mask、位置编码与算力/显存开销。

---

## 时间分配（10h）

- 阅读（4h）：Transformer 章节（重点在注意力与工程直觉）
- 动手（4h）：跑通一个 toy sequence 任务（训练+日志）
- 复盘（2h）：写“Transformer 为什么适合机器人动作序列”

---

## 必读（本仓库）

- Transformer 打底：`files/foundations/3.2-Transformer.md`
- 深度学习打底（Transformer 小节入口）：`README.md`（3.2）
- 优化/训练技巧（遇到不收敛再查）：`files/foundations/3.4-优化.md`

---

## 动手任务（Checklist）

### A. 讲清楚（写给未来读者）

- [ ] 用你自己的话写出：Q、K、V 分别是什么（不要抄定义）
- [ ] 写出“mask 在自回归里解决什么问题”
- [ ] 写出“多头注意力”带来的直觉收益
- [ ] 写出 3 条工程结论：序列越长显存越吃紧、batch 与 seq 的权衡、训练稳定性

### B. 跑一个 toy sequence 训练

- [ ] 选择一个 toy：序列分类 / 下一个 token 预测 / 序列回归（任一）
- [ ] 训练到 loss 明显下降，并记录曲线
- [ ] 写清你用的：batch size、seq_len、lr、训练步数

---

## 验收标准（本周必须全勾）

- [ ] 你能不看资料讲清 QKV + mask + positional embedding
- [ ] 你能指出“显存爆了”时最先该动的 3 个旋钮（batch/seq/分辨率）
- [ ] 你有一个 toy 训练 run（曲线 + 结论 + 实验记录）

---

## 下周衔接

下周补 Diffusion：为 Diffusion Policy 做“延迟预算/采样步数”的正确直觉。  

