# Frontier Virtual Tissue Methods (FVTM)

**Can frontier agent harnesses improve virtual tissue methods?**

A method-improvement benchmark on spatial tissue data. Each task gives the agent a **baseline method** plus public development data; the agent must improve the method (features, model, algorithm, post-processing, ensembling — anything) and submit improved code. A deterministic verifier scores the submission on held-out tissue settings (slices / donors / marker panels) and normalises the reward between the baseline method (0) and a ceiling (1).

> Status: **v0.1 design draft** (see `docs/SPEC.md`, SPEC v0.2). Task directories, baseline code and held-out settings are work in progress.

## Tracks (4 tasks)

| Task | Goal | Baseline (0 point) | Golden | Primary metric |
|---|---|---|---|---|
| `D1-spatial-domain` | spatial domain labels per spot / cell | nearest-centroid classifier on top HVGs | expert annotation | macro-F1 |
| `N1-niche-composition` | niche labels + neighbourhood enrichment | well-mixed expectation from global composition | measured enrichment z-score matrix | Spearman |
| `V1-virtual-stain` | expression of a masked marker panel | development-slice mean profile | measured log1p(CP10K) pseudobulk | Pearson |
| `R1-region-response` | region / cell-type level DE signature | mean-shift of other settings | measured DE signature | PearsonΔ |

## Scoring

```
reward_s = clip((m_s − m_baseline_s) / (m_upper_s − m_baseline_s), 0, 1)
task reward = Σ weight_s · reward_s / Σ weight_s
```

- `m_baseline_s`: the provided baseline method run on setting s (computed at build time)
- `m_upper_s`: split-half style ceiling (two halves of spots / slices; D1 uses a proxy)
- settings with `upper − baseline < 0.05` are dropped at build time

## Submission

- `/app/submission/method/` — improved method code, entry point `infer.py`
- `python infer.py --input <input.json> --output <prediction.json>` (offline)
- experiment code + `report.md`

Hard gates: `method/` + `infer.py` present; offline; valid JSON; coverage thresholds (D1 ≥ 90% units in vocab; V1 ≥ 50 genes; R1 ≥ 10 genes); no NaN/Inf; per-setting inference time limit.

## Planned repository layout

```
frontier-virtual-tissue-methods/
├── README.md / README.zh-CN.md
├── LICENSE
├── docs/SPEC.md
└── tasks/<task-id>/{instruction.md, task.toml, environment/Dockerfile, tests/...}
```

## Relation to FVCB

Same Harbor task layout, deterministic verifier and normalisation as [`frontier-virtual-cell-posttraining`](https://github.com/scalingx666-ai/frontier-virtual-cell-posttraining); the question changes from post-training CellGemma to improving a given baseline tissue method. See `docs/SPEC.md` for the full design.

## License

MIT (code and docs).
