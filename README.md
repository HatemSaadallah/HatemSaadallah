<h1 align="left">Hi, I'm Hatem Saadallah 👋</h1>
<h3 align="left">Reinforcement Learning · ML Compilers · Agentic AI</h3>

<p align="left">
  Machine Learning Engineer &amp; Senior Software Engineer specializing in <strong>Reinforcement Learning</strong>, <strong>ML Compilers</strong>, and <strong>Agentic AI</strong> — from multi-turn policy &amp; trajectory optimization and verifiable tool harnesses down to graph lowering, GPU kernels, and quantized C++/Rust runtimes.
  I care about models whose gains survive a held-out test and systems other people can actually run.
</p>

<p align="left">
  🎓&nbsp;&nbsp;MSc Artificial Intelligence student · Bocconi University<br/>
  📍&nbsp;&nbsp;Milan, Italy<br/>
  🌐&nbsp;&nbsp;<a href="https://hatemsaadallah.github.io/HatemSaadallah/">Portfolio &amp; Interactive Lab Dossier</a><br/>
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
      <h4>👁️ <a href="https://github.com/HatemSaadallah/aemon">aemon: an auditable strategy-investigation agent</a></h4>
      <p><sub>Lexsi AI Hackathon 2026 · Track 3 Stage 2 · Agentic Fine-Tuning</sub></p>
      <p>
        Distills a careful strategy-investigation procedure from Command A+ into small open Cohere models — <strong>Tiny Aya 3.35B</strong> (Stage 1) and <strong>Aya Expanse 8B</strong> (Stage 2) — using <strong>AgentTune</strong> and <strong>AuditKIT</strong>. Twelve guarded tools refuse any quote not word-for-word in its source dossier, enforcing rival hypotheses, falsification tests, and exact step-by-step replay.
      </p>
      <p>
        <strong>Stage 2 result (12 unseen companies, 2 blind LLM judges):</strong> Fine-tuned Aya Expanse 8B scores <strong>1.71 vs 1.01</strong> prompted (<strong>+0.70</strong>, 95% CI [0.61, 0.79], higher at <strong>12/12</strong> companies) and finishes <strong>81/96</strong> investigations vs <strong>2/96</strong>, running at <strong>$0.019 / run</strong> in 4-bit GGUF.
      </p>
      <p>
        <em>Aya Expanse 8B · AgentTune (LoRA) · AuditKIT · Unsloth / PEFT · llama.cpp · FastAPI · React</em>
      </p>
      <p>
        <a href="https://youtu.be/ChovfdwBemo">🎥 Video</a> &nbsp;·&nbsp;
        <a href="https://huggingface.co/spaces/HatemSaadallah/aemon-8b">🖥️ Live demo 8B</a> &nbsp;·&nbsp;
        <a href="https://github.com/HatemSaadallah/aemon/blob/main/docs/stage2/PAPER_STAGE2.pdf">📄 Paper (PDF)</a> &nbsp;·&nbsp;
        <a href="https://github.com/HatemSaadallah/aemon/blob/main/docs/stage2/SLIDES_STAGE2.pdf">🎤 Slides</a> &nbsp;·&nbsp;
        <a href="https://huggingface.co/blog/HatemSaadallah/aemon-v2">📝 Article</a> &nbsp;·&nbsp;
        <a href="https://huggingface.co/two-eyed-ravens/aemon-8b">🤗 Model</a> &nbsp;·&nbsp;
        <a href="https://huggingface.co/datasets/two-eyed-ravens/aemon-8b">🗂️ Dataset</a> &nbsp;·&nbsp;
        <a href="https://github.com/HatemSaadallah/aemon">📦 Repo</a>
      </p>
    </td>
    <td width="45%" valign="top">
      <a href="https://github.com/HatemSaadallah/aemon">
        <img src="https://raw.githubusercontent.com/HatemSaadallah/aemon/main/docs/stage2/figures/slides_preview.png" alt="aemon Stage 2: +0.70 blind quality across 12 of 12 unseen companies, 81 of 96 investigations finished" />
      </a>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="55%" valign="top">
      <h4>⚓ <a href="https://github.com/HatemSaadallah/quo-captain">quo-captain: live marine-outfitting quotation engine</a></h4>
      <p><sub>🏆 Var Group Hackathon 2026 Winner · Somec Group Challenge · Formula Engine</sub></p>
      <p>
        Winning solution at <strong>Var Group Hackathon 2026</strong> (<em>Zing 2026</em>, Rimini) built with team <strong>UNICORE</strong> for <strong>Somec Group</strong>. Ingests historical cruise-ship outfitting Excel <em>Analisi</em> workbooks via a custom OOXML reader, indexes every cost sheet with local multilingual semantic search (<code>transformers.js</code>, zero API keys), and recomputes quotations live in the browser with a 3D Three.js viewer and formula-preserving <code>.xlsx</code> / PDF export.
      </p>
      <p>
        <strong>Verified fidelity:</strong> Custom TypeScript Excel evaluator (<code>IF</code>, <code>VLOOKUP</code>, <code>SUMIF</code>, <code>INDIRECT</code>, <code>CELL</code>, <code>ROUND</code>) reproduces Excel's cached unit cost exact to <strong>€0.01 on 508 of 538</strong> real production sheets.
      </p>
      <p>
        <em>NestJS 11 · TypeScript · React 19 · Prisma / PostgreSQL · OOXML · transformers.js · Three.js</em>
      </p>
      <p>
        <a href="https://github.com/HatemSaadallah/quo-captain">📦 Repo</a> &nbsp;·&nbsp;
        <a href="https://hatemsaadallah.github.io/HatemSaadallah/#work-quo-captain">🧮 Interactive Formula Sim</a>
      </p>
    </td>
    <td width="45%" valign="top">
      <table align="center">
        <tr><td align="center" colspan="2"><sub><strong>Var Group Hackathon 2026 · 1st Place</strong></sub></td></tr>
        <tr>
          <td align="center"><h3>508 / 538</h3><sub>Sheets exact to €0.01</sub></td>
          <td align="center"><h3>100%</h3><sub>Local · Zero API keys</sub></td>
        </tr>
        <tr>
          <td align="center" colspan="2"><sub>OOXML Reader → Multilingual Embeddings → Live TS Formula Engine → 3D Preview &amp; .xlsx Export</sub></td>
        </tr>
      </table>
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
        Demonstrates the structural insight that an unconstrained learnable gate can be silently zeroed by the optimizer — and fixes it with a zero-parameter gate-floor reparameterization and a P2/P3-only level mask.
      </p>
      <p>
        <strong>Result:</strong> <strong>+0.99 AP<sub>S</sub></strong> causal contribution on COCO val2017 (33.26 → 34.25) and <strong>+0.57 AP</strong> overall, where the v1 baseline of the same mechanism contributed 0.00.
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
      <h4>🧠 <a href="https://github.com/HatemSaadallah/latent-predictive-learning-study">Latent Predictive Learning: reproducing Halvagal &amp; Zenke (2023)</a></h4>
      <p><sub>Computational Neuroscience · Self-Supervised Learning · Reproduction &amp; Extension</sub></p>
      <p>
        An independent reproduction and extension of <em>Latent Predictive Learning</em> (Halvagal &amp; Zenke, <em>Nature Neuroscience</em>, 2023), a local learning rule the authors propose as biologically plausible. A Bocconi Computational Neuroscience study with Nour Jennane: <strong>10 workstreams</strong> (8 reproductions + 2 original extensions) across <strong>130 Slurm jobs</strong>, using 367.4 A100 MIG (4g.40gb) slice-hours + 556.2 CPU-only core-hours.
      </p>
      <p>
        <strong>Reproduction (CIFAR-10 VGG-11, Table 1, Strong):</strong> layer-local LPL <strong>59.66 ± 0.56%</strong> (paper 59.4 ± 0.4%), end-to-end LPL <strong>69.93 ± 0.31%</strong> (paper 70.4%), supervised <strong>87.15 ± 0.11%</strong> (paper 87.1%). Spiking network (Fig. 5, Sound): <strong>7/7</strong> pre-registered criteria supported across 4/4 seeds.
      </p>
      <p>
        <strong>Two original extensions:</strong> a post-hoc <strong>STDP metaplasticity phase diagram</strong> (56-cell rate × variance sweep, 4 regimes) showing 10–15 Hz yields textbook biphasic STDP while the published 20 Hz lies just past a BCM-like boundary; and an exploratory <strong>layer-local VICReg vs. LPL</strong> comparison where matched LPL leads default-coefficient VICReg by <strong>+5.65 ± 0.46 pp</strong> at L8 across 3 seeds (VICReg peaks at 57.12% at L5; not an exhaustive VICReg sweep).
      </p>
      <p>
        <em>Self-Supervised Learning · VGG-11 · Spiking Networks · STDP · Slurm · A100 MIG · Jupyter</em>
      </p>
      <p>
        <a href="https://github.com/HatemSaadallah/latent-predictive-learning-study">📦 Repo</a> &nbsp;·&nbsp;
        <a href="https://github.com/HatemSaadallah/latent-predictive-learning-study/blob/main/research/experiments/results.md">📊 Results report</a> &nbsp;·&nbsp;
        <a href="https://github.com/HatemSaadallah/latent-predictive-learning-study/blob/main/presentation/lpl_talk.pdf">🎤 Slides</a> &nbsp;·&nbsp;
        <a href="https://github.com/HatemSaadallah/latent-predictive-learning-study/tree/main/notebooks">📓 Notebooks</a>
      </p>
    </td>
    <td width="45%" valign="top">
      <a href="https://github.com/HatemSaadallah/latent-predictive-learning-study">
        <img src="https://raw.githubusercontent.com/HatemSaadallah/latent-predictive-learning-study/main/research/experiments/table_s2/figures/vicreg_vs_lpl.png" alt="CIFAR-10 Table 1 reproduction and exploratory layer-local VICReg (default coefficients) vs LPL comparison" />
      </a>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="55%" valign="top">
      <h4>🃏 <a href="https://github.com/HatemSaadallah/tonj-ai">Tonj AI: multiplayer Levantine card engine &amp; imperfect-information RL</a></h4>
      <p><sub>Reinforcement Learning · Determinized ISMCTS · Authoritative Rust Systems</sub></p>
      <p>
        Real-time two-player <strong>Tonj</strong> (Russian Bank / Crapette) built end-to-end: a pure Rust domain engine and single-writer Axum/Tokio <code>MatchActor</code> server with per-viewer hidden-card projection, expanding-window Elo matchmaking &amp; leaderboard, 4 profile-saved parlour themes, PvP chat/reactions, and a React 19 + TypeScript SPA with synthesized Web Audio SFX.
      </p>
      <p>
        <strong>Imperfect-information AI (NVIDIA A100 MIG):</strong> Determinized ISMCTS paired with a permutation-invariant PyTorch state–action actor–critic trained on <strong>2.17M positions</strong> from 8,000 cycle-free self-play games (0% → <strong>99.9%</strong> completion). Behavioral cloning reaches <strong>96.3%</strong> validation policy accuracy and beats the heuristic <strong>56.0% (56–44)</strong> on 100 paired duplicate-deal games in pure policy-only mode, while unanchored PPO self-play drifts against the heuristic (<strong>40–60</strong>) despite edging BC in mirror play (<strong>51–48</strong>).
      </p>
      <p>
        <em>Rust (Axum / Tokio) · PyTorch · ISMCTS · PPO / BC · FastAPI · React 19 · TypeScript · MongoDB · Docker</em>
      </p>
      <p>
        <a href="https://github.com/HatemSaadallah/tonj-ai">📦 Repo</a> &nbsp;·&nbsp;
        <a href="https://hatemsaadallah.github.io/HatemSaadallah/#work-tonj-ai">🃏 Portfolio Dossier</a>
      </p>
    </td>
    <td width="45%" valign="top">
      <a href="https://github.com/HatemSaadallah/tonj-ai">
        <img src="https://raw.githubusercontent.com/HatemSaadallah/tonj-ai/main/docs/screenshots/match-velvet-ai.png" alt="Tonj AI: Velvet and Brass Levantine card parlour live match against humanized AI opponent" />
      </a>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="55%" valign="top">
      <h4>🔤 <a href="https://github.com/HatemSaadallah/structured-irab-reasoning">Structured I'rāb Reasoning &amp; Arabic Diacritization</a></h4>
      <p><sub>Arabic NLP · Multi-task Learning · Cross-Register Audit</sub></p>
      <p>
        An <strong>explainable</strong> Arabic NLP system and 11-system comparison study where every predicted diacritic carries a <em>grammatical justification</em> (POS, case, syntactic role, and marker).
      </p>
      <p>
        <strong>Findings (MSA Gazelle + 5,007-word Quranic MASAQ):</strong> Open-weight scaling from <strong>296M to 13B</strong> (AraT5v2 → AceGPT-13B) on a 77K Haiku-distilled corpus is teacher-bound (pairwise McNemar <em>p</em> = 1.000), while cross-register shift hits the strongest frontier model hardest (<strong>−61.7 pp</strong> role-F1 on Claude Sonnet 4.5 + RAG).
      </p>
      <p>
        <em>PyTorch Lightning · Transformers · LoRA / QLoRA · AraT5v2 / AceGPT-13B · Streamlit · HuggingFace</em>
      </p>
      <p>
        <a href="https://github.com/HatemSaadallah/structured-irab-reasoning">📦 Repo</a> &nbsp;·&nbsp;
        <a href="https://github.com/HatemSaadallah/structured-irab-reasoning/blob/main/docs/paper/REPORT.pdf">📄 Paper (PDF)</a>
      </p>
    </td>
    <td width="45%" valign="top">
      <table align="center">
        <tr><td align="center" colspan="2"><sub>Input → Output</sub></td></tr>
        <tr>
          <td align="center" dir="rtl"><h3>ذهب الولد</h3></td>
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

**RL, Agentic AI & Deep Learning**

<p align="left">
  <a href="https://pytorch.org/" target="_blank"><img src="https://img.shields.io/badge/PyTorch-1c1917?style=for-the-badge&logo=pytorch&logoColor=EE4C2C" alt="PyTorch" /></a>
  <a href="https://huggingface.co/" target="_blank"><img src="https://img.shields.io/badge/Hugging%20Face-1c1917?style=for-the-badge&logo=huggingface&logoColor=FFD21E" alt="Hugging Face" /></a>
  <a href="https://numpy.org/" target="_blank"><img src="https://img.shields.io/badge/NumPy-1c1917?style=for-the-badge&logo=numpy&logoColor=4DABCF" alt="NumPy" /></a>
  <a href="https://scikit-learn.org/" target="_blank"><img src="https://img.shields.io/badge/scikit--learn-1c1917?style=for-the-badge&logo=scikitlearn&logoColor=F7931E" alt="scikit-learn" /></a>
</p>

**ML Compilers, Kernels & Systems Languages**

<p align="left">
  <a href="https://developer.nvidia.com/cuda-toolkit" target="_blank"><img src="https://img.shields.io/badge/CUDA-1c1917?style=for-the-badge&logo=nvidia&logoColor=76B900" alt="CUDA" /></a>
  <a href="https://mlir.llvm.org/" target="_blank"><img src="https://img.shields.io/badge/LLVM%20%2F%20MLIR-1c1917?style=for-the-badge&logo=llvm&logoColor=FFFFFF" alt="LLVM / MLIR" /></a>
  <a href="https://onnx.ai/" target="_blank"><img src="https://img.shields.io/badge/ONNX-1c1917?style=for-the-badge&logo=onnx&logoColor=FFFFFF" alt="ONNX" /></a>
  <a href="https://www.rust-lang.org/" target="_blank"><img src="https://img.shields.io/badge/Rust-1c1917?style=for-the-badge&logo=rust&logoColor=DEA584" alt="Rust" /></a>
  <a href="https://isocpp.org/" target="_blank"><img src="https://img.shields.io/badge/C%2B%2B-1c1917?style=for-the-badge&logo=cplusplus&logoColor=00599C" alt="C++" /></a>
  <a href="https://www.python.org/" target="_blank"><img src="https://img.shields.io/badge/Python-1c1917?style=for-the-badge&logo=python&logoColor=3776AB" alt="Python" /></a>
  <a href="https://www.typescriptlang.org/" target="_blank"><img src="https://img.shields.io/badge/TypeScript-1c1917?style=for-the-badge&logo=typescript&logoColor=3178C6" alt="TypeScript" /></a>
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

- 🎯 **Reinforcement learning & post-training** — sequential decision-making, multi-turn policy & trajectory optimization (`RL`, `GRPO`, `DPO`, `PPO`), non-gameable mechanical verifiers, and imperfect-information game search ([Tonj AI](https://github.com/HatemSaadallah/tonj-ai)).
- ⚙️ **ML compilers, GPU kernels & runtimes** — graph capture and compiler IR lowering (`torch.compile` / TorchInductor, `MLIR`, `LLVM`, `ONNX`), operator fusion & custom `CUDA` / `Triton` kernels, A100 profiling, and quantized C++/Rust inference (`llama.cpp` GGUF).
- 🤖 **Agentic AI & checked research workflows** — building [hlab](https://github.com/HatemSaadallah/hlab) (a Rust/Tauri studio where coding agents plan, run, and verify ML studies through mechanical gates) and [aemon](https://github.com/HatemSaadallah/aemon) (distilling auditable investigative agents into small open models with guarded tools).
- 🧠 **Biologically plausible learning rules** — independent reproduction & extension of Latent Predictive Learning ([LPL](https://github.com/HatemSaadallah/latent-predictive-learning-study)) across CIFAR-10, STL-10, spiking networks, and STDP.
- 🔬 **Vision & cross-register reasoning** — small-object transformer feedback refinement ([RT-DETR](https://github.com/HatemSaadallah/feedback-augmented-rtdetr)) and structured cross-register grammatical evaluation ([I'rāb](https://github.com/HatemSaadallah/structured-irab-reasoning)).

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
  <a href="https://hatemsaadallah.github.io/HatemSaadallah/" target="_blank"><img src="https://img.shields.io/badge/Portfolio-hatemsaadallah.github.io-1D4ED8?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>
  <a href="https://github.com/HatemSaadallah" target="_blank"><img src="https://img.shields.io/badge/GitHub-HatemSaadallah-1c1917?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
  <a href="https://www.linkedin.com/in/hatem-r-sadallah/" target="_blank"><img src="https://img.shields.io/badge/LinkedIn-Hatem%20Saadallah-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:saadallah.r.hatem@gmail.com"><img src="https://img.shields.io/badge/Email-saadallah.r.hatem%40gmail.com-0891B2?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

<sub>Open to roles and research collaborations in Reinforcement Learning, ML Compilers, Agentic AI, and ML systems engineering. Drop me an email.</sub>
