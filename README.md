# LiVO Evolution · Intelligence, refined.

**A local, evidence-gated optimization layer for AI agents.**

A cheaper answer is only useful if it is correct. LiVO makes three agent execution strategies observable under the same synthetic task, model and limits, so an optimization can earn its place instead of being assumed to work.

**Version:** v0.4.0 traced research candidate. This is not a production general-purpose agent or a guarantee of savings.

![Actual local Evidence Lab, historical 162-run evaluation](evidence/local-dashboard-162-run-historical.png)

## What is different

- **Baseline (A):** conventional model-guided agent; same bounded tool interface.
- **Optimized (B):** fixed compact skill guidance, exact read-reference reuse and guard logic.
- **Adaptive (C):** admits optimization from paired evidence, uses bounded routes and guards, and can disable harmful optimization within the original budget. The separate compiler experiment evaluates finite, validated recipes rather than arbitrary program synthesis.
- **Evidence Lab:** a local, read-only dashboard and machine-readable reports.
- **Sentry Agent Tracing:** opt-in manual agent, model, tool, route and guard spans. The validator verdict and model-reported token totals are independent of whether execution merely finished.

## Real results: one matched case, not a universal saving

![Historical verified live matched trace comparison](evidence/matched-log-comparison.png)

For the Qwen3-4B synthetic log fixture, the baseline consumed 5,581 tokens in 24.211 s; fixed guidance consumed 4,032 tokens in 17.683 s. Both produced byte-identical correct outputs: 27.75% fewer reported tokens and 26.96% lower elapsed time in this specific match. Adaptive reported 1,859 tokens in 12.566 s but missed the terminal newline and failed strict validation. The low-token failure is not a win.

A separate evaluation on three difficult tasks, each mode repeated with three seeds:

| Local model | Baseline | Optimized | Adaptive |
|---|---:|---:|---:|
| Qwen3-4B-Instruct-2507 Q4_K_M | 0/9 | 0/9 | 0/9 |
| Qwen3-8B Q4_K_M | 6/9 | 3/9 | 6/9 |

These 54 local runs are separate from the 9-run Sentry pilot and the 162-run historical dashboard pictured above. The strongest lesson from the harder tasks was that correctness is the bottleneck: arithmetic was difficult, log formatting caused strict failures and configuration edits sometimes missed requirements. On 8B, calibration for a different model was inapplicable so Adaptive used Baseline on all nine runs. Do not treat this as proof of successful fallbacks.

Raw synthetic data, evaluation scripts, model hashes, manifests and analytical output are included in [evidence](evidence/README.md). The original source, benchmarks and grading logic are byte-identical to the v0.4.0 candidate.

## Quick start for judges

Linux x86_64, Python 3.10+; a separately installed local llama.cpp server and a compatible GGUF model. No hosted model API account required; hardware and electricity are not free. Model binaries and dependencies are downloaded independently.

```bash
cd source
sha256sum -c SHA256SUMS.txt
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m unittest discover -v
python resilience_benchmark.py --selfcheck
python professional_benchmark.py --selfcheck
```

Start llama.cpp using the commands in the [Linux judge guide](docs/LINUX-JUDGE-GUIDE.md), then run:

```bash
python resilience_benchmark.py --track fresh --limit 6 --output runs/judge-fresh6
python -m livo dashboard --output runs/judge-fresh6
```

Open http://127.0.0.1:8765/ . The included local benchmark files can also be opened in the dashboard without model inference.

## Sentry and privacy

![Actual Sentry route waterfall, private identifiers redacted](evidence/sentry-trace-redacted.png)

Sentry helps separate slow model calls from cheap tool actions and exposes guard failures and optimization decisions. For a reproducible opt-in live run, see [Sentry setup](docs/SENTRY-SETUP.md) and [architecture](docs/ARCHITECTURE.md). The SDK does not receive raw task content, model responses, tool arguments, raw paths, or normal exception payloads in this restricted synthetic benchmark. Do not use private real-world inputs without a separate security review.

## Reproduction and release status

- [Linux judge installation and fixture reproduction](docs/LINUX-JUDGE-GUIDE.md).
- [Architecture and measured/experimental boundaries](docs/ARCHITECTURE.md).
- [Sentry manual setup and verification](docs/SENTRY-SETUP.md).
- [Benchmark evidence and caveats](evidence/README.md).
- [Third-party notices](THIRD_PARTY_NOTICES.md).
- [MIT license](LICENSE) for the first-party software; third-party notices remain applicable.

This research candidate is the version used for the verified historical Sentry pilot. The December 25 experimental engineering is documented separately in [research results](research/DEC25_RESULTS.md). It has not met the independent acceptance targets. Do not pool results from different models or versions.

The first-party LiVO software and associated documentation are released under MIT. External dependencies, model weights and third-party assets are subject to their respective licenses; no model weights are included. Sentry and other trademarks are not licensed by this repository.
