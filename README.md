# confessami.it — Father Glitch

> **Experimental project (AS IS)** · 100% client-side AI confessional running **entirely on your local PC** inside your browser via [WebLLM](https://webllm.mlc.ai) & WebGPU.  
> **Maximum privacy:** no backend, no database, no analytics — your sins never leave your browser. All you need is a little patience while the model loads, and hopefully a sense of humour.

---

## Philosophy & Privacy

- **100% Local Execution:** Every token is generated directly on your own GPU inside the browser using WebGPU. Nothing is sent to any remote API or server.
- **Zero Data Storage:** There is no backend, no database, and no tracking. Closing or resetting the chat wipes the conversation completely.
- **Single-File Architecture:** The entire application lives in a single static [`index.html`](index.html) with zero build steps, so anyone can inspect the full codebase directly.

---

## Features

- **Off-Main-Thread Inference (Web Worker):** Runs WebLLM inside an ES-module Web Worker (`CreateWebWorkerMLCEngine`) with automatic fallback to main-thread `CreateMLCEngine`, keeping the UI responsive at 60fps while loading and generating.
- **Responsive Chat UX:** Instant send receipts, progressive animated thinking states during prompt prefill, live token-by-token streaming with a blinking caret, and an integrated **Stop** button (`engine.interruptGenerate()`).
- **Bilingual (IT / EN):** Instant language switch in the header (persisted in `localStorage`, auto-detected on first visit).
- **One-Time Model Download & Cache:** Visual progress bar with self-deprecating loading quips; once downloaded (~2.2 GB), the model stays cached locally in your browser.
- **Zero-Blocker Fallback Mode:** On browsers without WebGPU (or if model initialization fails), Father Glitch seamlessly falls back to 30 pre-written absolutions and randomized penances per language so the chat always works.
- **Info & Privacy Modal:** Built-in disclaimer summarizing the experimental AS IS status, local-only privacy guarantees, and a direct link to this repository.

---

## Model & Prompting

Persona: **Father Glitch**, a burnt-out, deeply flawed digital confessor with dry wit, self-deprecation, and absurdly specific penances.

- **Primary Model:** `Hermes-3-Llama-3.2-3B-q4f16_1-MLC` (~2.2 GB, 4K context, 4-bit `q4f16_1` quantization).
- **Shader Compatibility:** If the GPU adapter does not expose `shader-f16`, the app checks for `Hermes-3-Llama-3.2-3B-q4f32_1-MLC` (~2.9 GB) in the WebLLM registry; otherwise it gracefully switches to backup mode.
- **Stateless Prompting:** Each turn sends `[...BASE_MESSAGES, { role: "user", content }]` (system rules + 2 few-shot examples in IT or EN) to keep the 4K context clean and the persona consistent.
- **Generation Parameters:** `temperature: 0.8`, `top_p: 0.9`, `max_tokens: 150`, `frequency_penalty: 0.4`.
- **Automatic Language / Gibberish Guard:** If a reply drifts into the wrong language or produces malformed words, it performs a single silent in-place rewrite.

---

## Running Locally

No build tools or dependencies required — serve the repository root with any static HTTP server:

```bash
python3 -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000) in a WebGPU-capable browser (Chrome or Edge).

> **Note:** WebGPU requires a secure context (**HTTPS**). `localhost` is treated as secure by browsers for local development.

---

## Deployment

Deploy the repository root as a static site with **no build command**:

- **GitHub Pages:** Settings → Pages → Deploy from branch `main` / `/ (root)`.
- **Cloudflare Pages / Netlify:** Build command: *(none)*, publish directory: `.` (repo root).

HTTPS is provided automatically by all three platforms.

---

## Project Structure

```text
.
├── index.html     # Complete single-file web application
├── README.md      # Project documentation
└── .gitignore     # Standard Git ignore rules
```

---

## Known Limitations

- **Browser Support:** WebGPU currently works best in recent versions of **Chrome** and **Edge**. Browsers without WebGPU automatically use the local fallback mode.
- **First Load Time:** The initial model download is ~2.2 GB (cached in browser storage afterwards). Clearing site data/cache will require downloading it again.
- **Hardware Dependent:** Prefill and token generation speed depend on your local GPU.

---

## Disclaimer (AS IS)

This is an **experimental project provided "AS IS"**, without warranty of any kind. It is meant strictly for entertainment and humour — Father Glitch is not a priest, therapist, or reliable source of advice.
