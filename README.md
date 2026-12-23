# 🤖 Krishi Netra Bot

A CLI-based AI agricultural assistant built with **Google Gemini (`gemini-2.5-flash`)** to answer farming questions concisely — covering farm practices, government schemes, and crop diseases.

> Part of the **Krishi Neta AgriTech AI Platform**.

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

## Related Repositories
| Component | Repo | Description |
|---|---|---|
| 🌿 Crop Disease Detector | [disease](https://github.com/sanjana-jha-001/disease) | CNN-based leaf disease classification |
| 📊 Quality Predictor | [quality_prediction](https://github.com/sanjana-jha-001/quality_prediction) | ML-based produce quality grade prediction |

## Deployment Status
**Not deployed** (command-line prototype).
