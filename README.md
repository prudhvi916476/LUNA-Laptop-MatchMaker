# 🌙 LUNA - Your AI Laptop Matchmaker

[![Open in Streamlit](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://luna-laptop-matchmaker-7ujrd7b6qurfssvc4egebf.streamlit.app/)

**Live App:** https://luna-laptop-matchmaker-7ujrd7b6qurfssvc4egebf.streamlit.app/

Welcome to **LUNA**, a conversational AI assistant built with Streamlit and the Google GenAI SDK that helps users find the right laptop for their workflow, style, and budget.

## ✨ Features

* **Gemini Flash + Automatic Failover:** Uses the `google-genai` SDK targeting `gemini-3.5-flash` with live Google Search grounding (`GoogleSearch`) and automatic fallback across Gemini Flash models if a model or search quota is temporarily unavailable.
* **Premium Glassmorphism UI:** Custom Streamlit interface featuring frosted glass containers, smooth CSS chat bubble animations, and an interactive glowing LUNA avatar.
* **Dynamic State Animations:** The avatar pulses with a neon glow while LUNA is generating a recommendation.
* **Context-Aware Memory:** Tracks recent queries in the sidebar and passes recent conversation turns for follow-up questions.

## 🛠️ Tech Stack

* **Frontend / Framework:** [Streamlit](https://streamlit.io/)
* **AI SDK & Models:** [Google GenAI SDK (`google-genai`)](https://ai.google.dev/) with Gemini 3.5 / 2.5 Flash
* **Configuration:** `python-dotenv` (local `.env`) and Streamlit Secrets (`st.secrets`)

## 🚀 Local Setup

### Prerequisites
* Python 3.10+
* A Google Gemini API key from [Google AI Studio](https://aistudio.google.com/)

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/prudhvi916476/LUNA-Laptop-MatchMaker.git
   cd LUNA-Laptop-MatchMaker
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Configure your API key:**
   ```bash
   cp .env.example .env
   ```
   Open `.env` and add your Gemini API key:
   ```env
   GEMINI_API_KEY=your_gemini_api_key_here
   ```

4. **Run the app:**
   ```bash
   streamlit run app.py
   ```

## ☁️ Deployment

### Option 1: Streamlit Community Cloud (Recommended)
1. Push this repository to GitHub.
2. Go to [share.streamlit.io](https://share.streamlit.io/) and click **New app**.
3. Select this repository (`main` branch) and set **Main file path** to `app.py`.
4. Open **Advanced settings → Secrets** and add:
   ```toml
   GEMINI_API_KEY = "your_gemini_api_key_here"
   ```
5. Click **Deploy**.

### Option 2: Docker (Render / Railway / Cloud Run / VPS)
Build and run the container with your API key passed as an environment variable:
```bash
docker build -t luna-laptop-matchmaker .
docker run -p 8501:8501 -e GEMINI_API_KEY="your_gemini_api_key_here" luna-laptop-matchmaker
```
