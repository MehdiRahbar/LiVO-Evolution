# LiVO Evolution · Intelligence, refined.

**A correctness-first, evidence-gated optimization layer for local AI agents.**

## Download and reproduce

**[Download the full MIT-licensed v0.4.0 source, tests, synthetic benchmarks, evidence and Linux judge guide](LiVO-Evolution-v0.4.0-MIT-source.zip)** (89 files, about 1 MB). On the file page, select Download raw file. Extract the archive before running the instructions below. All original manifest-listed source checksums match.

SHA-256: 
`be122ee91e83179a741c0fae5eed6c0c614d8b6bfc4535a8da65f6e6fb902e02`

## What LiVO does

Three strategies are compared under matched task and model conditions: baseline execution, compact guided optimization and evidence-gated adaptive routing. The research also includes a local Evidence Lab dashboard, controlled replay, bounded tools and independent strict grading. A successful transaction is not proof of correctness.

## Actual measured results

| Qwen3-4B matched log fixture | Tokens | Strict result |
|---|---:|---|
| Baseline | 5,581 | Pass |
| Optimized | 4,032 | Pass, byte-identical output |
| Adaptive | 1,859 | Fail: final newline omitted |

The matched success reduced reported tokens by 27.75% and elapsed time by 26.96%. This is a single measured example, not a benchmark-wide promise. The subsequent 54 difficult-task runs are included in the archive and include failures.

**Historical Sentry evidence (December 20, v0.4.0):** nine actual hosted agent runs, 59 model calls, 41 executed tool actions, 36,199 tokens and five strict passes. A malformed JSON operation was rejected and recovered on a genuine 19-span adaptive trace. A separate arithmetic trace returned an incorrect value. Sentry records activity, while the independent grader determines correctness. The archive contains privacy-redacted screenshots, aggregate evidence and reproduction instructions. Newer v0.5 experimental results are separate and independent acceptance remains unproven.

## Run locally

With Python 3.10+ on Linux, extract the source archive, then:

```bash
cd source
sha256sum -c SHA256SUMS.txt
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m unittest discover -v
python professional_benchmark.py --selfcheck
python resilience_benchmark.py --selfcheck
```

Install llama.cpp and a separately downloaded Qwen3-4B-Instruct-2507 GGUF using the included docs/LINUX-JUDGE-GUIDE.md. Run a local server with the documented model, context and hardware settings, then:

```bash
python resilience_benchmark.py --track fresh --limit 6 --output runs/judge-fresh6
python -m livo dashboard --output runs/judge-fresh6
```

The dashboard listens locally at http://127.0.0.1:8765/. Follow the archive's docs/SENTRY-SETUP.md for opt-in tracing. Do not include private prompts or credentials. The code itself is a research candidate, not production software or a guarantee of savings.

## License and credits

[MIT license](LICENSE) for the first-party software; [third-party notices](THIRD_PARTY_NOTICES.md) apply independently. Model weights are not redistributed. The archive contains the original source, Linux instructions, evidence and separately labelled December 25 research results.
