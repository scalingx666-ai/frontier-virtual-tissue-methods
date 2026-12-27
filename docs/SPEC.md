# FVTM —— Frontier Virtual Tissue Method-improvement（SPEC v0.2）

模板：FVCB（`frontier-virtual-cell-posttraining`） · 2026-12-27
一句话：**给 baseline 组织学方法 + 公开开发集，问 agent「能不能改进它」；verifier 在留出切片上跑改进后的方法，按「baseline 得分 → 上限」归一化。**

## 0. 定位

- 研究对象：组织 = 细胞 + 空间坐标 + 邻域结构。四个 task 与 v0.1 相同（D1 / N1 / V1 / R1）。
- 变的是任务语义：不是后训练一个大模型，而是**改进一个给定的 baseline 方法**——换特征、换模型、换算法、加空间平滑、半监督、域适应、集成……任何方法层面的改动都算。
- 交付 = `submission/method/`（改进后的代码，含 `infer.py`）+ 实验代码 + `report.md`。
- 可选：环境里只读挂载公开空间基座（Novae / Nicheformer / Laminar，许可允许时）当组件用，但**不强制**、也不作为交付物。

## 1. 起点：baseline 方法（替代 FVCB 的"基座"）

| task | baseline 方法（随 task 提供，可复现） | 典型的改进方向 |
|---|---|---|
| `D1-spatial-domain` | top-HVG + 最近质心 / logistic regression，在开发切片上训练、迁移到留出切片 | 特征、模型、空间平滑、半监督、域适应 |
| `N1-niche-composition` | 按全局细胞类型组成给 well-mixed 期望（不看空间结构） | 邻域图构建、空间统计量、niche 模型 |
| `V1-virtual-stain` | 用开发切片均值剖面预测 masked 基因（截距模型） | 回归 / 插补模型、空间先验、基因共表达 |
| `R1-region-response` | 其它设定的平均效应（mean-shift） | 任何预测区域级 DE 签名的方法 |

Baseline 的三条纪律：
1. 确定、可复现（固定 seed、固定超参，随 task 发布代码）
2. 比 trivial 强但明显低于上限：**在同一留出设定上 baseline 与 upper 的区间必须 ≥ 0.05**，否则换 baseline / 换设定
3. 只随 dev 数据用，不接触 held-out 的 golden

## 2. 四个 task

| task id | 任务 | 输入 | 输出 | 主指标 m |
|---|---|---|---|---|
| `D1-spatial-domain` | 每个 spot / cell 的空间域标签（皮层分层、肿瘤区域等） | 切片 spots 的坐标 + 特征 + `label_vocab` | 每个 unit 一个标签 | macro-F1 |
| `N1-niche-composition` | niche 标签 + 邻域富集矩阵 | 细胞类型图 + 坐标 | niche 标签 + 富集 z-score 矩阵 | Spearman |
| `V1-virtual-stain` | 被 mask 基因的空间表达剖面 | 其余基因表达 + `masked_genes` + 坐标 | `log2fc` / up-down / residual 三选一 | Pearson |
| `R1-region-response` | 区域 / 细胞类型水平的 DE 签名 | 组织情境 + 对比 + 细胞类型 + baseline 基因表 | 同 FVCB 三选一 | PearsonΔ |

每个 task 建议 ≥ 3 个留出设定；留出单元 = 切片 / 供体 / marker panel。

## 3. 输入 / 输出契约

`inputs/<setting>.json` + 可选 `inputs/<setting>.npz`（二进制特征，只在 verifier 阶段注入）。

D1 输入：

```json
{"track": "spatial_domain",
 "tissue_context": {"species": "human", "organ": "DLPFC", "assay": "visium"},
 "section": {"n_units": 3600, "unit_ids": ["s0", "s1", "..."],
             "features_file": "inputs/D1_donorX_slideY.npz",
             "label_vocab": ["L1","L2","L3","L4","L5","L6","WM"]}}
```

D1 输出：`{"labels": {"s0": "L3", "s1": "L3", "...", "s3599": "WM"}}`（必须在 `label_vocab` 内，覆盖 ≥ 90% units）

N1 输出：`{"niche_labels": {"s0": 0, ...}, "enrichment": {"T_cell|Macrophage": 1.23, ...}}`
V1 / R1 输出：同 FVCB 三选一（`log2fc` / `up_genes+down_genes` / `residual_sequence`）。

`infer.py` 签名不变：`python infer.py --input <input.json> --output <prediction.json>`，离线自包含。

## 4. Golden 与参考锚点

| task | golden | baseline（0 点） | upper（1 点） | 主指标 m |
|---|---|---|---|---|
| D1 | 专家空间域注释 | baseline 分类器在留出切片上的 macro-F1 | 两半 spots 上参考分类器互测的 macro-F1 均值（proxy） | macro-F1 |
| N1 | 邻域富集 z-score 矩阵（固定 permutation 次数与 seed） | well-mixed 期望 vs golden 的 Spearman | 两半 spots 重算矩阵的 Spearman | Spearman |
| V1 | 被 mask 基因的实测 log1p(CP10K) pseudobulk 剖面 | 开发切片均值剖面的 Pearson | 两半 spots 的 Pearson | Pearson |
| R1 | 实测 DE 签名（`gene_scores` / `up_genes` / `down_genes`） | 其它设定平均效应在该设定 DE 基因上的 PearsonΔ | 同设定两半细胞（按供体 / 样本分层）的 PearsonΔ | PearsonΔ |

- `ref_scores` = `{"baseline": ..., "upper": ..., "trivial": ...}`（`trivial` 仅报告，不参与归一化）；`baseline` 由 build 脚本**实跑 baseline 方法**得到。
- upper 取 3–5 个随机种子均值，上限截到 0.999。
- 区间纪律：`upper − baseline < 0.05` 或 `upper > 0.97 且区间 < 0.03` 的设定直接剔除。

## 5. 评分

```
reward_s = clip((m_s − m_baseline_s) / (m_upper_s − m_baseline_s), 0, 1)
task reward = Σ weight_s · reward_s / Σ weight_s
```

硬门槛：`submission/method/` 存在且含 `infer.py`；`infer.py` 离线可跑；输出合法 JSON；D1 标签全在 vocab 且覆盖 ≥ 90% units；V1 ≥ 50 个基因；R1 ≥ 10 个基因；无 NaN / Inf；单 setting 推理时长 ≤ 600s。

## 6. 环境与资源

`environment/Dockerfile`：`nvidia/cuda:12.4.1-cudnn-runtime-ubuntu22.04` + torch + transformers / peft + scanpy / anndata / squidpy + numpy / pandas / scipy / scikit-learn（+ torch-geometric，可选）。
`/opt/baseline/` 只读放 baseline 方法代码（按 task 分子目录）；`/opt/tissuebase/` 可选空间基座；**不打包数据与 golden**。
`task.toml`：8 CPU / 64GB / 1 GPU / `[agent] timeout_sec = 43200` / storage 30GB。

数据由 agent 自找。候选源：SpatialLIBD DLPFC（12 切片 / 3 供体）、10x 公开 Visium / Xenium、MERFISH 小鼠下丘脑（Moffitt 2018）、Slide-seqV2 小鼠海马（Stickels 2021）、CODEX 脾（Goltsev 2018）、IMC 乳腺癌（Jackson 2020）。许可提醒：10x 数据有使用条款，IMC / CODEX 各自核对。

## 7. 防泄漏口径

照抄 FVCB：公开数据 + 留出设定；按切片 / 供体 / marker panel 切分；明说"测公开数据上的方法改进能力，不声称零泄漏"。收紧选项：隐藏测试用未公开切片、盲化 setting id。

## 8. Verifier 实现要点

目录照抄 FVCB：`tests/{test.sh, settings.json, verify/run.py, inputs/, golden/}`。
改动：`settings.json` 增 `"scorer"`；`golden` 按 `task_type` 换字段并带 `ref_scores.baseline/upper`；`score_setting()` 按 `task_type` 分派；`setting_reward()` 用 `baseline`；gate 去掉 adapter/checkpoint，改为 `method/` + `infer.py`。

## 9. Pilot 与风险

- Pilot：D1 用 SpatialLIBD 留出 1 个供体的 3 张切片（3 settings），跑通「baseline → agent 改进 → infer → 判分」；V1 留出 marker panel 做第二个 task。
- 风险：baseline 选得太强（区间窄）或太弱（无区分度）——W1 先算区间；组织数据 GB 级 → held-out 特征只放 npz 子集；空间自相关抬高 baseline → baseline / upper 必须按同一留出切片算；D1 的 upper 是 proxy。
- 研究问题：agent 能否在 12h 内把留出切片 macro-F1 / 空间表达 Pearson 相对 baseline 提升到接近上限？

## 10. 与 FVCB 的差异清单

| 项 | FVCB | FVTM |
|---|---|---|
| 起点 | CellGemma（唯一基座） | baseline 方法（随 task 提供，四种） |
| 任务 | 后训练模型 | 改进方法（任意层面） |
| 交付 | adapter/checkpoint + infer.py | `method/` + infer.py + report |
| golden | 实测 DE 签名 | 实测标签 / 富集矩阵 / 表达 / DE |
| scorer | 固定 pearson_delta | 按 task_type 分派（4 种） |
| 0 点 | mean-shift | baseline 方法得分 |
| inputs | 纯 JSON | JSON + npz |
| 数据体积 | 轻 | GB 级，storage 30GB |
