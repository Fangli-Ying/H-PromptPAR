# Installation and Data Preparation

## Requirements

The recommended environment is Python 3.10 with PyTorch and CUDA support. The exact PyTorch and CUDA versions should match the hardware and driver version used for training.

```bash
git clone https://github.com/your-username/H-PromptPAR.git
cd H-PromptPAR

conda create -n hpromptpar python=3.10 -y
conda activate hpromptpar

pip install -r requirements.txt
```

If the repository does not yet contain `requirements.txt`, install the dependencies used by the training code, including PyTorch, torchvision, NumPy, Pillow, PyYAML, tqdm, and TensorBoard.

## Dataset Directory

Prepare PETA, PA-100K, and RAPV1 according to the following structure:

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

If your dataset uses a different directory layout, update `dataset.root`, `train_file`, `val_file`, and `test_file` in the configuration file.

## Split Files

Each split file should contain one sample per line. The exact format must match the dataset loader in the repository. A common format is:

```text
relative/image/path.jpg attribute_1 attribute_2 ... attribute_n
```

The following files are expected:

- `train.txt`: training split.
- `val.txt`: validation split used for model selection.
- `test.txt`: final evaluation split.

## Attribute Metadata

The configuration references an attribute name file:

```yaml
dataset:
  num_attributes: 35
  attribute_names_file: data/PETA/attributes.txt
```

For each dataset, ensure that:

1. `num_attributes` matches the number of attributes used by the dataset loader.
2. `attribute_names_file` points to the correct attribute list.
3. The attribute order in the split files matches the order in `attributes.txt`.
4. The standard split setting matches the protocol used for reported results.

## Dataset-Specific Notes

| Dataset | Configuration value | Important note |
|:---|:---|:---|
| PETA | `PETA` | Reported gains use the matched protocol described in the paper. |
| PA-100K | `PA-100K` | Reported gains use the matched protocol described in the paper. |
| RAPV1 | `RAPV1` | The model-selection protocol differs from the matched-protocol comparisons, so direct gain comparisons should be avoided. |

## Verify the Setup

Before training, run a short data-loading check or start training with a small number of epochs. Confirm that:

- Images can be opened from the configured root directory.
- The split files are found.
- The number of attributes matches the model output dimension.
- The CLIP checkpoint can be downloaded or loaded from the local cache.
- The selected GPU is visible to PyTorch.
