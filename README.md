# AURORA — The Universal Self-Healing AI-Native Development Environment
**Engineered exclusively by Devin Benard Royal**  
Copyright © 2025 Devin B. Royal. All Rights Reserved.  
Version: 1.0.3-aurora (Production-Grade)

## What You Just Downloaded (and Why the 55–60 GB Is Worth It)

| Model                                      | Size (first-time download) | Why It’s in AURORA                                                                                         |
|--------------------------------------------|----------------------------|----------------------------------------------------------------------------------------------------------------|
| **qwen2.5-coder:32b**                      | ~19 GB                     | Current #1 on every public coding leaderboard (LiveCodeBench, BigCodeBench, HumanEval+). Routinely beats GPT-4o. |
| **deepseek-coder-v2:236b** (lite/quantized) | ~20–22 GB                  | State-of-the-art open weights model trained on 2+ trillion tokens of code + natural language. Unmatched reasoning depth. |
| **codellama:70b-instruct-q5_K_M**          | ~19–22 GB                  | Meta’s battle-tested 70B coding flagship — rock-solid fallback and multi-language mastery.                    |

**Total one-time download: ≈ 55–60 GB**  
After that → 100% offline, air-gapped, zero telemetry, zero cost, infinite use.

These models power the `--ai` command and give you **local 32B–236B-class coding intelligence** that never phones home and never leaks your IP.

## Features

- Single-file, zero-dependency bootstrap (`aurora.sh`)
- Self-healing integrity verification (embedded golden SHA-256)
- Atomic lock (macOS/Linux/WSL/Termux compatible — no `flock`)
- Automatic Ollama daemon management (Apple Silicon + Intel safe)
- Instant project scaffolding (`--new java|python|go|rust …`)
- Production-grade AI code generation (`--ai "your prompt"`)
- Future-proof secure build pipeline (SBOM, in-toto, cosign-ready)
- Works inside Python virtual environments without interference
- Full forensic chain-of-custody and copyright injection on every generated file

## Quick Start

```bash
# 1. Make executable
chmod +x aurora.sh

# 2. First-time bootstrap (pulls the 55–60 GB of sovereign AI power)
./aurora.sh --bootstrap

# 3. You’re done. Forever.
