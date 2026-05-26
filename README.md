# 🔬 MiMo Research AI

> An AI-powered research & analysis agent built on **Xiaomi MiMo API** — enter any topic and get an instant multi-angle breakdown: summary, pros/cons, future outlook, applications, and verdict scores.

![Python](https://img.shields.io/badge/Python-3.10+-blueviolet?style=flat-square&logo=python)
![MiMo](https://img.shields.io/badge/Powered%20by-Xiaomi%20MiMo-00d4ff?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)
![Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-cyan?style=flat-square)

---

## ✨ What It Does

**MiMo Research AI** is an agentic research assistant that autonomously:

- 📋 **Summarizes** any topic with key facts and context
- ✅ **Identifies strengths** and opportunities
- ⚠️ **Flags challenges** and risks
- 🚀 **Projects future outlook** and trends
- 💡 **Maps real-world applications**
- 📊 **Scores** relevance, maturity, adoption, and future potential

Just type a topic — the agent decides which analytical tools to call and in what order.

---

## 🗂 Project Structure

```
mimo-research-ai/
├── src/
│   └── research_agent.py    # Multi-tool research agent (ReAct loop)
├── docs/
│   └── index.html           # Interactive research dashboard (GitHub Pages)
├── .env.example
├── requirements.txt
└── README.md
```

---

## 🚀 Quick Start

```bash
git clone https://github.com/arashel666/mimo-research-ai.git
cd mimo-research-ai
pip install -r requirements.txt
cp .env.example .env   # add your MiMo API key
python src/research_agent.py
```

Or open `docs/index.html` in your browser for the visual dashboard.

---

## 🛠 Agent Tools

| Tool | What It Does |
|------|-------------|
| `analyze_topic` | Multi-angle deep dive (summary, pros, cons, future, etc.) |
| `compare_topics` | Side-by-side comparison across criteria |
| `generate_questions` | Key research questions for further exploration |

---

## 💡 Why I Built This

I've always been fascinated by the potential of AI agents to accelerate research and decision-making. I built early versions of this system but constantly hit API resource walls — limiting how deeply the agent could reason and how many topics it could analyze.

Xiaomi MiMo's 100T Token Creator Program changes everything. With proper API access, this research agent can evolve into a fully autonomous knowledge engine — crawling papers, synthesizing debates, and generating actionable insights at scale.

As a long-time Xiaomi fan with a full Mi ecosystem at home, contributing to MiMo's growth feels like a natural next step.

---

## 🌐 Live Demo

👉 **[arashel666.github.io/mimo-research-ai](https://arashel666.github.io/mimo-research-ai/)**

---

<p align="center">Built with ❤️ for the <a href="https://100t.xiaomimimo.com/">Xiaomi MiMo 100T Creator Program</a><br/>by <a href="https://github.com/arashel666">arashel666</a></p>
