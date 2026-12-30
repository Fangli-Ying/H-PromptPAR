# H\-PromptPAR 开源项目主页

**H\-PromptPAR**

# Evidence\-Gated Hierarchical Query Conditioning for Pedestrian Attribute Recognition

Parameter\-efficient pedestrian attribute recognition with image\-specific hierarchical query adaptation\.

Python 3\.10 PyTorch CLIP ViT\-L/14 MIT License

**One\-line summary:** H\-PromptPAR adapts frozen CLIP\-based attribute queries to image\-specific visual evidence through a soft semantic hierarchy, evidence\-gated context fusion, and confidence\-controlled bounded residual updates\.

## Benchmark at a Glance

**RAPV1**

**86\.49% mA**

\+1\.04 over baseline

**PETA**

**87\.91% mA**

\+1\.59 over baseline

**PA\-100K**

**88\.06% mA**

\+1\.47 over baseline

PETA and PA\-100K improvements are reported under matched protocols\. RAPV1 uses a different model\-selection protocol, so its result should not be compared directly with the matched\-protocol gains\.

## Core Contributions

**Soft semantic and spatial hierarchy**

Organizes attributes into parent concepts, body regions, and typed relations without additional annotations\. Soft priors remain robust to occlusion, pose variation, and displaced objects\.

**Evidence\-gated query conditioning**

Fuses direct patch and region evidence, grounded parent context, and relational context according to their agreement with the current image\.

**Trusted bounded residual**

Applies a confidence\-controlled and norm\-limited update to the original attribute queries, preserving pretrained semantics and checkpoint stability\.

**Parameter\-efficient training**

Keeps the CLIP backbone frozen and trains only deep prompts, lightweight adapters, and task\-specific modules with a balanced mA objective\.

## Method Pipeline

Fixed attribute queries cannot explicitly adapt to the visual evidence in a particular image, while hard spatial routing can be brittle under occlusion, pose variation, and displaced objects\. H\-PromptPAR addresses these issues by constructing a soft hierarchy over attributes, parent concepts, body regions, and typed relations\.

**Image Evidence**

Patch and region tokens provide direct visual grounding\.

**Hierarchical Context**

Parent concepts and typed relations are grounded and aggregated\.

**Agreement Gating**

Context branches are weighted by agreement with direct evidence\.

**Bounded Residual**

A controlled update conditions the original queries before cross\-modal fusion\.

The resulting innovation is applied as a bounded residual to the original attribute queries before the unchanged cross\-modal transformer\.

## Results

| **Dataset** | **mA**      | **Improvement over Baseline** | **Protocol Note**                   |
| ----------- | ----------- | ----------------------------- | ----------------------------------- |
| RAPV1       | **86\.49%** | \+1\.04                       | Different model\-selection protocol |
| PETA        | **87\.91%** | \+1\.59                       | Matched protocol                    |
| PA\-100K    | **88\.06%** | \+1\.47                       | Matched protocol                    |

## Quick Start

### Installation

```bash
git clone https://github.com/your-username/H-PromptPAR.git
cd H-PromptPAR

conda create -n hpromptpar python=3.10 -y
conda activate hpromptpar

pip install -r requirements.txt
```

### Data Preparation

```text
data/
├── PETA/
│   ├── images/
│   ├── train.txt
│   ├── val.txt
│   └── test.txt
├── PA-100K/
│   ├── images/
│   ├── train.txt
│   ├── val.txt
│   └── test.txt
└── RAPV1/
    ├── images/
    ├── train.txt
    ├── val.txt
    └── test.txt
```

Update the dataset paths and split files in the configuration files if your directory layout differs\.

### Two\-Stage Training

**Stage 1: Base prompt model**

```bash
python train.py \
  --config configs/peta_stage1.yaml \
  --output_dir outputs/peta_stage1
```

**Stage 2: Hierarchical conditioner**

```bash
python train.py \
  --config configs/peta_stage2.yaml \
  --resume outputs/peta_stage1/best.pth \
  --output_dir outputs/peta_stage2
```

Replace `peta` with `pa100k` or `rapv1` for the corresponding dataset\.

### Evaluation

```bash
python test.py \
  --config configs/peta_stage2.yaml \
  --checkpoint outputs/peta_stage2/best.pth
```

The evaluation reports mean accuracy, or mA, together with the corresponding attribute\-wise metrics\.

## Citation

```bibtex
@article{li2026hpromptpar,
  title={H-PromptPAR: Evidence-Gated Hierarchical Query Conditioning for Pedestrian Attribute Recognition},
  author={Li, Qianzhen and Sun, Yufei and Dong, Botao and Zhu, Bao and Ying, Fangli},
  journal={},
  year={2026}
}
```

Complete the journal or conference information after the final publication details are confirmed\.

## Acknowledgements and License

**Acknowledgements**

This implementation is built upon the prompt\-based pedestrian attribute recognition framework and the CLIP visual\-language model\. We thank the authors of the released datasets and baseline methods for making their work available\.

**License**

This project is released under the MIT License\.

## Appendix: config\.yml

**How to read this configuration:** The uploaded YAML is syntactically valid\. Fields marked `null` are intentionally left for final experiment settings\. Before training, update dataset paths, split files, attribute count, class weights, epochs, batch size, learning rate, and stage\-specific checkpoint paths\.

| **Section**  | **Key fields**                                                         | **Display note**                                                                                             |
| ------------ | ---------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| `dataset`    | `name`, `root`, split files, `num_attributes`                          | Change paths and attribute count for PETA, PA\-100K, or RAPV1\.                                              |
| `model`      | CLIP, prompt, query, hierarchy, evidence gating, residual, fusion      | These values describe the model architecture and conditioning behavior\.                                     |
| `loss`       | balanced mA, global\-local alignment, classification weights           | `positive_weight` and `negative_weight` require class\-frequency statistics or a chosen balancing strategy\. |
| `training`   | stage, epochs, batch size, learning rate, scheduler, stage checkpoints | Several training values remain `null` until the final experiment settings are filled\.                       |
| `evaluation` | metric, threshold, checkpoint, prediction and attention outputs        | Use the stage\-2 checkpoint for final evaluation\.                                                           |

**Complete configuration**

```yaml
# H-PromptPAR configuration
# Replace placeholder values with the exact settings used in your implementation.

experiment:
  name: hpromptpar_peta
  seed: 42
  output_dir: outputs/hpromptpar_peta
  device: cuda
  num_workers: 8

dataset:
  name: PETA  # PETA | PA-100K | RAPV1
  root: data/PETA
  train_file: train.txt
  val_file: val.txt
  test_file: test.txt
  image_size: [224, 224]
  num_attributes: 35
  attribute_names_file: data/PETA/attributes.txt
  use_standard_split: true

model:
  backbone: CLIP
  clip_model: ViT-L/14
  clip_pretrained: openai
  freeze_clip: true

  prompt:
    prompt_length: 16
    prompt_init: "a photo of a person with"
    deep_prompt: true
    num_deep_layers: 12

  query:
    query_dim: 768
    num_queries: 35
    use_learnable_queries: true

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

  residual:
    enabled: true
    update_budget: 0.06
    use_per_attribute_gate: true
    initialize_identity: true

  fusion:
    use_original_cross_modal_transformer: true
    freeze_fusion_transformer: false

loss:
  balanced_mA:
    enabled: true
    weight: 1.0
    positive_weight: null  # TODO: set according to class frequency or your balancing strategy
    negative_weight: null  # TODO: set according to class frequency or your balancing strategy

  global_local_alignment:
    enabled: true
    weight: 0.5

  attribute_classification:
    enabled: true
    weight: 1.0

training:
  stage: 2  # 1: base prompt training, 2: hierarchical conditioner training
  epochs: null  # TODO: fill from the final experiment settings
  batch_size: null  # TODO: fill from the final experiment settings
  optimizer: AdamW
  learning_rate: null  # TODO: fill from the final experiment settings
  weight_decay: 0.01
  betas: [0.9, 0.999]
  gradient_clip: 1.0
  warmup_epochs: null  # TODO: fill if warmup is used
  scheduler: cosine

  stage1:
    enabled: true
    epochs: null  # TODO
    learning_rate: null  # TODO
    batch_size: null  # TODO
    checkpoint: null

  stage2:
    enabled: true
    resume_from_stage1: true
    stage1_checkpoint: outputs/peta_stage1/best.pth
    epochs: null  # TODO
    learning_rate: null  # TODO
    batch_size: null  # TODO
    train_conditioner_only: false

evaluation:
  metric: mA
  save_predictions: true
  save_attention_maps: false
  threshold: 0.5
  checkpoint: outputs/hpromptpar_peta/best.pth

logging:
  log_interval: 50
  save_checkpoint_interval: 1
  tensorboard: true
  wandb: false
```

> （注：部分内容由豆包工作 AI 生成）
