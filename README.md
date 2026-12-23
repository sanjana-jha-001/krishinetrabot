# 🤖 Krishi Netra Bot

![SIH 2025](https://img.shields.io/badge/SIH_2025-National_Winner-FF6F00?style=flat-square)
![Status](https://img.shields.io/badge/Deployment-Not_Deployed-lightgrey?style=flat-square)
![Gemini](https://img.shields.io/badge/Google-Gemini_2.5_Flash-4285F4?style=flat-square&logo=google&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.9+-3776AB?style=flat-square&logo=python&logoColor=white)

A CLI-based AI agricultural assistant built with **Google Gemini (`gemini-2.5-flash`)** to answer farming questions concisely — covering farm practices, government schemes, and crop diseases. Part of **Krishi Netra** (*National Winner, SIH 2025*).

## Features
- Interactive multi-turn terminal chat powered by `google-genai`.
- Domain-specific system instruction tailored for farmers and agricultural queries.
- Supports quick exit with `exit` or `quit`.

## Run Locally
1. Install the SDK:
   ```bash
   pip install google-genai
   ```
2. Set your Gemini API key as an environment variable (avoid hardcoding keys in source code):
   ```bash
   export GEMINI_API_KEY="your_gemini_api_key"
   ```
3. Run the chatbot:
   ```bash
   python main.py
   ```

## Krishi Netra Ecosystem
| Component | Repo | Description |
|---|---|---|
| 🌿 Crop Disease Detector | [disease](https://github.com/sanjana-jha-001/disease) | CNN-based leaf disease classification |
| 📊 Quality Predictor | [quality_prediction](https://github.com/sanjana-jha-001/quality_prediction) | ML-based produce quality grade prediction |
| 🌾 Price Predictor | [flask-apo-deploy](https://github.com/sanjana-jha-001/flask-apo-deploy) | Agricultural commodity price prediction API |

## Deployment Status
**Not deployed** (command-line prototype).
