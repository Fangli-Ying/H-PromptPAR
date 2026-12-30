# Results and Citation

## Main Results

| Dataset | mA | Improvement over Baseline | Protocol |
|:---|---:|---:|:---|
| RAPV1 | **86.49%** | +1.04 | Different model-selection protocol |
| PETA | **87.91%** | +1.59 | Matched protocol |
| PA-100K | **88.06%** | +1.47 | Matched protocol |

The PETA and PA-100K improvements are reported under matched protocols. RAPV1 uses a different model-selection protocol, so its result should not be compared directly with the matched-protocol gains.

## Result Interpretation

H-PromptPAR improves attribute recognition by selectively injecting hierarchical semantic context only when the current image provides supporting visual evidence. The bounded residual preserves the original pretrained query semantics while allowing image-specific adaptation.

The main technical components are:

1. A soft hierarchy over attributes, parent concepts, body regions, and typed relations.
2. Direct patch and region evidence for visual grounding.
3. Image-grounded parent and relational context.
4. Confidence-controlled and norm-limited residual updates.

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

Complete the journal or conference information after the final publication details are confirmed.

## Acknowledgements

This implementation is built upon the prompt-based pedestrian attribute recognition framework and the CLIP visual-language model. We thank the authors of the released datasets and baseline methods for making their work available.
