# Week 04｜复现与实验 SOP（让你后面 8 周不返工）

本周目标：把“实验怎么做、怎么记录、怎么对比”定成规矩。  
你后面所有周的 checklist 都会复用这里的 SOP。

---

## 时间分配（10h）

- 阅读（3h）：工程环境/日志/复现实验规范
- 动手（5h）：建立你的实验记录体系（目录/命名/指标/seed）
- 复盘（2h）：写一份 SOP（给未来的自己/读者）

---

## 必读（本仓库）

- 工程环境与实验追踪：`files/foundations/3.5-工程环境.md`
- 系统工程（Log & Replay / Sim2Real）：`README.md`（1.1.4）
- 常见工具栈（Bag/MCAP、TensorBoard/W&B）：`README.md`（1.1.7）

---

## 动手任务（Checklist）

### A. 你自己的“实验目录规范”（强制）

- [ ] 定义一个固定目录放实验产物（例如你自己的 `work/` 或 `runs/`）
- [ ] 规定命名：`{date}-{task}-{policy}-{seed}`（例：`2026-02-13-pusht-diffusion-s0`）
- [ ] 规定每次实验必须留下：命令、config 快照、指标、checkpoint 路径、失败案例

### B. 固定 3 个“不会变的评估协议”

- [ ] 固定 episodes 数（例如 10/50，先 10 起步）
- [ ] 固定 seed 策略（至少从 `0,1` 开始；后续扩到 `0,1,2`）
- [ ] 固定指标（至少：成功率 + 1 个效率/稳定性指标）

### C. 用模板写 SOP（以后照抄）

- [ ] 用 `learning-path/templates/experiment-log-template.md` 记录一次你 Week01 的实验（补齐缺失字段）
- [ ] 用 `learning-path/templates/weekly-log-template.md` 写一份 Week04 周复盘

---

## 验收标准（本周必须全勾）

- [ ] 你现在可以回答：某次结果是怎么跑出来的（命令/seed/配置/产物路径都找得到）
- [ ] 你能在同一台机器上复跑 Week01，并得到一致/可解释的结果
- [ ] 你有一份“实验 SOP”，别人照着也能做

---

## 下周衔接

下周开始做 BC/IL 基线：目标是“离线也能评估、能解释分布偏移”。  

