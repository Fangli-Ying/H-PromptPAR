# Configuration Guide

The reference configuration is [`config.yml`](configs/config.yml). It is written for the PETA experiment and contains placeholder values for settings that must be filled from the final experiment.

## Configuration Sections

| Section | Purpose | Main fields |
|:---|:---|:---|
| `experiment` | Experiment name, seed, output directory, device, and data loader workers | `name`, `seed`, `output_dir`, `device`, `num_workers` |
| `dataset` | Dataset location, split files, image size, attribute count, and metadata | `root`, `train_file`, `val_file`, `test_file`, `num_attributes` |
| `model` | CLIP backbone, prompts, queries, hierarchy, evidence gating, residual, and fusion | `clip_model`, `prompt`, `query`, `hierarchy`, `evidence_gating`, `residual`, `fusion` |
| `loss` | Balanced mA, global-local alignment, and attribute classification losses | `balanced_mA`, `global_local_alignment`, `attribute_classification` |
| `training` | Stage, epochs, batch size, optimizer, scheduler, and stage-specific settings | `epochs`, `batch_size`, `learning_rate`, `stage1`, `stage2` |
| `evaluation` | Metric, threshold, checkpoint, and output options | `metric`, `threshold`, `checkpoint` |
| `logging` | Log interval, checkpoint interval, TensorBoard, and Weights & Biases | `log_interval`, `save_checkpoint_interval`, `tensorboard`, `wandb` |

## Fields That Must Be Updated

### Dataset

```yaml
dataset:
  name: PETA
  root: data/PETA
  train_file: train.txt
  val_file: val.txt
  test_file: test.txt
  image_size: [224, 224]
  num_attributes: 35
  attribute_names_file: data/PETA/attributes.txt
  use_standard_split: true
```

Change `name`, `root`, split files, attribute count, and attribute metadata when switching datasets.

### Class Balancing

```yaml
loss:
  balanced_mA:
    enabled: true
    weight: 1.0
    positive_weight: null
    negative_weight: null
```

Set `positive_weight` and `negative_weight` according to class frequency or the chosen balancing strategy. Leave them as `null` only if the training code handles balancing internally.

### Training Schedule

```yaml
training:
  stage: 2
  epochs: null
  batch_size: null
  learning_rate: null
  warmup_epochs: null
```

These values are intentionally left as `null` in the reference file. Fill them with the final experiment settings before releasing reproducible commands.

### Stage-Specific Settings

```yaml
training:
  stage1:
    enabled: true
    epochs: null
    learning_rate: null
    batch_size: null
    checkpoint: null

  stage2:
    enabled: true
    resume_from_stage1: true
    stage1_checkpoint: outputs/peta_stage1/best.pth
    epochs: null
    learning_rate: null
    batch_size: null
    train_conditioner_only: false
```

For Stage 2, verify that `stage1_checkpoint` points to the checkpoint produced by Stage 1.

## Model Settings

### Prompt and Query

```yaml
model:
  prompt:
    prompt_length: 16
    prompt_init: "a photo of a person with"
    deep_prompt: true
    num_deep_layers: 12

  query:
    query_dim: 768
    num_queries: 35
    use_learnable_queries: true
```

The query dimension should match the CLIP feature dimension used by the selected backbone. The number of queries should match the number of attributes unless the model uses a different query construction strategy.

### Soft Hierarchy

```yaml
model:
  hierarchy:
    enabled: true
    num_parent_concepts: 7
    num_regions: 5
    parent_logit_init: 2.0
    non_edge_logit: -3.0
    global_secondary_logit: -1.0
    parent_delta_bound: 0.75
    region_delta_bound: 0.75
    use_soft_spatial_prior: true
```

These values control parent concepts, body regions, soft spatial priors, and the maximum hierarchy update.

### Evidence Gating

```yaml
model:
  evidence_gating:
    enabled: true
    patch_region_ratio: [0.65, 0.35]
    adapter_rank: 32
    use_sample_trust: true
    trust_min: 0.25
    trust_max: 1.0
    trust_temperature: 4.0
    use_agreement_weighting: true
    relation_types:
      - shared_parent
      - shared_semantic_dimension
      - adjacent_cross_region
      - alternative_value
    use_signed_relations: true
```

The relation types define the typed relational context used by the model.

### Bounded Residual

```yaml
model:
  residual:
    enabled: true
    update_budget: 0.06
    use_per_attribute_gate: true
    initialize_identity: true
```

The residual update is constrained by `update_budget` and can be gated independently for each attribute.

## Validation

After editing the file, validate the YAML syntax:

```bash
python -c "import yaml; yaml.safe_load(open('docs/configs/config.yml'))"
```

If the command exits without an error, the YAML syntax is valid. Syntax validity does not guarantee that every field matches the training code, so also check the dataset loader, model constructor, and checkpoint resume logic.
