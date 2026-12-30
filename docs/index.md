<div align="center">

# H-PromptPAR

## Evidence-Gated Hierarchical Query Conditioning for Pedestrian Attribute Recognition

[![Python](https://img.shields.io/badge/Python-3.10-blue.svg)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.x-orange.svg)](https://pytorch.org/)
[![CLIP](https://img.shields.io/badge/Backbone-CLIP%20ViT--L%2F14-7b61ff.svg)](https://github.com/openai/CLIP)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

**Parameter-efficient pedestrian attribute recognition with image-specific hierarchical query adaptation.**

H-PromptPAR adapts frozen CLIP-based attribute queries to image-specific visual evidence through a soft semantic hierarchy, evidence-gated context fusion, and confidence-controlled bounded residual updates.

</div>

---

## 🔥 Benchmark Results

| Dataset | mA | Improvement over Baseline | Protocol |
|:---|---:|---:|:---|
| RAPV1 | **86.49%** | +1.04 | Different model-selection protocol |
| PETA | **87.91%** | +1.59 | Matched protocol |
| PA-100K | **88.06%** | +1.47 | Matched protocol |

> **Protocol note:** PETA and PA-100K improvements are reported under matched protocols. RAPV1 uses a different model-selection protocol, so its result should not be compared directly with the matched-protocol gains.

## ✨ Highlights

| Component | Description |
|:---|:---|
| **Soft semantic and spatial hierarchy** | Organizes attributes into parent concepts, body regions, and typed relations without additional annotations. |
| **Evidence-gated query conditioning** | Fuses direct patch and region evidence, grounded parent context, and relational context according to their agreement with the current image. |
| **Trusted bounded residual** | Applies a confidence-controlled and norm-limited update to the original attribute queries while preserving pretrained semantics and checkpoint stability. |
| **Parameter-efficient training** | Keeps the CLIP backbone frozen and trains only deep prompts, lightweight adapters, and task-specific modules. |

## 🧭 Method Overview

Fixed attribute queries cannot explicitly adapt to the visual evidence in a particular image, while hard spatial routing can be brittle under occlusion, pose variation, and displaced objects. H-PromptPAR addresses these issues by constructing a soft hierarchy over attributes, parent concepts, body regions, and typed relations.

For each image, the model aggregates three complementary sources:

1. **Direct patch and region evidence.**
2. **Image-grounded parent context.**
3. **Typed relational context.**

The resulting innovation is weighted by its agreement with direct visual evidence and applied as a bounded residual to the original attribute queries before the unchanged cross-modal transformer.

```text
Image patches and regions
        │
        ├── Direct visual evidence
        ├── Grounded parent context
        └── Typed relational context
                    │
            Evidence agreement gating
                    │
        Confidence-controlled residual
                    │
        Original attribute queries
                    │
          Cross-modal transformer
```

## 🚀 Quick Start

### 1. Install dependencies

```bash
git clone https://github.com/your-username/H-PromptPAR.git
cd H-PromptPAR

conda create -n hpromptpar python=3.10 -y
conda activate hpromptpar

pip install -r requirements.txt
```

### 2. Prepare datasets

See [Data Preparation](data.md) for the expected directory structure and split files.

### 3. Train the model

H-PromptPAR uses a two-stage training strategy.

```bash
# Stage 1: train the base prompt-based model
python train.py \
  --config configs/peta_stage1.yaml \
  --output_dir outputs/peta_stage1

# Stage 2: train the evidence-gated hierarchical conditioner
python train.py \
  --config configs/peta_stage2.yaml \
  --resume outputs/peta_stage1/best.pth \
  --output_dir outputs/peta_stage2
```

Replace `peta` with `pa100k` or `rapv1` for the corresponding dataset.

### 4. Evaluate

```bash
python test.py \
  --config configs/peta_stage2.yaml \
  --checkpoint outputs/peta_stage2/best.pth
```

The evaluation reports mean accuracy, or mA, together with the corresponding attribute-wise metrics.

## 📚 Documentation

| Document | Contents |
|:---|:---|
| [Installation and Data Preparation](installation.md) | Environment setup, dataset layout, split files, and path configuration |
| [Training and Evaluation](training.md) | Two-stage training, checkpoint resumption, evaluation, and output files |
| [Configuration Guide](configuration.md) | Explanation of `config.yml` and fields that must be updated |
| [Results and Citation](results.md) | Benchmark table, protocol notes, BibTeX entry, and acknowledgements |

The reference configuration is available at [`configs/config.yml`](configs/config.yml).

## 📖 Citation

If you find this repository useful, please cite our paper:

```bibtex
@article{li2026hpromptpar,
  title={H-PromptPAR: Evidence-Gated Hierarchical Query Conditioning for Pedestrian Attribute Recognition},
  author={Li, Qianzhen and Sun, Yufei and Dong, Botao and Zhu, Bao and Ying, Fangli},
  journal={},
  year={2026}
}
```

Complete the journal or conference information after the final publication details are confirmed.

## 🙏 Acknowledgements

This implementation is built upon the prompt-based pedestrian attribute recognition framework and the CLIP visual-language model. We thank the authors of the released datasets and baseline methods for making their work available.

## 📄 License

This project is released under the [MIT License](LICENSE).
