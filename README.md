---
pretty_name: "That Backpacker (Articles, EN)"
license: cc-by-nc-4.0
language:
  - en
task_categories:
  - text-generation
  - question-answering
  - summarization
size_categories:
  - 10K<n<100K
tags:
  - travel
  - tourism
  - travel-guides
  - itineraries
  - city-guides
  - hiking
  - food
  - culture
  - creator-corpus
---

# That Backpacker (Articles, EN)

A dataset of long-form travel articles from **That Backpacker** (Samuel & Audrey Media Network). Content focuses on destination guides, itineraries, practical logistics, food, culture, and on-the-ground travel experiences.

## What’s inside

- **323** article records
- Formats:
  - `that-backpacker.jsonl` (canonical)
  - `that-backpacker.jsonl.gz`
  - `that-backpacker.csv` (same fields as JSONL; one row per record)
  - `that-backpacker.csv.gz`

## Record fields (typical)

Common fields include:
- `id` — stable identifier
- `title` — article title
- `text` — full article text
- `lang` — `en`
- `domain` — source domain
- `source` — dataset slug (`that-backpacker`)
- `content_hash` — integrity/dedupe hash of the text

See `DATA_DICTIONARY.md` and `SCHEMA.json` for full details.

## Loading examples

### Python (datasets)

```python
from datasets import load_dataset

ds = load_dataset("samuelandaudreymedianetwork/that-backpacker", data_files="that-backpacker.jsonl")["train"]
print(ds[0]["title"])
print(ds[0]["text"][:200])
```

### Python (jsonlines)

```python
import json

with open("that-backpacker.jsonl", "r", encoding="utf-8") as f:
    first = json.loads(next(f))
print(first["title"])
```

## License

CC BY-NC 4.0 (cc-by-nc-4.0)

## Hugging Face

https://huggingface.co/datasets/samuelandaudreymedianetwork/that-backpacker
