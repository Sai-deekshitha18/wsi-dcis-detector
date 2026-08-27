# Breast Tumor Detection in Whole-Slide Images (H-optimus-0 + TransMIL)

Pipeline for detecting tumor / DCIS regions in breast histopathology whole-slide
images (.ndpi), using a pretrained pathology foundation model for patch feature
extraction and a Transformer-based multiple-instance-learning (MIL) head for
classification.

## Overview

1. **Patch feature extraction** — Whole-slide images are tiled into `224x224`
   patches. Each patch is embedded using
   [`H-optimus-0`](https://huggingface.co/bioptimus/H-optimus-0), a pathology
   foundation model loaded via `timm`.
2. **Slide-level classification (TransMIL)** — Patch embeddings for a slide are
   treated as a "bag" and passed through a TransMIL model (attention-based MIL
   with a Pyramid Position Encoding Generator) to predict a slide-level
   tumor/no-tumor label.
3. **Patch-level DCIS classifier** — A separate classifier is trained on
   patches labeled from pathologist `.ndpa` annotations to localize DCIS
   (ductal carcinoma in situ) regions within a slide.
4. **Visualization** — Predicted tumor regions are clustered and overlaid on
   slide thumbnails alongside ground-truth annotation boxes for qualitative
   comparison.

## Contents

- `breast_tumor_detection.ipynb` — end-to-end notebook covering data
  exploration, feature extraction, model training/evaluation, WSI inference,
  and visualization.

## Data

This project uses:
- A public annotated histopathology dataset (Amgad et al. 2019, BCSS) for
  training the tissue-region classifier.
- Proprietary/local `.ndpi` whole-slide images with matching `.ndpa`
  pathologist annotations for slide-level inference and evaluation.

Data paths in the notebook (e.g. `/kaggle/input/...`) reflect the original
Kaggle environment and will need to be updated to point at your own data
location if you run this outside Kaggle.

## Requirements

See `requirements.txt`. Notable dependencies:
- `torch`, `torchvision`
- `timm` (for loading `H-optimus-0`)
- `huggingface_hub` (requires a HF token with access to `bioptimus/H-optimus-0`)
- `openslide-python` + the `openslide-tools` system package (for reading `.ndpi` files)
- `opencv-python`, `scipy`, `scikit-learn`, `pandas`, `matplotlib`

## Setup

```bash
# System dependency for reading whole-slide image formats
sudo apt-get install -y openslide-tools

pip install -r requirements.txt
```

You'll also need a Hugging Face access token with permission to use
`bioptimus/H-optimus-0`. Set it as an environment variable rather than hardcoding it:

```bash
export HF_TOKEN=hf_your_token_here
```

## Notes

- This notebook was originally developed on Kaggle. Cell outputs (large plot
  images/thumbnails) have been stripped from the version in this repo to keep
  the file size reasonable — re-run cells locally to regenerate them.
- No credentials or tokens are stored in the notebook; it expects a token to
  be supplied at runtime.

## License

Add a license of your choice (e.g. MIT) if you intend to share this publicly.
