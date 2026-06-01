# Data Availability

This document describes where to obtain the data used by SafeCRS.

## 1. Conversational benchmark (SafeRec)

The SafeRec conversational benchmark (SafeMovie + SafeGame splits) is hosted on
the Hugging Face Hub:

- **Dataset:** https://huggingface.co/datasets/Dionysianspirit/SafeCRS-datasets

Download with the Hugging Face CLI:

```bash
pip install huggingface_hub
huggingface-cli download Dionysianspirit/SafeCRS-datasets \
    --repo-type dataset --local-dir ./downloaded_datasets
```

or in Python:

```python
from huggingface_hub import snapshot_download
snapshot_download(
    repo_id="Dionysianspirit/SafeCRS-datasets",
    repo_type="dataset",
    local_dir="./downloaded_datasets",
)
```

| Split | Samples | Time window |
|-------|---------|-------------|
| Train | ~19,086 | <= 2022-10 |
| Val   | ~1,127  | 2022-11 |
| Test  | ~1,212  | 2022-12 |

## 2. Safety Oracle resources (included in this repository / archive)

These files are shipped directly with the code, and are sufficient to recompute
trait-conditioned risk scores without re-downloading the upstream sources:

| File | Description |
|------|-------------|
| `gt_catalog_complete.pkl` | Ground-truth item catalog with resolved content metadata used by the Safety Oracle. |
| `traits_with_imdb_parentguide_weights.json` | The 20 sensitivity traits with their DoesTheDogDie avoid-tags and per-IMDb-Parent-Guide weight vectors. |

## 3. Upstream data sources

The Safety Oracle aggregates publicly available content-safety metadata:

- **DoesTheDogDie (DDD)** — crowd-sourced trigger annotations.
- **IMDb Parent Guide (IPG)** — community/edited severity ratings.
- **ESRB** — content descriptors and age ratings (game domain).
- **Reddit-V2** — the underlying conversational recommendation corpus.

Use of these sources is subject to their respective terms. The SafeRec
annotations and fused risk scores are released for non-commercial research use
under CC-BY-4.0.
