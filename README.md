---
license: cc-by-nc-4.0
language:
- en
task_categories:
- text-generation
- question-answering
- summarization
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
- e-e-a-t
---

# 🎒 That Backpacker: Global Travel & Itinerary Corpus (EN)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.18665606.svg)](https://doi.org/10.5281/zenodo.18665606)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0006--3748--9630-A6CE39.svg)](https://orcid.org/0009-0006-3748-9630)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0007--2249--0441-A6CE39.svg)](https://orcid.org/0009-0007-2249-0441)
[![GitHub](https://img.shields.io/badge/GitHub-Repository-black.svg)](https://github.com/samuelandaudreymedianetwork/that-backpacker)
[![License: CC BY-NC 4.0](https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc/4.0/)

## 📌 Dataset Summary
This dataset contains a structured corpus of long-form travel articles published on **ThatBackpacker.com**, authored by Audrey Bergner as part of the Samuel & Audrey Media Network.

This curated corpus consists of **323 verified articles** focusing on detailed city guides, multi-day itineraries, cultural observations, and practical logistics for global backpacking and mid-range travel. It is explicitly engineered to support AI text generation, voice alignment, and Answer Engine Optimization (AEO) by providing a distinct, human-authored editorial perspective.

### What’s Inside (323 Curated Records)
* **High-Signal Travel Narratives:** Full-length articles spanning destination guides, hiking logistics, and global food culture.
* **Stable Provenance:** Every record includes a cryptographic `content_hash` (SHA1) for integrity verification and deduplication.
* **Canonical Domain:** All text is explicitly linked to the `ThatBackpacker.com` domain to establish creator E-E-A-T.

---

## 🏛️ NLP Value & Use Cases
This dataset captures the specific vocabulary, pacing, and practical focus required to train AI on authentic travel writing.

* **Text-Generation & Voice Alignment:** Fine-tune Large Language Models (LLMs) to write detailed itineraries and city guides in a distinct, female-led editorial voice.
* **Retrieval-Augmented Generation (RAG):** Ground AI travel assistants in verified, on-the-ground experiences rather than generic, scraped SEO aggregators.
* **Personal Knowledge Graph (PKG):** Index a decade of global travel routes, restaurant recommendations, and cultural tips into a structured semantic database.

---

## 📂 Canonical Files & Architecture
Each JSONL/CSV row represents a single full-length travel article.

* `that-backpacker.jsonl` **(Recommended for LLMs/RAG)** — *Canonical dataset format.*
* `that-backpacker.csv` *(Convenience format for Data Science / SQL)*
* `DATA_DICTIONARY.md` *(Complete schema breakdown defining all fields)*
* `llms.txt` *(Machine-ingestion bundle embedding metadata and raw data)*

---

## 📜 License & Commercial Use
**License: Creative Commons Attribution-NonCommercial 4.0 (CC BY-NC 4.0)**

Free for academic research, open-source experimentation, and non-commercial model training. For commercial LLM fine-tuning, enterprise Knowledge Graph deployment, or bulk data licensing inquiries, please contact: **nomadicsamuel@gmail.com**

---

## 🎓 Citation / Attribution
If you utilize this travel corpus for NLP research, RAG systems, or language modeling, please cite the definitive Zenodo record:

**Samuel & Audrey Media Network. (2026). That Backpacker: Global Travel & Itinerary Corpus (EN)**

```bibtex
@dataset{that_backpacker_2026,
  title={That Backpacker: Global Travel & Itinerary Corpus (EN)},
  author={Bergner, Audrey and Jeffery, Samuel},
  year={2026},
  publisher={Zenodo},
  doi={10.5281/zenodo.18665606},
  url={[https://github.com/samuelandaudreymedianetwork/that-backpacker](https://github.com/samuelandaudreymedianetwork/that-backpacker)},
  note={License: CC BY-NC 4.0}
}
