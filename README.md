# Clinically Faithful Radiology Report Summarization (OpenI Benchmark & Audit)

Research codebase supporting ongoing work on **Evidence-Grounded Radiology Report Summarization** 

## Overview & Key Findings

1. **Multimodal Alignment Benchmark (`01_clip_openi_retrieval_prototype.ipynb`, `02_biomedclip_vs_clip_benchmark.ipynb`)**
   - Benchmarked zero-shot Image-to-Report (I2R) and Report-to-Image (R2I) retrieval on the Indiana University (OpenI) Chest X-ray dataset (N = 100 frontal studies).
   - **Result:** Domain-specific **BiomedCLIP** (PubMedBERT + ViT-B/16) outperformed general-domain OpenAI CLIP across all text formulations, improving I2R Recall@10 from `11.0%` to `20.0%` and R2I Recall@10 from `13.0%` to `25.0%` on combined *Findings + Impression* text.

2. **Seq2Seq Summarization & Clinical Error Taxonomy (`03_flan_t5_summarization_audit.ipynb`)**
   - Evaluated **fine-tuned FLAN-T5-Small** vs. **Lead-1 extractive** on *Findings → Impression* generation (`12.12%` vs. `8.35%` ROUGE-1).
   - Conducted a 20-case clinical audit uncovering critical failure modes hidden by ROUGE: **pathological omissions** (e.g., dropping pleural effusion and atelectasis), **anatomical system confusion**, **negation inversions**, and **decoding repetition loops** triggered by de-identification tokens (`XXXX`).

3. **Patient-Level Partitioning & Leakage Audit (`04_patient_split_leakage_audit.ipynb`)**
   - Enforced strict patient-level (`uid`) train/validation/test splits (`2,087 / 298 / 295` reports across `3,231` unique patients) with **0 patients overlapping across splits**.
   - Quantified institutional template boilerplate redundancy (`31.2%` of test findings match training templates at Jaccard similarity ≥ 0.85).

## Repository Structure
- `01_clip_openi_retrieval_prototype.ipynb`: Baseline OpenAI ViT-B/32 CLIP retrieval prototype.
- `02_biomedclip_vs_clip_benchmark.ipynb`: Quantitative comparison of CLIP vs. BiomedCLIP across *Impression*, *Findings*, and *Combined* text.
- `03_flan_t5_summarization_audit.ipynb`: Extractive and FLAN-T5-Small summarization baselines with qualitative clinical error auditing.
- `04_patient_split_leakage_audit.ipynb`: Patient-level (`uid`) splitting and Jaccard template overlap diagnostics.

## How to Run
1. Clone the repository and install dependencies:
   ```bash
   git clone [https://github.com/seraanil02-byte/clinical-radiology-summarization-audit](https://github.com/seraanil02-byte/clinical-radiology-summarization-audit)
   cd clinical-radiology-summarization-audit
   pip install -r requirements.txt

1. Set your Kaggle API credentials (export KAGGLE_API_TOKEN="your_token") or open any .ipynb notebook directly in Google Colab.   
2. Run the cells sequentially to download the Indiana University (OpenI) dataset and reproduce the retrieval, summarization, and leakage audit tables.

