# Team Nemoral

> *Stanford CS194 — Senior Capstone Project, Spring 2026*


Complete Spec + Documentation / Project Function Reference/: 

https://nemoralspec-r3db1pj5v-sidsoc12s-projects.vercel.app/

---

## Team Logo

![Nemoral Logo](https://github.com/user-attachments/assets/6b1c3bde-b984-481f-a8c1-5444a8dd82bf)

---

## Theme Music

🎵 **["Harder, Better, Faster, Stronger" — Daft Punk](https://www.youtube.com/watch?v=yydNF8tuVmU)**

Training loops, hyperparameter tuning, AutoResearch — harder, better, faster, stronger, one epoch at a time.

---

CS194 PRD V1: Autonomous ML Training Agent

[CS194W Final PRD](https://github.com/StanfordCS194/spr26-Team-26/blob/main/CS194W%20Final%20PRD.pdf)

## AutoResearch System Map (PDF)

Authored by **Matthew Torre** (CS194 Spring 2026, Team 26). [file:2]

👉 [AutoResearch System Map & PROPOSE Loop (PDF)](https://github.com/StanfordCS194/spr26-Team-26/blob/main/PROPOSE.pdf)

## Project Synopsis

**AutoTrain Agent** is an end-to-end autonomous ML training agent that turns a plain-English prompt and a hard budget cap into a fully trained, saved model — with no infrastructure knowledge required.

**The problem:** Training a custom ML model today requires stitching together data wrangling, architecture decisions, cloud GPU setup, hyperparameter tuning, and cost monitoring. For students and researchers, any one of those steps can derail an entire project.

**Our solution:** A multi-agent pipeline with five components:

| Feature | What it does |
|---|---|
| **Manager Agent** | Orchestrates the entire pipeline end-to-end |
| **Data Generator** | Finds data on Hugging Face, scrapes the web, or synthetically generates a dataset from the prompt |
| **Decision Engine** | Decides whether to fine-tune (LoRA) or pre-train from scratch based on the task and budget |
| **AutoResearch Loop** | Iterates hypothesis → code edit → Tinker run → validation loss check; keeps wins, reverts losses (inspired by [Karpathy's autoresearch](https://github.com/karpathy/autoresearch)) |
| **Cost Manager** | Polls Tinker's billing API; saves `state_dict` and kills the instance the moment the budget is hit |

**June Demo Target:** A working agent that handles 3 task types (image classification, LLM fine-tuning, custom pre-training), runs fully autonomously on Tinker GPUs, and outputs saved model weights.

**Tech Stack:** Python · Tinker Distributed GPU API · Hugging Face Hub API · PyTorch · LoRA / PEFT

---

## Team Member Matrix

| Name | Photo | Role | Strengths | Gaps / Learning Areas | GitHub |
|---|---|---|---|---|---|
| Sid Potti | | Manager Agent / Orchestration | \[e.g. LLM tooling, agent frameworks\] | agent frameworks, harness engineering | [@sidsoc12](https://github.com/handle) |
| \[Member 2\] | | Data Generator | \[e.g. data pipelines, HF ecosystem\] | \[e.g. frontend\] | [@handle](https://github.com/handle) |
| Matthew Torre | ![Matthew Torre](https://github.com/user-attachments/assets/e716f785-cf35-4102-9c2f-2a6e5be477b7) | AutoResearch Loop | ML systems, PyTorch, probabilistic ML, evaluation methodology, distributed systems | Cloud billing APIs, DevOps | [@MatthewTorre](https://github.com/MatthewTorre) |
| Hayley Antczak | ![Hayley Antczak](https://github.com/hayleyantczak.png) | AutoResearch Loop | Machine Learning Systems, LLM Experimentation & Fine-Tuning, Full-Stack Engineering | Cloud Infrastructure, DevOps, Scalable Systems | [@hayleyantczak](https://github.com/HayleyAntczak) |
| \[Member 5\] | | Observability + UI | \[e.g. dashboards, full stack\] | \[e.g. ML training internals\] | [@handle](https://github.com/handle) |

### Expertise Coverage

| Area | Status | Owner |
|---|---|---|
| LLM / Agent frameworks | ✅ Strong | TBD |
| PyTorch / model training | ✅ Strong | TBD |
| Hugging Face ecosystem | ✅ Strong | TBD |
| Tinker GPU API / cloud infra | ⚠️ Learning | TBD |
| Data scraping & synthetic gen | ⚠️ Learning | TBD |
| Observability / dashboards | ⚠️ Gap | TBD |
| Cost optimization at scale | ⚠️ Gap | TBD |

---

## Communication

| Channel | Link / Info |
|---|---|
| Slack | [#team-26](https://stanford-cs194.slack.com/) (update with your channel link) |
| Team Email | [team26@stanford.edu](mailto:team26@stanford.edu) (update if different) |
| Weekly Standup | (add day/time and Zoom link) |
| GitHub Issues | [Issues](https://github.com/StanfordCS194/spr26-Team-26/issues) |
| Project Board | [GitHub Projects](https://github.com/StanfordCS194/spr26-Team-26/projects) |

---

## Useful Links

- • [Repository](https://github.com/StanfordCS194/spr26-Team-26)
- • [Product Requirements Doc (PRD)](https://github.com/StanfordCS194/spr26-Team-26/blob/main/prd.md)
- • [Hugging Face Hub API Docs](https://huggingface.co/docs/hub/api)
- • [Karpathy's autoresearch (inspiration)](https://github.com/karpathy/autoresearch)
- • [CS194 Course Page](https://web.stanford.edu/class/cs194/)

*Last updated: April 2026*