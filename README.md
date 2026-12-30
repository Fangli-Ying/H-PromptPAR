# H-PromptPAR Documentation

This directory contains the GitHub-ready documentation for H-PromptPAR.

## Pages

| File                                       | Description                                                     |
|:------------------------------------------ |:--------------------------------------------------------------- |
| [`index.md`](index.md)                     | Project homepage, badges, highlights, results, and quick start  |
| [`installation.md`](installation.md)       | Environment setup, dataset structure, and split-file notes      |
| [`training.md`](training.md)               | Two-stage training, evaluation, outputs, and reproducibility    |
| [`configuration.md`](configuration.md)     | Explanation of `config.yml` and required placeholders           |
| [`results.md`](results.md)                 | Benchmark table, protocol notes, citation, and acknowledgements |
| [`configs/config.yml`](configs/config.yml) | Reference configuration file                                    |

## Suggested Repository Structure

```text
H-PromptPAR/
├── README.md
├── requirements.txt
├── LICENSE
├── train.py
├── test.py
├── configs/
│   ├── peta_stage1.yaml
│   ├── peta_stage2.yaml
│   ├── pa100k_stage1.yaml
│   ├── pa100k_stage2.yaml
│   ├── rapv1_stage1.yaml
│   └── rapv1_stage2.yaml
├── data/
├── outputs/
└── docs/
    ├── index.md
    ├── installation.md
    ├── training.md
    ├── configuration.md
    ├── results.md
    ├── assets/
    └── configs/
        └── config.yml
```

## README Placement

For GitHub, the main project homepage should be `README.md` at the repository root. You can copy `docs/index.md` to `README.md`, or keep `README.md` concise and link to the detailed pages in `docs/`.

Example root README link block:

```markdown
## Documentation

- [Installation and Data Preparation](docs/installation.md)
- [Training and Evaluation](docs/training.md)
- [Configuration Guide](docs/configuration.md)
- [Results and Citation](docs/results.md)
```

## Assets

Place the method figure, qualitative examples, and poster images in `docs/assets/`. For example:

```text
docs/assets/
├── method.png
├── qualitative.png
└── poster.png
```

Reference them from Markdown using relative paths:

```markdown
![H-PromptPAR method overview](docs/assets/method.png)
```
