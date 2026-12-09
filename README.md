# Hi, I'm Jitheandra Subramaniam

**Software Engineer · AI & LLM applications · Machine learning · Trading systems & quant research**
M.S. in Computer Science · St. Louis, MO · open to AI/ML engineer, Python developer and quant developer roles

I build AI and data systems end to end: retrieval (RAG), agents with tool calling, fine-tuned models, ML pipelines with tracking and serving, and the backends around them. I hold my own work to a research standard: every project has tests and CI, held-out data stays sealed, and results are published even when they're negative. Several of my trading studies end in "no edge after costs", and I explain why.

## Featured work

| Project | What it shows | Stack |
|---|---|---|
| [institutional-evidence-framework](https://github.com/Jitheandra98/institutional-evidence-framework) | **RAG + fine-tuning.** Hybrid retrieval (BM25 + dense + Chroma, reciprocal rank fusion) with cross-encoder reranking takes top-1 recall from **52% to 89%**. The same pipeline is rebuilt in LangChain and LlamaIndex for comparison. Answers must cite their sources and pass grounding checks. The API has keys, rate limits and prompt-injection screening, plus an int8-quantized embedder. A LoRA fine-tune of DistilBERT scores **macro-F1 0.93 on reworded sentences, against 0.49 for TF-IDF**. 31 tests, CI | Python, PyTorch, Hugging Face PEFT, sentence-transformers, FAISS, ChromaDB, LangChain, LlamaIndex, FastAPI |
| [strategy-research-lab](https://github.com/Jitheandra98/strategy-research-lab) | **LLM agents.** A LangGraph research agent turns an idea into a spec, rejects it if it matches an idea already tested, backtests it on development data, and judges it on a fixed bar (bootstrap CI, Deflated Sharpe, random-entry placebo). A human must approve before it can touch the sealed holdout. A multi-agent supervisor coordinates a tool-calling researcher and a critic. It sits on top of 5,668 pre-registered backtest variants, which used Numba engines. | Python, LangGraph, LangChain, Numba, pandas |
| [ml-crypto-trading-bot](https://github.com/Jitheandra98/ml-crypto-trading-bot) | **ML + MLOps.** Triple-barrier labels feed calibrated LightGBM probabilities, which feed an expected-value filter. Leakage and look-ahead tests are included. Runs are tracked in MLflow, and a model registry only promotes a model that passes a gate. Also includes a FastAPI prediction service, PSI and calibration drift checks, and Docker. 48 tests, CI | Python, LightGBM, scikit-learn, MLflow, FastAPI |
| [trading-video-intel](https://github.com/Jitheandra98/trading-video-intel) | **Multimodal pipeline.** Turns trading-education videos into testable rules using Whisper speech-to-text, OCR and chart calibration, then tests those rules on independent price data. 83 tests | Python, FastAPI, SQLite, React, TypeScript, Whisper, OpenCV |
| [djkit](https://github.com/Jitheandra98/djkit) | **MCP / tool design.** An LLM drives an autonomous DJ for Mixxx through a 17-tool MCP server. Beat timing and safety stay local. | Python, MCP, MIDI, JavaScript |
| [algotrader](https://github.com/Jitheandra98/algotrader) | **System design.** An event-driven, 7-layer multi-asset trading architecture over Redis Streams, with a risk layer that can't be bypassed. Architecture project only, never run with real money. 329 tests | Python, Redis, FastAPI |

<details>
<summary><b>More projects</b></summary>

| Project | Summary |
|---|---|
| [candle-intelligence-lab](https://github.com/Jitheandra98/candle-intelligence-lab) | Pre-registered study of whether gold candle shape, speed and sequence predict direction or range. Uses placebo controls and day-clustered statistics. 145 tests |
| [qfu-alpaca-trading-system](https://github.com/Jitheandra98/qfu-alpaca-trading-system) | FastAPI + WebSocket trading dashboard on Alpaca paper trading. The trade journal runs on PostgreSQL, and CI tests it against a real PostgreSQL 16 server. |
| [station-desk](https://github.com/Jitheandra98/station-desk) | Browser paper-trading desk: a Pine Script engine ported to Python, a paper broker with costs, and a live canvas chart. 14 tests |
| [ytaudio](https://github.com/Jitheandra98/ytaudio) | Python CLI that keeps the best audio stream without re-encoding. Resumable playlists, ffprobe verification. 211 tests |
| [macos-vision-ocr](https://github.com/Jitheandra98/macos-vision-ocr) | Fast OCR command-line tool in Swift, built on Apple's Vision framework |
| [ninjatrader-quantumflow](https://github.com/Jitheandra98/ninjatrader-quantumflow) | Quantum Flow decision engine ported from Pine Script to NinjaTrader 8 (C#) |
| [pine-indicators](https://github.com/Jitheandra98/pine-indicators) | 14 of my 290+ TradingView indicators, including systems that report results after trading costs |
| [ai-gold-trader](https://github.com/Jitheandra98/ai-gold-trader) | Early ML experiments on gold (TensorFlow/Keras, scikit-learn) |

</details>

## Skills

- **AI & LLM:** RAG (hybrid retrieval, reranking, evaluation), LangChain, LangGraph, LlamaIndex, tool and function calling, multi-agent systems, MCP, prompt-injection defenses, grounding checks
- **ML & deep learning:** PyTorch, Hugging Face (Transformers, PEFT/LoRA), scikit-learn, LightGBM, TensorFlow/Keras, calibration, leakage-safe validation
- **MLOps & backend:** MLflow, model registries, FastAPI, Docker, GitHub Actions, PostgreSQL, SQLAlchemy, SQLite, Redis, WebSockets
- **Languages:** Python, SQL, TypeScript, JavaScript, C#, Swift, Bash, Pine Script
- **Quant research:** backtesting (Numba), walk-forward and holdout testing, bootstrap confidence intervals, Deflated Sharpe, Monte Carlo, placebo controls

## How I work

- **Tests and CI on every repo.** If it isn't tested, I don't claim it.
- **Sealed holdouts and placebo controls.** A result has to beat random entries before I believe it.
- **I report what failed.** My strategy research ledger lists thousands of variants that did not beat costs.
- **I build with AI coding agents** (Claude Code, Codex) and verify their output with tests and independent re-implementations.

## Contact

[LinkedIn](https://www.linkedin.com/in/jitheandra-subramaniam-0052a416b)
