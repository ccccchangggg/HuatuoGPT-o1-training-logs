# HuatuoGPT-o1 GRPO v3_cw 训练日志

- 任务：Qwen3-8B + LoRA，GRPO 医学推理训练（feature/grpo-lora-v3cw）
- 机器：8× RTX 4090（GPU 2/3 为 48GB，其余 24GB）
- 环境：torch 2.10.0+cu128 / vllm 0.19.1 / trl 1.9.2 / transformers 5.15.0
- SwanLab：https://swanlab.cn/@LiuC/HuatuoGPT-o1-Qwen3/runs/66xq0y33

## 文件说明

| 文件 | 说明 |
|---|---|
| `04_training_r3_clean.txt.gz` | 正式训练全量日志（100 步，已清洗进度条刷屏，gzip） |
| `metrics_r3.jsonl` | 每步指标提取（loss/reward/kl/entropy/奖励分层等） |
| `config.yaml` | 完整超参快照 |
| `01_prefilter.log` | 难度预筛结果（含答对数分布） |
| `02/03_training_r*.failed.log` | 前两次失败的诊断日志（vLLM 权重同步超时 / OOM） |
| `v3cw_vllm.log` | vLLM 生成服务日志 |
| `v3cw_verifier.log` | 验证器服务日志 |

## 最终结果摘要

- 100/100 步完成，耗时约 5 小时（180s/步）
- 最终指标：reward 6.58，正确率 55.5%，kl 0.00067（学习率 5e-6 偏保守，策略接近冻结）
- 产物：LoRA 适配器 167M（final/adapter_model.safetensors）

## v4_r2 训练（进行中）

- 状态：训练进行中，本目录文件为截至约 240/300 步的快照
- SwanLab：https://swanlab.cn/@LiuC/HuatuoGPT-o1-Qwen3 （run `grpo_lora_v4_r2`）
- v4 配方：lr 3e-5、300 步、num_iterations=2、beta=0、mask_truncated_completions

| 文件 | 说明 |
|---|---|
| `training_v4_r2_inprogress.txt.gz` | v4_r2 训练全量日志（清洗后压缩，随训练持续更新） |
| `metrics_v4_r2.jsonl` | 每步指标提取 |
| `07_prefilter_v4b.log` | 预筛 12000 题结果（3403 题池） |
| `05_prefilter_v4_failed.log` / `06_training_v4_failed.log` | /home 满盘导致的失败诊断 |
