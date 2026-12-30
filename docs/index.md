# H\-PromptPAR 开源项目文档（README 与 config）

**Evidence\-Gated Hierarchical Query Conditioning for Pedestrian Attribute Recognition**

Official implementation of H\-PromptPAR, a parameter\-efficient framework that adapts frozen CLIP\-based attribute queries to image\-specific visual evidence through a soft semantic hierarchy, evidence\-gated context fusion, and confidence\-controlled bounded residual updates\.

## Highlights

- **Soft semantic and spatial hierarchy:** organizes attributes into parent concepts, body regions, and typed relations without additional annotations\.

- **Evidence\-gated query conditioning:** fuses direct patch and region evidence, grounded parent context, and relational context according to their agreement with the current image\.

- **Trusted bounded residual:** applies a confidence\-controlled and norm\-limited update to the original attribute queries while preserving pretrained semantics and checkpoint stability\.

- **Parameter\-efficient training:** keeps the CLIP backbone frozen and trains only deep prompts, lightweight adapters, and task\-specific modules\.

- **Benchmark performance:** 86\.49% mA on RAPV1, 87\.91% on PETA, and 88\.06% on PA\-100K\.

## Method Overview

Fixed attribute queries cannot explicitly adapt to the visual evidence in a particular image, while hard spatial routing can be brittle under occlusion, pose variation, and displaced objects\. H\-PromptPAR addresses these issues by constructing a soft hierarchy over attributes, parent concepts, body regions, and typed relations\.

For each image, the model aggregates three complementary sources:

1. Direct patch and region evidence\.

2. Image\-grounded parent context\.

3. Typed relational context\.

The resulting innovation is weighted by its agreement with direct visual evidence and applied as a bounded residual to the original attribute queries before the unchanged cross\-modal transformer\.

## Results

| Dataset  | mA      | Improvement over Baseline |
| -------- | ------- | ------------------------- |
| RAPV1    | 86\.49% | \+1\.04                   |
| PETA     | 87\.91% | \+1\.59                   |
| PA\-100K | 88\.06% | \+1\.47                   |

The PETA and PA\-100K improvements are reported under matched protocols\. RAPV1 uses a different model\-selection protocol, so its result should not be compared directly with the matched\-protocol gains\.

## Installation

```bash
git clone https://github.com/your-username/H-PromptPAR.git
cd H-PromptPAR

conda create -n hpromptpar python=3.10 -y
conda activate hpromptpar

pip install -r requirements.txt
```

## Data Preparation

Prepare the datasets according to the following structure:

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

## Training

H\-PromptPAR uses a two\-stage training strategy\.

### Stage 1: Train the base prompt\-based model

```bash
python train.py \
  --config configs/peta_stage1.yaml \
  --output_dir outputs/peta_stage1
```

### Stage 2: Train the evidence\-gated hierarchical conditioner

```bash
python train.py \
  --config configs/peta_stage2.yaml \
  --resume outputs/peta_stage1/best.pth \
  --output_dir outputs/peta_stage2
```

Replace `peta` with `pa100k` or `rapv1` for the corresponding dataset\.

## Evaluation

```bash
python test.py \
  --config configs/peta_stage2.yaml \
  --checkpoint outputs/peta_stage2/best.pth
```

The evaluation reports mean accuracy, or mA, together with the corresponding attribute\-wise metrics\.

## Citation

If you find this repository useful, please cite our paper:

```bibtex
@article{li2026hpromptpar,
  title={H-PromptPAR: Evidence-Gated Hierarchical Query Conditioning for Pedestrian Attribute Recognition},
  author={Li, Qianzhen and Sun, Yufei and Dong, Botao and Zhu, Bao and Ying, Fangli},
  journal={},
  year={2026}
}
```

Complete the journal or conference information after the final publication details are confirmed\.

## Acknowledgements

This implementation is built upon the prompt\-based pedestrian attribute recognition framework and the CLIP visual\-language model\. We thank the authors of the released datasets and baseline methods for making their work available\.

## License

This project is released under the MIT License\.
