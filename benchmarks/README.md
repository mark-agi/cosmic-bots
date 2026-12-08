# Reproducible Benchmarks — Cosmic Bots v0.1.215

Every chart, table, and claim in the root README is backed by raw per-task JSON logs inside [`benchmarks/results/`](./results/).

## One-Command Verification

```bash
python3 benchmarks/summarize_results.py
```

This script verifies:
1. **Strict Zero-Overlap Integrity**: confirms `heldout_final_v4` (36 tasks) and `heldout_reserve_v2` (36 tasks) share **0 tasks** (`72` unique tasks total in [`splits.json`](./splits.json)).
2. **Row-Level Score Consistency**: recomputes every pass rate directly from individual task `passed` booleans and matches against `overall` and `by_track` headers.
3. **Coding Ablation Progression**: verifies each architectural generation (`61.11% → 75.00% → 83.33% → 91.67% → 94.44%`).
4. **Millisecond Voice Arena**: reports 20-turn multilingual latency percentiles (`P50 / P95`), routing accuracy (`20/20`), spoken reasoning (`3/3`), and dual-hub failover status (`100% HTTP 200`).
5. **Active Long-Term Memory Recall v2**: reports 24-scenario accuracy across 6 tracks (`58.3% → 79.2% → 100.0%`) and sub-2ms retrieval latency (`P50 1.41ms`, `P95 1.54ms`).

## Coding Evaluation Protocol

- **Benchmarks Combined**:
  - **BigCodeBench-Hard** (real-world multi-library Python engineering tasks)
  - **Aider Polyglot** (JavaScript, Python, and Rust multi-file / strict-compiler exercises)
  - **HumanEval+** (adversarial edge-case test suites)
- **Strict Isolation**: Every task executes in a freshly created temporary workspace and is graded solely by the official hidden unit-test suite (strict `PASS / FAIL`, zero manual overrides).
- **Controlled Same-Model Comparison**: Both **Cosmic Bots v0.1.215** and **OpenAI Codex CLI** were evaluated on the exact same base model and reasoning tier (`GPT-6.2-Sol Ultra`), isolating the pure `+16.66%` (`heldout_final_v4`) / `+8.33%` (72-task combined) architectural lift from Cosmic's self-evolving engine.
- **Privacy & Hygiene**: All host paths, local temp directories, and session identifiers have been scrubbed from the published JSONs while keeping 100% of task IDs, pass/fail outcomes, durations, tool call counts, and grade-log tails intact.
