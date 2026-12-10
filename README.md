# Results: does a stronger proposer help MIPRO on Heart Disease?

New experiment for our presentation of *Optimizing Instructions and Demonstrations for Multi-Stage Language
Model Programs* (Opsahl-Ong et al., EMNLP 2024). We swap only the **proposer** (the model that writes
candidate instructions) and keep everything else as in the paper.

| | |
|---|---|
| Task model | Llama-3-8B-Instruct (fp16, vLLM 0.35.0, temperature 0.7) |
| Proposers | Llama-3-8B proposing for itself (weak) vs GPT-6 Luna (strong) |
| Optimizers | 0-Shot MIPRO and MIPRO, 3 runs each; controls: no optimization, Bootstrap RS |
| Data | Cleveland Heart Disease, 120 train / 183 test, paper budget (30 full-evaluation trials) |

## Contents

```
results_analysis.ipynb   merged analysis: tables, statistical tests, figures, conclusions (start here)
runs/                    the notebooks as they actually ran, with their logs
  kaggle_2xT4_controls_v11_executed.ipynb        controls: none + Bootstrap RS x 3 (Kaggle, 2x T4, 8.8 h)
  colab_A100_proposers_main_run_executed.ipynb   12 MIPRO units (Colab Pro, A100, 6.9 h)
  colab_A100_noise_check_executed.ipynb          unoptimized program re-run 3x (Colab Pro, A100)
data/                    raw results read by the analysis
  v11_controls/, colab_a100/   summary.csv, per_example.csv, programs/ (the optimized prompts)
  heart.csv                    the dataset (for the true labels)
  figures/                     slide figures
```

## Main findings

1. **The weak proposer never beat the seed program:** with Llama proposing for itself, MIPRO never
   changed the unoptimized program (0 of 6 runs).
2. **The strong proposer changed the program in 3 of 6 runs** (Fisher p = 0.09). Two of those scored 65.6 on
   test, above every draw of the unoptimized program (59.0-63.4); on average the gain is about +1 point,
   within noise (Wilcoxon p = 0.49 / 0.83).
3. **Sampling noise dominates:** the same program varies by up to 7.5 points on the 120-example train set,
   so the optimizers' choices (and Bootstrap RS's overfitting) depend largely on chance.
4. Luna's instructions name the right risk factors but never state the decision rules, which partly
   supports the paper's Section 6 explanation of why instruction optimization fails on this task.

Limitations: 3 runs; small test set (about ±3.5 points standard error); controls and MIPRO ran on different
GPUs, so they are compared only within one platform.
