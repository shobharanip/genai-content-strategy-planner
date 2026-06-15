# 🤖 GenAI Content Strategy Planner

> **LLM-powered multi-channel content planning for executives** — automate LinkedIn posts, email campaigns, and ad copy with AI-driven strategy.

[![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://python.org)
[![LangChain](https://img.shields.io/badge/LangChain-0.2+-green.svg)](https://langchain.com)
[![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4-412991.svg)](https://openai.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

---

## 📌 Business Problem

Executives and marketing leaders spend 10+ hours/week on content creation. GenAI can reduce this to minutes while maintaining strategic voice and brand consistency. This tool bridges the gap between **LLM capabilities** and **real marketing execution**.

---

## 🏗️ Project Architecture

```
genai-content-strategy-planner/
├── app/
│   ├── main.py                  # Streamlit UI
│   ├── content_planner.py       # Core LLM orchestration
│   ├── channel_adapters/
│   │   ├── linkedin.py            # LinkedIn post generator
│   │   ├── email.py               # Email sequence generator
│   │   └── ads.py                 # Ad copy generator (Google/Meta)
│   └── strategy_engine.py       # Content calendar + strategy layer
├── prompts/
│   ├── linkedin_prompts.py      # Prompt templates for LinkedIn
│   ├── email_prompts.py         # Prompt templates for email
│   └── ads_prompts.py           # Prompt templates for ad copy
├── notebooks/
│   ├── 01_prompt_engineering.ipynb   # Prompt design experiments
│   └── 02_content_eval.ipynb         # LLM output evaluation
├── requirements.txt
└── README.md
```

---

## ✨ Features

### 📱 Multi-Channel Content Generation
- **LinkedIn:** Thought leadership posts, carousel scripts, comment hooks
- **Email:** Subject lines, nurture sequences, re-engagement campaigns
- **Ads:** Google responsive search ads, Meta ad copy variants

### 🧠 Strategy Intelligence
- Input: Target audience, business goal, key message, tone
- Output: 30-day content calendar with channel-specific content
- Persona-aware tone calibration (executive, technical, consumer)

### 📊 Content Performance Prediction
- Engagement score estimation using RLHF-style preference model
- A/B variant generation for split testing
- SEO keyword integration for written content

### 🔄 Feedback Loop
- Human-in-the-loop refinement interface
- Content versioning and history
- Brand voice consistency checker

---

## 🛠️ Tech Stack

| Component | Technology |
|---|---|
| LLM | OpenAI GPT-4o / Anthropic Claude 3 |
| Orchestration | LangChain + LangGraph |
| Embeddings | OpenAI text-embedding-3-small |
| Vector Store | ChromaDB (brand voice memory) |
| UI | Streamlit |
| Evaluation | RAGAS / custom rubric scoring |

---

## 🚀 Quick Start

```bash
git clone https://github.com/shobharanip/genai-content-strategy-planner.git
cd genai-content-strategy-planner
pip install -r requirements.txt

# Set your API key
export OPENAI_API_KEY=your_key_here

# Run the app
streamlit run app/main.py
```

---

## 📝 Example Output

**Input:**
```
Goal: Promote AI leadership expertise
Audience: CTOs and VPs at Fortune 500
Tone: Authoritative but approachable
Key message: AI is a strategy problem, not a technology problem
```

**LinkedIn Post (Generated):**
> *Most AI initiatives fail not because of bad models — but because of bad strategy.*
> *I've seen teams with world-class engineers ship projects that deliver zero business value.*
> *The difference? Connecting AI capability to business outcomes from day one...*

---

## 🔗 Related Projects

- [multi-channel-funnel-analytics](https://github.com/shobharanip/multi-channel-funnel-analytics)
- [org-network-analytics-leadership](https://github.com/shobharanip/org-network-analytics-leadership)

---

## 👩‍💻 Author

**Shobharani Polasa** — AI & Data Leader | [LinkedIn](https://linkedin.com/in/shobharanip) | [GitHub](https://github.com/shobharanip)
