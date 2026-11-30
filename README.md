# AfriMOE: Language Family and Script as Routing Signals for African Multilingual Text Classification

AfriMOE investigates language family and writing script as deterministic routing signals for Mixture-of-Experts (MoE) models in African multilingual text classification.

## Overview

This study evaluates a shared-encoder MoE framework across three African multilingual NLP benchmarks using two pretrained encoders.

**Objectives**
- Investigate language family and script as expert-routing signals.
- Compare linguistic grouping with random expert grouping.
- Evaluate expert specialization across different NLP tasks.
- Analyze the effects of pretrained encoder selection.

## Datasets

| Dataset | Task | Languages | Instances |
|---|---|---:|---:|
| AfriHate | Hate speech classification | 15 | 90,449 |
| AfriSenti | Sentiment classification | 14 | 112,515 |
| AfriEmo | Emotion classification | 15 | 56,308 |

## Pretrained Encoders
- AfroXLMR-Social
- AfriBERTa-large

## Experimental Configurations

1. **MFT:** Multilingual Fine-Tuning
2. **LW-MoE:** Language-Wise MoE
3. **LS-MoE:** Language-Script MoE
4. **LF-MoE:** Language-Family MoE
5. **FS-MoE:** Family-Script MoE
6. **Random-MoE:** Random-Grouping MoE

The five MoE configurations use a shared encoder, independent classification heads, and deterministic language-based expert routing.

## Experimental Setup

| Parameter | Value |
|---|---|
| Framework | PyTorch 2.3.1 |
| NLP Library | Hugging Face Transformers |
| Optimizer | AdamW |
| Learning Rate | 1 × 10⁻⁵ |
| Epochs | 5 |
| Maximum Sequence Length | 256 |
| Training Batch Size | 16 |
| Evaluation Batch Size | 32 |
| Train-Test Split | 90:10 |
| Random Seed | 84 |
| CUDA | 11.8 |

## Results

**AfroXLMR-Social — Macro-F1 (%)**

| Configuration | AfriHate | AfriSenti | AfriEmo |
|---|---:|---:|---:|
| MFT | 77.2 | 66.9 | 53.1 |
| LW-MoE | 78.0 | **67.7** | 51.6 |
| LS-MoE | 77.5 | 67.6 | 53.0 |
| LF-MoE | 77.8 | 67.4 | **53.9** |
| FS-MoE | 78.2 | 67.6 | 53.4 |
| Random-MoE | **78.4** | 66.4 | 53.2 |

**AfriBERTa-large — Macro-F1 (%)**

| Configuration | AfriHate | AfriSenti | AfriEmo |
|---|---:|---:|---:|
| MFT | 70.8 | **61.4** | **39.5** |
| LW-MoE | 72.1 | 59.5 | 34.1 |
| LS-MoE | 71.1 | 59.9 | **39.5** |
| LF-MoE | 71.0 | 59.5 | 37.3 |
| FS-MoE | 71.3 | 59.6 | 37.0 |
| Random-MoE | **72.3** | 60.6 | 36.7 |

## Key Findings

- Random-MoE achieves the highest AfriHate performance with both encoders.
- LW-MoE achieves the best AfriSenti performance with AfroXLMR-Social.
- LF-MoE achieves the best AfriEmo performance with AfroXLMR-Social.
- MFT performs best on AfriSenti with AfriBERTa-large.
- No routing strategy consistently outperforms all alternatives.

These findings demonstrate that expert specialization is dependent on the dataset and pretrained encoder.


## Dataset Preparation

This project uses three African multilingual NLP datasets. Download them from their respective official repositories:

### 1. AfriHate
Hate speech and abusive language classification across 15 African languages.

- **Dataset:** [AfriHate – Hugging Face](https://huggingface.co/datasets/afrihate/afrihate)

### 2. AfriSenti
Multilingual sentiment analysis dataset covering African languages.

- **Dataset:** [AfriSenti – GitHub](https://github.com/afrisenti-semeval/afrisent-semeval-2023/tree/main/data)

### 3. AfriEmo
Multilingual emotion classification dataset.

- **Dataset:** [AfriEmo – GitHub](https://github.com/AfriEmotion/AfriEmotion/tree/main/raw_data)

### Dataset Organization

After downloading, organize the datasets as follows:

```text
data/
├── afrihate/
├── afrisenti/
└── afriemo/
```

**Note:** Dataset files are not included in this repository. Users should download them from the original sources and comply with their respective licenses and usage conditions.

## Implementation Status

This repository is intended to provide the dataset preprocessing, model architectures, expert-routing strategies, training procedures, evaluation scripts, and experimental results associated with the study. Implementation files will be added progressively.

## Evaluation

Macro-F1 is the primary evaluation metric. AfriHate and AfriSenti use multi-class evaluation, while AfriEmo uses multi-label Macro-F1 across six emotion categories.

## Limitations and Future Work

Future work includes learned routing, multiple random partitions, multi-seed experiments, cross-language expert sharing, and parameter-efficient fine-tuning.

## Ethical Considerations

The project is intended for research in African multilingual NLP. Models trained on potentially offensive or hateful content should not be used as the sole basis for high-stakes moderation without human oversight.

## Citation

Citation details will be added following confirmation of the manuscript's authorship and publication status.

## License

MIT License. See the `LICENSE` file. Third-party datasets and pretrained models remain subject to their respective licenses.

**Repository:** https://github.com/Attahir3/AfriMOE
