# Welthus Research

Formal verification, 1-bit SIMD vector retrieval, number-theory sieves, and deterministic execution checks for frontier AI systems.

Website: [welthus.com](https://welthus.com) | Contact: `research@welthus.com`

## Public Repositories

| Repository | Focus | Verified Benchmark |
|---|---|---|
| [`welthus-mcp`](https://github.com/welthusai/welthus-mcp) | Zero-dependency MCP server and `SKILL.md` for coding agents | `< 4 ms` deterministic Python AST, math oracle, SSRF, and secret checks (`7/7` pytest green) |
| [`welthus-erdos-sieves`](https://github.com/welthusai/welthus-erdos-sieves) | C11 L1/L2-blocked hyperbola & Eratosthenes sieves | Erdos `#945` `N = 50,000,000` (`F = 13`, `witness_n = 16475963`) in `0.080 s`; `pi(10^6) = 78,498` in `0.0013 s` |
| [`welthus-vault`](https://github.com/welthusai/welthus-vault) | Zero-dependency C11 `1-Bit RaBitQ` SIMD vector retrieval | `SIFT1M` `99.07%` Recall@10 in `22.89 MiB` (`34.3x` smaller vs FAISS HNSW); `100M` vectors in `1.81 GB` RSS (`48.0x` compression) |
| [`welthus-minif2f-lean4`](https://github.com/welthusai/welthus-minif2f-lean4) | Machine-checked `0-sorry` Lean 4 formal proofs | `1,228` verified `.lean` proofs (`215/488 = 44.06%` `MiniF2F` coverage) with 1-command verifier |
| [`welthus-deepmind-conjectures`](https://github.com/welthusai/welthus-deepmind-conjectures) | Machine-checked `0-sorry` Lean 4 proofs & C11 sieves for `google-deepmind/formal-conjectures` | `66` verified theorems across `28` modules (`lake --wfail` + `leanchecker`, `0` skipped); `100.00%` (`2,191/2,191` `.lean` files) audited; C11 sieves up to `5 × 10^7` |
| [`welthus-harness`](https://github.com/welthusai/welthus-harness) | Deterministic execution & verification harness | `LiveCodeBench` `v6` shard `60.57%` (`+11.25 pp` Hard, `p=0.0289`) & `63.43%` cascade (`p=0.0015`); `HumanEval+` `92.68%` (`+1.83 pp`) |
| [`welthus-shield`](https://github.com/welthusai/welthus-shield) | Sub-millisecond Python AST, SSRF & secret guard | `< 1 ms` deterministic payload verification with SHA-256 receipts |
| [`welthus-verifier-8b`](https://github.com/welthusai/welthus-verifier-8b) | LoRA verifier adapter on `Qwen/Qwen3-8B` | `80.72%` held-out defect/security audit (`+13.65 pp` vs `67.07%` base; `79.88%` `HumanEval` tradeoff; `0` contamination) |

## Engineering Principles

1. **Zero-sorry, zero-slice verification:** Every theorem compiles in Lean 4 without `sorry` or custom axioms, and every code benchmark reports the exact official split evaluated.
2. **Reproducible receipts:** Every repository ships standalone verification scripts and raw JSON proof artifacts so third parties can reproduce numbers on a single machine.
3. **Coordinated disclosure:** Security findings discovered during static audits of open-source infrastructure are reported privately through maintainers' official security advisories.
