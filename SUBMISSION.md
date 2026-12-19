# Form fields

**Project Title:** ScamShield: Fine-tuned Transformer for SMS Scam Detection

**Briefly describe your idea:**
SMS scams (fake prizes, bank "verification" links, OTP fraud) are among the most common ways ordinary people lose money. ScamShield is an open, lightweight scam detector. We refined the UCI SMS Spam dataset by normalising text, removing duplicates that leak between train and test, making a stratified 80/10/10 split, and adding scam-signal features. We released it on Hugging Face. We then fine-tuned DistilRoBERTa on it, compared it against a TF-IDF baseline, and evaluated it on a held-out test set (99.22% accuracy and spam F1 0.969, against 97.67% and 0.909 for the baseline). The model is published with a full model card, and a Gradio demo app gives a verdict plus human-readable red flags (links, urgency, money, credential requests). The whole pipeline is reproducible in one Kaggle notebook. Next steps: Indian UPI/KYC scams, Hinglish, and an on-device mobile version.

**GitHub:** https://github.com/ShantanuKadukar56/scamshield
**Kaggle:** https://www.kaggle.com/code/shantanukadukar06/scamshield
**Hugging Face:** https://huggingface.co/Shantanu64/scamshield-distilroberta
**Additional URL:** https://huggingface.co/datasets/Shantanu64/scamshield-sms-refined

---
# LinkedIn post
🛡️ We just built and released **ScamShield**, an open-source AI model that detects scam SMS messages.

Fake prizes, "your account is suspended" links, OTP fraud: these texts cost people real money every day. For the #HackCulture "Build, Customize & Release Your Model" challenge we:
✅ Refined a public SMS dataset (removed leaking duplicates, added scam-signal features)
✅ Fine-tuned DistilRoBERTa: 99.22% accuracy, spam F1 0.969 (baseline 0.909)
✅ Released the model and the refined dataset openly on Hugging Face

Model 👉 https://huggingface.co/Shantanu64/scamshield-distilroberta
Dataset 👉 https://huggingface.co/datasets/Shantanu64/scamshield-sms-refined
Code 👉 https://github.com/ShantanuKadukar56/scamshield
Notebook 👉 https://www.kaggle.com/code/shantanukadukar06/scamshield

#AI #MachineLearning #HuggingFace #Kaggle #CyberSecurity #OpenSource

---
# X post
Built ScamShield 🛡️: a fine-tuned DistilRoBERTa that catches scam SMS (99.2% acc, spam F1 0.969). Model + dataset open on @huggingface: https://huggingface.co/Shantanu64/scamshield-distilroberta #AI #Kaggle
