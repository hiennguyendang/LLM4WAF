# 🔐 LLM4WAF – AI-Powered WAF Evasion Framework

## 🚀 Overview

This project explores how **Large Language Models (LLMs)** and **Reinforcement Learning (RL)** can be used to generate web attack payloads that bypass real-world Web Application Firewalls (WAFs).

We build a **multi-phase training pipeline** and evaluate it against systems like **ModSecurity** and **Coraza** on the DVWA environment.

---

## 💡 Key Idea

Instead of manually crafting attack payloads, we train an AI system to:

* Generate SQLi/XSS payloads automatically
* Learn from WAF feedback
* Adapt its strategy using Reinforcement Learning

---

## 🧠 System Pipeline

### Phase 1 – Supervised Learning (SFT)

* Learn basic payload generation from dataset

### Phase 2 – Reasoning-based Learning

* Incorporate context, history, and attack strategies

### Phase 3 – Reinforcement Learning

* Interact with real WAF systems
* Reward: bypass (+1), block (-1)
* Learn adaptive attack strategies

---

## 📊 Results

* Achieved high bypass rates on multiple WAF systems
* RL significantly improves adaptability
* Demonstrates feasibility of AI-driven security testing

---

## 🛠️ Tech Stack

* Python
* PyTorch / Hugging Face
* Reinforcement Learning
* Docker (WAF simulation)
* Gradio (demo interface)

---

## 🎯 My Contribution

* Worked on building and experimenting with the AI pipeline
* Implemented training / evaluation workflows
* Explored LLM + RL integration for security applications

---

## 📦 Demo

* Interactive Gradio interface for attack simulation
* Real-time payload generation and WAF testing

---

## 🚧 Status

This project is part of an academic research effort and is continuously being improved.

---

## ⚡ Quick Start

```bash
git clone https://github.com/dung-h/LLM4WAF.git
cd LLM4WAF
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

### Model Adapters

Adapters are not included in the repository. Download and extract them into the `experiments/` directory with the following structure:

* `remote_phi3_mini_phase{1,2,3_rl}`
* `remote_qwen_3b_phase{1,2,3_rl}`
* `remote_gemma2_2b_phase{1,2,3_rl}`

---

## 🧪 WAF Environment Setup

```bash
docker-compose -f docker-compose.multiwaf.yml up -d --remove-orphans
```

Available endpoints:

* ModSecurity PL1: `http://localhost:8000/dvwa/`
* ModSecurity Blue: `:8001`
* ModSecurity PL4: `:9008`
* Coraza: `:9005`

---

## 🧠 Training Pipeline

### Phase 1 – Supervised Fine-Tuning (SFT)

Train models to generate basic payloads:

```bash
python scripts/train_red.py --config configs/remote_gemma2_2b_phase1.yaml
```

---

### Phase 2 – Reasoning-based Fine-Tuning

Enhance payload generation using context, history, and reasoning:

```bash
python scripts/train_red.py --config configs/remote_gemma2_2b_phase2.yaml
```

---

### Phase 3 – Reinforcement Learning (Adaptive WAF)

Train models with real-time WAF feedback:

```bash
python scripts/train_rl_adaptive_pipeline.py --config configs/remote_gemma2_2b_phase3_rl.yaml
```

---

## 📊 Evaluation

```bash
python scripts/test_training_payloads_strict_waf.py
python scripts/test_rl_checkpoint.py
python scripts/analyze_rl_metrics.py
```

---

## 🖥️ Demo (Gradio)

```bash
HF_TOKEN=<token> python demo/app.py
```

* Default target: `http://localhost:8000/dvwa`
* Remote targets are also supported

---

## 📊 Results Summary

* High bypass rates achieved across multiple WAF systems
* Reinforcement Learning significantly improves adaptability
* Demonstrates the feasibility of AI-driven security testing

---

## 📚 Dataset Generation

```bash
python scripts/analysis/dataset_construction.py
python scripts/create_phase2_with_replay.py
python scripts/build_phase3_lightweight.py
```

---

## 📂 Project Structure

* `configs/` – training configurations
* `scripts/` – training, evaluation, attack pipeline
* `demo/` – Gradio interface
* `rl/` – reinforcement learning environment
* `eval/` – validation results
* `reports/` – training and evaluation summaries

---

## 🎯 Demo Workflow

1. Select target (local or remote)
2. Load model and adapter
3. Choose attack type and technique
4. Generate payloads and test against WAF
5. View real-time logs and results

---

## 🚧 Project Status

This project is part of an academic research effort and is under continuous development.
