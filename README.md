# TinyStories GPT: BPE → SGNS → GPT → SFT

Учебный проект: собрать языковую модель с нуля на TinyStories, обучить на инструкциях и сгенерировать короткие истории по трём заданным словам.

## 1. Требования

```
torch==2.8.0+cpu
requests==2.32.5
numpy==2.0.2
tqdm==4.67.1
```

## 2. Источники данных

| Корпус | Источник | Файл |
|---|---|---|
| TinyStories | `roneneldan/TinyStories` | `TinyStories-train.txt` |
| TinyStories-Instruct | `roneneldan/TinyStoriesInstruct` | `TinyStories-Instruct-train.txt` |

`source_record_limit=5000` (по 5000 записей с каждого корпуса до фильтрации). Seed: `20261119`. Разбиение: `98% / 1% / 1%`.

## 3. Структура

```
submission/
  assignment.ipynb
  src/
  requirements.txt
  README.md
  artifacts/
    data_splits.json
    data_audit.json
    tokenizer.json
    embeddings.pt
    pretrained.pt
    sft.pt
    config.json
    metrics.json
    generations.jsonl
    manual_review.csv
    experiments_A.json
    experiments_B.json
    experiments_C.json
    ablation_sgns.png
    pretrain_loss.png
    sft_loss.png
    sgns_loss.png
    tests_section3.log
    tests_section4.log
    tests_section5.log
    tests_section6.log
    tests_section7.log
    tests_section9.log
```

Файлы pretrained.pt и sft.pt можно скачать из [Goodle Disc](https://drive.google.com/drive/folders/1OUVeTOzI0gid2HVsb8psxIiSoDr3NOJw?usp=sharing)
