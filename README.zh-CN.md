# Frontier Virtual Tissue Methods（FVTM）

**前沿 agent harness 能不能改进虚拟组织方法？**

面向空间组织数据的方法改进 benchmark：每个 task 给 agent 一个 **baseline 方法** + 公开开发数据，agent 去改进方法（特征、模型、算法、后处理、集成……任何方法层面的改动），提交改进后的代码。确定性 verifier 在留出组织设定（切片 / 供体 / marker panel）上打分，并按「baseline 方法得分 → 上限」归一化 reward。

> 状态：**v0.1 设计稿**（详见 `docs/SPEC.md`，SPEC v0.2）。task 目录、baseline 代码与留出设定正在构建。

## 四条赛道（4 个 task）

| task | 目标 | baseline（0 点） | golden | 主指标 |
|---|---|---|---|---|
| `D1-spatial-domain` | 每个 spot / cell 的空间域标签 | top-HVG + 最近质心分类器 | 专家注释 | macro-F1 |
| `N1-niche-composition` | niche 标签 + 邻域富集矩阵 | 按全局组成给的 well-mixed 期望 | 实测富集 z-score 矩阵 | Spearman |
| `V1-virtual-stain` | 被 mask 基因的空间表达剖面 | 开发切片均值剖面 | 实测 log1p(CP10K) pseudobulk | Pearson |
| `R1-region-response` | 区域 / 细胞类型水平 DE 签名 | 其它设定平均效应（mean-shift） | 实测 DE 签名 | PearsonΔ |

## 评分

```
reward_s = clip((m_s − m_baseline_s) / (m_upper_s − m_baseline_s), 0, 1)
task reward = Σ weight_s · reward_s / Σ weight_s
```

- `m_baseline_s`：随 task 提供的 baseline 方法在该设定上的得分（build 时实跑）
- `m_upper_s`：split-half 类上限（两半 spots / 两半切片；D1 用 proxy）
- `upper − baseline < 0.05` 的设定在 build 时剔除

## 提交物

- `/app/submission/method/` —— 改进后的方法代码，入口 `infer.py`
- `python infer.py --input <input.json> --output <prediction.json>`（离线）
- 实验代码 + `report.md`

硬门槛：`method/` + `infer.py` 存在；离线可跑；输出合法 JSON；覆盖度达标（D1 ≥ 90% units 且在 vocab 内；V1 ≥ 50 基因；R1 ≥ 10 基因）；无 NaN/Inf；单 setting 推理时长有上限。

## 计划中的仓库结构

```
frontier-virtual-tissue-methods/
├── README.md / README.zh-CN.md
├── LICENSE
├── docs/SPEC.md
└── tasks/<task-id>/{instruction.md, task.toml, environment/Dockerfile, tests/...}
```

## 与 FVCB 的关系

沿用 [`frontier-virtual-cell-posttraining`](https://github.com/scalingx666-ai/frontier-virtual-cell-posttraining)（FVCB）的 Harbor 任务格式、确定性 verifier 与归一化；问题从「后训练 CellGemma」换成「改进给定的 baseline 组织方法」。完整设计见 `docs/SPEC.md`。

## 许可

MIT（代码与文档）。
