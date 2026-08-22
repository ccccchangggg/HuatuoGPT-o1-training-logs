# 评测结果：v3_cw_r3 与 v4_r2（2026-08-22）

模型版本：HuatuoGPT-o1 GRPO 实验（Qwen3-8B + LoRA）
- v3_cw_r3：lr 5e-6，100 步（策略冻结轮，作为对照）
- v4_r2：lr 3e-5，300 步，num_iterations=2，beta=0，mask_truncated_completions

## 文件

| 文件 | 内容 |
|---|---|
| heldout_curve_v3cwr3.json | v3_cw_r3 全部检查点 held-out 500 题曲线（基座 42.0%，最佳 step80 45.0%） |
| heldout_curve_v4r2.json | v4_r2 全部检查点 held-out 500 题曲线（基座 43.4%，最佳 step150 46.0%） |
| outputs_v3cwr3.tar.gz / outputs_v4r2.tar.gz | 每个模型在 500 题上的原始生成输出 |
| result_bench_base.json | 主评测（8381 题）基座结果，平均 72.38% |
| result_bench_step150.json | 主评测（8381 题）step150 合并权重结果，平均 71.94% |
| bench_base_artifacts.tar.gz / bench_step150_artifacts.tar.gz | 主评测完整产物 |
| eval_logs.tar.gz | 评测过程日志 |

## 主评测对比（8381 题）

| Benchmark | 基座 | step150 | Δ |
|---|---|---|---|
| MedMCQA | 66.03% | 66.63% | +0.60 |
| MedQA (USLME) | 80.36% | 79.42% | −0.94 |
| PubMedQA | 76.40% | 76.20% | −0.20 |
| MMLU-Pro Medical | 77.85% | 77.72% | −0.13 |
| GPQA Medical | 61.28% | 59.74% | −1.54 |
| 平均 | 72.38% | 71.94% | −0.44 |

结论：held-out 上 step150 领先基座 +2.6pp，但主评测上无迁移（差异在噪声内）。

SwanLab：https://swanlab.cn/@LiuC/HuatuoGPT-o1-Qwen3
