# Training and Evaluation

H-PromptPAR uses a two-stage training strategy. Stage 1 trains the base prompt-based model. Stage 2 trains the evidence-gated hierarchical conditioner while resuming from the Stage 1 checkpoint.

## Stage 1: Base Prompt Training

```bash
python train.py \
  --config configs/peta_stage1.yaml \
  --output_dir outputs/peta_stage1
```

For PA-100K or RAPV1, replace `peta` with the corresponding dataset name and use the matching configuration file.

## Stage 2: Hierarchical Conditioner Training

```bash
python train.py \
  --config configs/peta_stage2.yaml \
  --resume outputs/peta_stage1/best.pth \
  --output_dir outputs/peta_stage2
```

The Stage 2 configuration contains:

```yaml
training:
  stage: 2
  stage2:
    enabled: true
    resume_from_stage1: true
    stage1_checkpoint: outputs/peta_stage1/best.pth
    train_conditioner_only: false
```

Set `train_conditioner_only` according to whether the full model or only the hierarchical conditioner should be optimized.

## Evaluation

```bash
python test.py \
  --config configs/peta_stage2.yaml \
  --checkpoint outputs/peta_stage2/best.pth
```

The evaluation reports mean accuracy, or mA, together with the corresponding attribute-wise metrics.

## Output Files

A typical output directory may contain:

```text
outputs/peta_stage2/
├── best.pth
├── last.pth
├── log.txt
├── events.out.tfevents.*
└── predictions/
```

The exact file names depend on the training script. The configuration enables checkpoint saving, TensorBoard logging, and optional prediction saving.

## Common Configuration Changes

| Field | When to update |
|:---|:---|
| `dataset.root` | The dataset is stored outside the default path. |
| `dataset.num_attributes` | The dataset has a different attribute count. |
| `training.epochs` | The final experiment schedule is known. |
| `training.batch_size` | The GPU memory or training schedule requires a different batch size. |
| `training.learning_rate` | The final learning-rate schedule is known. |
| `training.stage1.checkpoint` | Stage 1 uses a custom checkpoint path. |
| `training.stage2.stage1_checkpoint` | Stage 2 resumes from a different Stage 1 checkpoint. |
| `evaluation.checkpoint` | Evaluation uses a specific Stage 2 checkpoint. |

## Reproducibility

The default seed is `42`:

```yaml
experiment:
  seed: 42
```

For reproducible experiments, keep the seed, split files, image preprocessing, optimizer settings, learning-rate schedule, and checkpoint selection criteria consistent.

## Training Tips

- Start with the Stage 1 configuration and verify that validation mA improves before training Stage 2.
- Use the same dataset split and evaluation protocol for Stage 1 and Stage 2.
- If GPU memory is limited, reduce `batch_size` before changing model width or prompt length.
- If class imbalance is severe, set `positive_weight` and `negative_weight` using the class-frequency statistics or the balancing strategy used in the final experiment.
- Keep `update_budget` and residual bounds within the values validated by the paper unless an ablation explicitly tests a different range.
