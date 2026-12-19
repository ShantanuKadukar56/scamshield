# 🛡️ ScamShield: fine-tuned SMS scam detector

SMS scams cost people real money every day. ScamShield is a small, fast transformer that flags scam/spam texts. It is fine-tuned on a refined public dataset and released openly with a live demo.

| | Link |
|---|---|
| 🤗 Model | https://huggingface.co/Shantanu64/scamshield-distilroberta |
| 🤗 Dataset | https://huggingface.co/datasets/Shantanu64/scamshield-sms-refined |
| 📓 Kaggle notebook | https://www.kaggle.com/code/shantanukadukar06/scamshield |

## What we built
1. **Dataset refinement:** UCI SMS Spam Collection, whitespace-normalised, **exact duplicates removed** (they leak between train and test and inflate scores), stratified 80/10/10 split, and engineered signals (`has_url`, `has_phone`, `has_money`, `length`).
2. **Baseline:** TF-IDF + Logistic Regression.
3. **Fine-tuning:** `distilroberta-base`, 3 epochs, fp16, best checkpoint chosen by validation F1.
4. **Evaluation:** held-out test set, classification report, and confusion matrix.
5. **Release:** dataset and model (with model card) pushed to Hugging Face. `space/` has a Gradio demo app that shows the verdict and human-readable red flags; run it locally with `python space/app.py`.

## Results (test set)
| Model | Accuracy | F1 (spam) |
|---|---|---|
| TF-IDF + LogReg | 97.67% | 0.909 |
| **ScamShield** | **99.22%** | **0.969** |

On 516 held-out messages: 450/452 normal messages and 62/64 scams classified correctly. Spam F1 went from 0.909 to 0.969, about 66% fewer F1 errors than the baseline.

## Reproduce
Open `scamshield-kaggle.ipynb` on Kaggle with a GPU, add the `HF_TOKEN` secret, set `HF_USER`, and choose Run All.
To regenerate the notebook: `python build_notebook.py`.

## Repo layout
- `scamshield-kaggle.ipynb`: end-to-end pipeline
- `build_notebook.py`: notebook source
- `space/`: Gradio demo app (verdict + red flags)

## Limitations and next steps
English and UK-centric data. Next steps: add Indian UPI/OTP/KYC scam samples and Hinglish, and ship an on-device (ONNX) version for phones.
