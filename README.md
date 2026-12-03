<h1 align="left">Hi, I'm Hatem Saadallah 👋</h1>
<h3 align="left">Machine Learning Engineer · Software Engineer</h3>

<p align="left">
  Building production ML systems at the intersection of computer vision, LLM agents, and scalable backend engineering.
  I care about models whose gains survive a held-out test and code that other people can run.
</p>

<p align="left">
  🎓&nbsp;&nbsp;MSc Artificial Intelligence student · Bocconi University<br/>
  📍&nbsp;&nbsp;Milan, Italy<br/>
  💼&nbsp;&nbsp;<a href="https://www.linkedin.com/in/hatem-r-sadallah/">LinkedIn</a><br/>
  ✉️&nbsp;&nbsp;<a href="mailto:saadallah.r.hatem@gmail.com">saadallah.r.hatem@gmail.com</a><br/>
</p>

---

### 🚀 Featured projects

<table>
  <tr>
    <td width="55%" valign="top">
      <h4>🧪 <a href="https://github.com/HatemSaadallah/hlab">hlab: a checked studio for AI research agents</a></h4>
      <p><sub>AI Research Agents · Reproducibility · Desktop Studio</sub></p>
      <p>
        A cross-platform desktop studio where coding agents (<strong>Claude Code</strong>, <strong>Codex</strong>, and <strong>AGY</strong>) plan and run AI research studies, and every result is checked before it counts. Studies run as approved dependency graphs with mechanical gates, run fingerprinting, anti-cherry-picking checks, and an independent read-only checker agent.
      </p>
      <p>
        <strong>Built for real compute:</strong> runs locally, over SSH, on Slurm clusters (with per-target VPNs and job-limit queuing), or on Hugging Face Jobs with spending caps — and exports verified claims directly to LaTeX macros and reproducibility archives.
      </p>
      <p>
        <em>Rust · Tauri 2 · Svelte 5 · TypeScript · MCP · Slurm · Hugging Face · Linux / macOS / Windows</em>
      </p>
      <p>
        <a href="https://github.com/HatemSaadallah/hlab">📦 Repo</a> &nbsp;·&nbsp;
        <a href="https://github.com/HatemSaadallah/hlab/releases">⬇️ Releases</a>
      </p>
    </td>
    <td width="45%" valign="top">
      <a href="https://github.com/HatemSaadallah/hlab">
        <img src="https://raw.githubusercontent.com/HatemSaadallah/hlab/main/docs/images/workflow.png" alt="hlab: workflow graph, live substep, and project chat" />
      </a>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="55%" valign="top">
      <h4>👁️ <a href="https://github.com/HatemSaadallah/aemon">aemon: a strategy-investigation agent</a></h4>
      <p><sub>LLM Agents · Agentic Fine-tuning · Evaluation</sub></p>
      <p>
        Teaches a <strong>3B open model</strong> (Tiny Aya Global) to investigate a strategy question the way a careful analyst would: frame the decision, state rival explanations, weigh quoted evidence for and against each, look for what would prove the favourite wrong, propose a test, and revise when new evidence arrives. Twelve guarded tools and a stage controller enforce the procedure: a quote that is not word for word in its source is refused, and every run replays step by step.
      </p>
      <p>
        <strong>Result:</strong> <strong>+0.83</strong> blind quality over the best-prompted base model on a frozen test run once (0–3 scale, 95% CI 0.69 to 0.97), and <strong>+0.52</strong> on a second frozen test of 12 unseen companies. The final system finishes <strong>46 of 48</strong> investigations against the base model's 4, in 39 tool calls against 242. Distilled from Command A+: only teacher runs that replayed exactly became training data.
      </p>
      <p>
        <em>AgentTune (LoRA) · AuditKIT · PEFT / TRL · llama.cpp · FastAPI · React · Hugging Face · SLURM</em>
      </p>
      <p>
        <a href="https://github.com/HatemSaadallah/aemon">📦 Repo</a> &nbsp;·&nbsp;
        <a href="https://huggingface.co/spaces/HatemSaadallah/aemon">🖥️ Live demo</a> &nbsp;·&nbsp;
        <a href="https://huggingface.co/two-eyed-ravens/aemon">🤗 Model</a> &nbsp;·&nbsp;
        <a href="https://huggingface.co/datasets/two-eyed-ravens/aemon">🗂️ Dataset</a> &nbsp;·&nbsp;
        <a href="https://huggingface.co/blog/HatemSaadallah/aemon">📝 Article</a> &nbsp;·&nbsp;
        <a href="https://github.com/HatemSaadallah/aemon/blob/main/docs/PAPER.pdf">📄 Paper (PDF)</a>
      </p>
    </td>
    <td width="45%" valign="top">
      <a href="https://github.com/HatemSaadallah/aemon">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/HatemSaadallah/aemon/main/docs/figures/quality-dark.png" />
          <img src="https://raw.githubusercontent.com/HatemSaadallah/aemon/main/docs/figures/quality-light.png" alt="Final test, four companies never seen in training: blind quality 1.48 fine-tuned against 0.65 for the base model" />
        </picture>
      </a>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="55%" valign="top">
      <h4>🖼️ <a href="https://github.com/HatemSaadallah/feedback-augmented-rtdetr">Feedback-Augmented RT-DETR</a></h4>
      <p><sub>Computer Vision · Real-time Detection · Transformers</sub></p>
      <p>
        A novel <strong>decoder-to-encoder feedback module</strong> for real-time object detection.
        Demonstrates the structural insight that an unconstrained learnable gate can be silently zeroed by the optimizer — and fixes it with a one-line reparameterization (a <em>floor</em> on the gate) and a P2/P3-only level mask.
      </p>
      <p>
        <strong>Result:</strong> +0.99 AP<sub>S</sub> causal contribution on COCO val2017 (33.26 → 34.25), where the v1 baseline of the same mechanism contributed 0.00.
      </p>
      <p>
        <em>PyTorch · CUDA · SLURM · A100 HPC · LaTeX</em>
      </p>
      <p>
        <a href="https://github.com/HatemSaadallah/feedback-augmented-rtdetr">📦 Repo</a> &nbsp;·&nbsp;
        <a href="https://github.com/HatemSaadallah/feedback-augmented-rtdetr/blob/main/report/main.pdf">📄 Report (PDF)</a> &nbsp;·&nbsp;
        <a href="https://github.com/HatemSaadallah/feedback-augmented-rtdetr/blob/main/presentation/feedback_augmented_rtdetr.pdf">🎤 Slides</a>
      </p>
    </td>
    <td width="45%" valign="top">
      <a href="https://github.com/HatemSaadallah/feedback-augmented-rtdetr">
        <img src="https://raw.githubusercontent.com/HatemSaadallah/feedback-augmented-rtdetr/main/report/figures/ablation_bars.png" alt="v2 same-checkpoint ablation: Δ AP_S = +0.99" />
      </a>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="55%" valign="top">
      <h4>🔤 <a href="https://github.com/HatemSaadallah/structured-irab-reasoning">I'rāb-Guided Arabic Diacritization</a></h4>
      <p><sub>NLP · Multi-task Learning · Low-resource Languages</sub></p>
      <p>
        An <strong>explainable</strong> Arabic NLP system. Unlike pure neural diacritizers, every predicted diacritic comes with a <em>grammatical justification</em> — the i'rāb head doubles as auxiliary training signal (regularizing the encoder) and as an interpretability layer (exposing the model's syntactic reasoning).
      </p>
      <p>
        Three task heads on a shared character-level transformer encoder: <strong>tashkīl</strong> (15-way diacritic classifier), <strong>i'rāb</strong> (11-way grammatical-role classifier), and <strong>error tagger</strong> (BIO over orthographic + grammatical errors). Trained jointly on Tashkeela (~75M words), QAC, I3rab Treebank, and synthetic perturbations with per-sample loss masking.
      </p>
      <p>
        <em>PyTorch Lightning · Transformers · LoRA / QLoRA · SentencePiece · Streamlit · HuggingFace</em>
      </p>
      <p>
        <a href="https://github.com/HatemSaadallah/structured-irab-reasoning">📦 Repo</a>
      </p>
    </td>
    <td width="45%" valign="top">
      <table align="center">
        <tr><td align="center" colspan="2"><sub>Input → Output</sub></td></tr>
        <tr>
          <td align="center" dir="rtl"><h3>ذهب الولدُ</h3></td>
          <td align="center"><sub>(plain text)</sub></td>
        </tr>
        <tr>
          <td align="center"><strong>↓</strong></td>
          <td align="center"></td>
        </tr>
        <tr>
          <td align="center" dir="rtl"><h3>ذَهَبَ الْوَلَدُ</h3></td>
          <td align="center"><sub>+ diacritics</sub></td>
        </tr>
        <tr>
          <td align="center"><strong>↓</strong></td>
          <td align="center"></td>
        </tr>
        <tr>
          <td align="center" dir="rtl"><sub>ذَهَبَ <em>(verb, past)</em><br/>الْوَلَدُ <em>(fāʿil, marfūʿ)</em></sub></td>
          <td align="center"><sub>+ i'rāb</sub></td>
        </tr>
      </table>
    </td>
  </tr>
</table>

---

### 🛠️ Tech stack

**Machine Learning & AI**

<p align="left">
  <a href="https://pytorch.org/" target="_blank"><img src="https://img.shields.io/badge/PyTorch-1c1917?style=for-the-badge&logo=pytorch&logoColor=EE4C2C" alt="PyTorch" /></a>
  <a href="https://scikit-learn.org/" target="_blank"><img src="https://img.shields.io/badge/scikit--learn-1c1917?style=for-the-badge&logo=scikitlearn&logoColor=F7931E" alt="scikit-learn" /></a>
  <a href="https://numpy.org/" target="_blank"><img src="https://img.shields.io/badge/NumPy-1c1917?style=for-the-badge&logo=numpy&logoColor=4DABCF" alt="NumPy" /></a>
  <a href="https://huggingface.co/" target="_blank"><img src="https://img.shields.io/badge/Hugging%20Face-1c1917?style=for-the-badge&logo=huggingface&logoColor=FFD21E" alt="Hugging Face" /></a>
  <a href="https://onnx.ai/" target="_blank"><img src="https://img.shields.io/badge/ONNX-1c1917?style=for-the-badge&logo=onnx&logoColor=FFFFFF" alt="ONNX" /></a>
</p>

**Languages**

<p align="left">
  <a href="https://www.python.org/" target="_blank"><img src="https://img.shields.io/badge/Python-1c1917?style=for-the-badge&logo=python&logoColor=3776AB" alt="Python" /></a>
  <a href="https://www.rust-lang.org/" target="_blank"><img src="https://img.shields.io/badge/Rust-1c1917?style=for-the-badge&logo=rust&logoColor=DEA584" alt="Rust" /></a>
  <a href="https://www.typescriptlang.org/" target="_blank"><img src="https://img.shields.io/badge/TypeScript-1c1917?style=for-the-badge&logo=typescript&logoColor=3178C6" alt="TypeScript" /></a>
  <a href="https://isocpp.org/" target="_blank"><img src="https://img.shields.io/badge/C%2B%2B-1c1917?style=for-the-badge&logo=cplusplus&logoColor=00599C" alt="C++" /></a>
</p>

**Backend & Infrastructure**

<p align="left">
  <a href="https://nestjs.com/" target="_blank"><img src="https://img.shields.io/badge/NestJS-1c1917?style=for-the-badge&logo=nestjs&logoColor=E0234E" alt="NestJS" /></a>
  <a href="https://www.postgresql.org/" target="_blank"><img src="https://img.shields.io/badge/PostgreSQL-1c1917?style=for-the-badge&logo=postgresql&logoColor=4169E1" alt="PostgreSQL" /></a>
  <a href="https://www.docker.com/" target="_blank"><img src="https://img.shields.io/badge/Docker-1c1917?style=for-the-badge&logo=docker&logoColor=2496ED" alt="Docker" /></a>
  <a href="https://aws.amazon.com/" target="_blank"><img src="https://img.shields.io/badge/AWS-1c1917?style=for-the-badge&logo=icloud&logoColor=FF9900" alt="AWS" /></a>
  <a href="https://www.kernel.org/" target="_blank"><img src="https://img.shields.io/badge/Linux-1c1917?style=for-the-badge&logo=linux&logoColor=FCC624" alt="Linux" /></a>
</p>

**Desktop & Frontend**

<p align="left">
  <a href="https://tauri.app/" target="_blank"><img src="https://img.shields.io/badge/Tauri-1c1917?style=for-the-badge&logo=tauri&logoColor=24C8DB" alt="Tauri" /></a>
  <a href="https://svelte.dev/" target="_blank"><img src="https://img.shields.io/badge/Svelte-1c1917?style=for-the-badge&logo=svelte&logoColor=FF3E00" alt="Svelte" /></a>
  <a href="https://react.dev/" target="_blank"><img src="https://img.shields.io/badge/React-1c1917?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" /></a>
</p>

---

### 🎯 What I'm working on

- 🧪 **Checked AI research workflows** — building [hlab](https://github.com/HatemSaadallah/hlab), a cross-platform Rust/Tauri studio where coding agents plan, run, and verify ML studies with mechanical gates, run fingerprints, and traceable claims.
- 🕵️ **LLM agents and agentic fine-tuning** — distilling an investigative procedure into small open models, guarded tool use, and blind LLM-judge evaluation (see [aemon](https://github.com/HatemSaadallah/aemon) above).
- 🔬 **Computer vision research** — transformer detectors, small-object detection, attention-based refinement (see [RT-DETR](https://github.com/HatemSaadallah/feedback-augmented-rtdetr) above).
- 🛠️ **ML systems engineering** — bridging research code and production: reproducible training pipelines, ablation harnesses, ONNX export, GPU profiling.

---

### 📊 GitHub activity

<p align="left">
  <a href="https://github.com/HatemSaadallah">
    <img src="https://github-readme-streak-stats.herokuapp.com/?user=HatemSaadallah&stroke=ffffff&background=1c1917&ring=0891b2&fire=0891b2&currStreakNum=ffffff&currStreakLabel=0891b2&sideNums=ffffff&sideLabels=ffffff&dates=ffffff&hide_border=true" alt="HatemSaadallah's GitHub streak" />
  </a>
</p>

---

### 🤝 Connect

<p align="left">
  <a href="https://github.com/HatemSaadallah" target="_blank"><img src="https://img.shields.io/badge/GitHub-HatemSaadallah-1c1917?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
  <a href="https://www.linkedin.com/in/hatem-r-sadallah/" target="_blank"><img src="https://img.shields.io/badge/LinkedIn-Hatem%20Saadallah-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:saadallah.r.hatem@gmail.com"><img src="https://img.shields.io/badge/Email-saadallah.r.hatem%40gmail.com-0891B2?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

<sub>Open to collaborations on applied ML, computer vision, and ML systems work. Drop me an email.</sub>
