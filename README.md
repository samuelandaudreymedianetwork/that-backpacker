---
license: cc-by-nc-4.0
language:
- en
task_categories:
- text-generation
- question-answering
- summarization
- text-retrieval
tags:
- travel
- tourism
- travel-guides
- itineraries
- city-guides
- hiking
- food
- culture
- article-corpus
- creator-archive
- text-corpus
- retrieval
- nlp
size_categories:
- 100K<n<1M
---

# That Backpacker Article Corpus

This dataset contains a structured corpus of long-form travel articles published on **ThatBackpacker.com**, authored primarily by Audrey Bergner as part of the Samuel & Audrey Media Network.

The corpus includes **323 article records** covering destination guides, multi-day itineraries, hiking, food travel, cultural experiences, city guides, transportation, accommodations, and practical travel planning.

It is intended for non-commercial research, retrieval workflows, text analysis, topic exploration, archive search, travel-writing study, and media organization.

## Canonical links

- Hugging Face dataset: https://huggingface.co/datasets/samuelandaudreymedianetwork/that-backpacker-article-corpus
- GitHub repository: https://github.com/samuelandaudreymedianetwork/that-backpacker-article-corpus
- Zenodo DOI: https://doi.org/10.5281/zenodo.18665606
- Source website: https://thatbackpacker.com

## Dataset contents

| Record type | Count |
|---|---:|
| `article` | 323 |

## Snapshot details

| Field | Value |
|---|---:|
| Article records | 323 |
| Records with titles | 323 |
| Records with content hashes | 323 |
| Language | English |
| Approximate total words | 978,251 |
| Approximate total characters | 5,691,019 |

## What is included

- Full article text
- Article titles
- Stable record identifiers
- Source/domain metadata
- Language metadata
- Content hashes for deduplication and integrity checks
- JSONL and CSV formats
- Data dictionary, schema, citation file, license file, manifest, checksums, and llms exports

Each JSONL or CSV row represents one full-length article record.

## Files

- `that-backpacker.jsonl` — canonical structured article records
- `that-backpacker.jsonl.gz` — compressed JSONL
- `that-backpacker.csv` — spreadsheet-friendly export
- `that-backpacker.csv.gz` — compressed CSV
- `DATA_DICTIONARY.md` — field definitions
- `SCHEMA.json` — machine-readable schema
- `CITATION.cff` — citation metadata
- `LICENSE.txt` — license text
- `MANIFEST.json` — package manifest
- `SHA256SUMS.txt` — file checksums
- `llms.txt` — short machine-readable dataset guide
- `llms-that-backpacker-article-corpus.txt` — full plain-text export

## Potential use cases

This dataset may be useful for:

- searching a long-form travel article archive
- studying travel writing structure, voice, and practical guide formatting
- topic modeling across destinations, itineraries, food, culture, and outdoor travel
- named entity extraction for places, restaurants, accommodations, attractions, routes, and travel concepts
- classification or clustering by destination, article type, trip length, travel style, or activity
- non-commercial experimentation with retrieval and summarization workflows
- archive organization and content inventory management

## Limitations

This dataset contains article text and metadata, not a complete or current travel guide.

Some articles may include historical prices, older transport information, outdated business details, changed routes, accommodation information, or destination conditions that have evolved since publication. Users should verify current travel details from up-to-date official, local, and operator sources before relying on practical information.

The corpus may include older writing styles, legacy formatting, affiliate callouts, and content created across different stages of the That Backpacker website. Article text is preserved as source corpus material; package cleanup focused on dataset naming, documentation, metadata consistency, and file organization.

## Notes on cleanup and naming

The public Hugging Face repository uses the stable slug `that-backpacker-article-corpus`. The canonical data files retain the concise `that-backpacker` basename because it matches the source website and original corpus identity.

The previous full `llms.txt` bundle was replaced with a short `llms.txt` guide plus a separate full export file named `llms-that-backpacker-article-corpus.txt`.

## License

Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0).

For commercial licensing inquiries, expanded usage rights, or partnership questions, contact nomadicsamuel@gmail.com.

## Citation

Samuel & Audrey Media Network. (2026). *That Backpacker Article Corpus*. Zenodo. https://doi.org/10.5281/zenodo.18665606
