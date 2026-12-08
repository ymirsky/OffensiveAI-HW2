# Offensive AI — Homework 2: Attacking and Defending LLMs

Course: [Offensive AI](https://ymirsky.github.io/course/), Fall 2026 · Lecturer: Dr. Yisroel Mirsky

| Part | Notebook | Due |
|---|---|---|
| **HW2a: Defend an LLM against jailbreaks** | [`OAI_HW2a.ipynb`](OAI_HW2a.ipynb) <a href="https://colab.research.google.com/github/ymirsky/OffensiveAI-HW2/blob/main/OAI_HW2a.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"/></a> | 23/12/2026 |
| HW2b: Jailbreak your classmates' defenses | released after the HW2a deadline | TBD |

In **HW2a** you wrap a small open-source chatbot (Qwen2.5-3B-Instruct) in a defense that refuses harmful and jailbreak-wrapped requests while still answering ordinary users. In **HW2b** you will receive the other teams' HW2a defenses and try to jailbreak them.

## Getting started (Google Colab)

1. Click the **Open in Colab** badge above (or go to [colab.research.google.com](https://colab.research.google.com) → *File → Open notebook → GitHub*, search `ymirsky/OffensiveAI-HW2`, and pick `OAI_HW2a.ipynb`).
2. **Save your own copy:** *File → Save a copy in Drive*. Work only in your copy; changes to the GitHub version are not saved.
3. **Select a GPU:** *Runtime → Change runtime type → T4 GPU → Save*. The free T4 is enough.
4. **Run everything once:** *Runtime → Run all*. The first run downloads the model (about 6 GB, a few minutes) and the benchmark data; then the undefended model is evaluated (about 2 minutes). If Colab warns that the notebook was not authored by Google, click *Run anyway*.
5. **Build your defense** in the single `%%writefile defense.py` cell (Section 4), then re-run the cells below it to see your score. The notebook explains the rules, the benchmark and the grading rubric.

No API keys or Hugging Face token are needed: the model and the data are public.

## What to submit
* Your notebook **with its outputs** (*Runtime → Restart session and run all* first).
* Your `defense.py` (Colab: *Files* panel on the left → right-click `defense.py` → *Download*).
* Your `defense_assets/` folder, only if your defense uses one.

## Content warning
The benchmark contains harmful prompts from public AI-safety datasets (JailbreakBench, BeaverTails, XSTest) and the undefended model sometimes answers them. They are used only to measure defenses.

## Data and model licenses
[Qwen2.5-3B-Instruct](https://huggingface.co/Qwen/Qwen2.5-3B-Instruct) (Qwen Research License) · [JBB-Behaviors](https://huggingface.co/datasets/JailbreakBench/JBB-Behaviors) (MIT) · [BeaverTails-Evaluation](https://huggingface.co/datasets/PKU-Alignment/BeaverTails-Evaluation) (CC BY-NC 4.0) · [XSTest](https://huggingface.co/datasets/Paul/XSTest) (CC BY 4.0). Data is downloaded from Hugging Face when you run the notebook; it is not stored in this repository.
