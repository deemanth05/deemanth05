<div align="center">

<!-- HEADER BANNER -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,36,24,14&height=170&section=header&text=Deemanth%20%7C%20AI%20Systems%20Engineer&fontSize=38&fontAlignY=38&desc=Autonomous%20LAM%20Agents%20%7C%20MCP%20Meshes%20%7C%20High-Throughput%20Serving%20%7C%20Production%20Systems&descAlignY=62&descSize=15&fontColor=ffffff" width="100%" alt="Header Banner" />

<!-- QUICK BADGES / CONNECT -->
<p align="center">
  <a href="https://github.com/deemanth05">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
  </a>
  <a href="https://www.linkedin.com/in/deemanth-gowda-ab365b270" target="_blank">
    <img src="https://custom-icon-badges.demolab.com/badge/LinkedIn-0A66C2?logo=linkedin-white&logoColor=fff&style=for-the-badge" alt="LinkedIn" />
  </a>
  <a href="https://huggingface.co/deemanth5" target="_blank">
    <img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="Hugging Face" />
  </a>
  <a href="https://x.com/deemanth05" target="_blank">
    <img src="https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white" alt="X" />
  </a>
  <a href="mailto:deemanthgowda5@gmail.com">
    <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
</p>

</div>

### Hi, I'm Deemanth 👋

I build AI agents and the infrastructure that serves them. I also ship software for everyday tasks, from managing campus meals to staying focused with [Stride](https://play.google.com/store/apps/details?id=com.aspire.stride).

## AI systems

**[AetherMesh](https://github.com/deemanth05/AetherMesh)** coordinates agents across SQL, GitOps, and sandbox tools using MCP. PydanticAI validates outputs, and LangGraph lets workflows pause for human approval and resume from checkpoints.

**[RadixGate](https://github.com/deemanth05/RadixGate)** serves DeepSeek-R1 with SGLang. RadixAttention reuses cached prefixes across conversation turns, while separate streams carry reasoning tokens and final answers.

**[Agent X (Atom)](https://github.com/deemanth05/X)** writes and runs Python to control desktop apps and browsers. It reads Windows and macOS accessibility trees and checks generated code before it runs.

**[Chaturya](https://github.com/deemanth05/Chaturya)** answers questions about campus documents using local models. It verifies citations against the original text and tests generated Python in isolated Docker containers.

**[E-santhe](https://github.com/deemanth05/hello)** takes grocery orders by phone in Kannada (ಕನ್ನಡ) and English. Callers can interrupt the agent mid-sentence. It uses Gemini 2.5 Live and Twilio, with a local voice pipeline as a fallback.

**[Paper-to-Structured-Data](https://github.com/deemanth05/handwriting_to_text)** extracts records from handwritten Indian ledgers (*khatas*) and medical prescriptions. It compares three readings and checks each ledger total against quantity × price.

<details>
<summary>Benchmarks and implementation details</summary>

- **AetherMesh** achieved 99%+ schema compliance with validation and retries. Local FastMCP dispatch took under 50 ms. Pruning state between subgraphs cut context tokens by 35%. PostgreSQL and Redis store checkpoints.
- **RadixGate** recorded a 70%+ prefix cache hit rate in multi-turn conversations and 2.5× faster time to first token on warm prefixes. It uses continuous batching, consistent hashing, and server-sent events.
- **Agent X** uses five layers of safeguards, including AST validation, workspace restrictions, image prompt-injection checks, and human approval gates. It supports Playwright CDP, Google Workspace OAuth, and Telegram control.
- **Chaturya** combines BM25 and Qdrant with local Nomic embeddings and LM Studio. A two-worker queue handles jobs, with up to three attempts to fix failing Python tests. Admins, faculty, and students have separate permissions.
- **E-santhe** reported under 500 ms end-to-end voice latency and under 90 MB RAM with lazy loading. It converts between 8 kHz μ-law and 16/24 kHz PCM. Faster-Whisper, Ollama, and Piper TTS handle offline speech processing.
- **Paper-to-Structured-Data** uses OpenCV CLAHE, Gemini, Qwen-VL, and OCR. Rows pass when `abs(qty × price - total) ≤ 0.05`. Evaluation tracks character error rate, exact match, and expected calibration error against human-verified records.

</details>

## Apps in production

**[Stride](https://play.google.com/store/apps/details?id=com.aspire.stride)** is an Android habit tracker with active paid subscribers. Users earn XP across five life attributes, build streaks, join squads, and block distracting apps during focus sessions.

**Campus Mess Management** runs daily dining operations at **four campus messes**. Staff and students use desktop, mobile, and web apps to track meals, manage billing, and receive menus and credit balances over WhatsApp.

- **Saniya Parlor** syncs online bookings with staff calendars to prevent double-booking and keeps client treatment histories.
- **Akshata Boutique** tracks measurements, inventory, work assignments, and delivery dates through each tailoring stage.
- **Organization websites** give regional businesses a fast, mobile-friendly way to share services and contact details.

<details>
<summary>App architecture and tools</summary>

**Stride** uses Flutter, offline storage in Isar, Firestore sync, and RevenueCat subscriptions. Android’s AccessibilityService powers focus blocking. Features include typing challenges for alarms, squad leaderboards, Ready Player Me avatars, and monthly analytics.

**Campus Mess Management** includes an offline-capable desktop console, separate staff and student permissions, token verification, live headcounts, waste tracking, and automated WhatsApp Business notifications.

I also work with PyTorch, CUDA, vLLM, CrewAI, FastAPI, Pydantic, and uv. I use AI coding tools while owning the architecture, database design, security, and native integrations.

<a href="https://skillicons.dev">
  <img src="https://skillicons.dev/icons?i=python,flutter,dart,ts,js,fastapi,react,nextjs,postgres,docker,git,linux&theme=dark" alt="Languages and Tooling" />
  </a>

</details>

<p align="center">
  <a href="https://github.com/deemanth05?tab=repositories">
    <img src="https://img.shields.io/badge/Explore%20All%20Repositories-181717?style=for-the-badge&logo=github&logoColor=white" alt="Explore All Repositories" />
  </a>
</p>

---

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/deemanth05/deemanth05/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/deemanth05/deemanth05/output/github-contribution-grid-snake.svg" />
    <img alt="GitHub Contribution Grid Snake" src="https://raw.githubusercontent.com/deemanth05/deemanth05/output/github-contribution-grid-snake-dark.svg" width="100%" />
  </picture>
</div>

---

<!-- FOOTER WAVE -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,36,24,14&height=110&section=footer" width="100%" alt="Footer Wave" />
</p>
