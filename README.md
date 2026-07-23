# TalkPlayData Challenge — Submitted Inference System (Blind B v2, composite 0.49)

Inference-only repo: the exact retriever, rescorer, and cached artifacts used for
the submitted Blind B run. No training code.

## How it works

**Retrieval:** nine cheap candidate sources are unioned per turn — BM25 over
track metadata, a LoRA-fine-tuned two-tower dialogue encoder (dense ANN +
artist expansion + last-track nearest-neighbor), Qwen3-Embedding-0.6B metadata
similarity, CF-BPR collaborative filtering, session-mean nearest-neighbor,
a leak-free co-occurrence table, and SASRec semantic-bucket expansion (RQ-VAE
codes over track attributes). The two-tower encoder's query side is a
role-tagged dialogue anchor built from prior turns, recommendations, and
per-turn accept/reject reactions derived from the session's goal-progress
signal.

**Rescore:** every unioned candidate is scored by a 67-feature LightGBM
LambdaMART model (multi-source retrieval agreement, dialogue/goal-progress
features, popularity, recency) and the top 20 are kept.

Full technical writeup: see the main repo's `paper_wikis/paper_draft.md`.

## Setup

```bash
python -m venv .venv && source .venv/bin/activate
pip install torch==2.11.0 sentence-transformers==5.4.1 peft==0.19.1 \
  transformers==5.7.0 lightgbm==4.6.0 bm25s==0.3.8 datasets==4.8.5 \
  numpy==1.26.4 laion_clap==1.1.7 tqdm

git clone https://github.com/eugeneyan/semantic-ids-llm third_party/semantic-ids-llm
git -C third_party/semantic-ids-llm checkout b730d483fff40db97905e3473f8db21f4bf2376b
```

The SASRec bucket-expansion source imports `src/` from that clone at runtime.

All other artifacts (LoRA retriever weights, SASRec checkpoint, LTR booster,
BM25 index, semantic IDs, co-occurrence table, and embedding caches) are
included in this repo (`models/`, `cache/`). Large embedding files are stored
with Git LFS — run `git lfs install` before cloning, or `git lfs pull` after.

## Run inference on a Blind B-format dataset

```bash
OMP_NUM_THREADS=1 MKL_NUM_THREADS=1 \
python scripts/inference/run_inference_fusion_recall_expansion.py \
  --tid blind_b_run \
  --dataset <your-blind-b-dataset-on-huggingface> \
  --blind_mode --out_dir exp/inference/blind_b \
  --topk 20 \
  --tt_model models/twotower_v8d/final --tt_index cache/twotower_v8d \
  --anchor_v8d \
  --tt_pool 2000 --artist_expansion --last_nn_k 100 --last_nn_src 2 \
  --bm25_missing_floor 0.05 \
  --qwen_pool 500 --cf_pool 200 --session_mean_k 100 \
  --cooccur_table cache/cooccur/next_song_leakfree_6k_excluded.npz \
  --cooccur_ks 300,150,50 \
  --infer_progress_labels --goal_substitute_positive \
  --semantic_ids_dir cache/semantic_ids/runC2_attributes_L2C64 \
  --sasrec_ckpt models/sasrec/sasrec_runC2_L2C64/best_model.pth \
  --sasrec_top_k_l0 3 --sasrec_max_cands 300 \
  --ltr_model models/ltr/ltr_v8d_s3cap_nl31_lr0p08.txt
```

Replace `--dataset` with your Blind-B-format HuggingFace dataset id (must
match the `talkpl-ai/TalkPlayData-Challenge-Blind-B` schema: sessions with
goal/GPA/thoughts stripped). Output is written to `--out_dir` as one
`{session_id, user_id, turn_number, predicted_track_ids[20]}` record per turn;
this repo does not generate the paired natural-language response.
