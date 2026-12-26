<p align="center">
  <a href="https://gmes.dev">
    <img src="https://raw.githubusercontent.com/gmes-org/.github/main/profile/banner.png" alt="GMES: An open verification standard for AI agent memory." width="100%">
  </a>
</p>

<p align="center">
  <a href="https://gmes.dev">Website</a> ·
  <a href="https://gmes.dev/draft/">Draft v1.0</a> ·
  <a href="https://github.com/gmes-org/gmes">Spec &amp; Runner</a> ·
  <a href="https://gmes.dev/llms.txt">llms.txt</a> ·
  <a href="https://tacticoai.com/en/news/joint-research-pilot-agent-memory-evaluation">Joint Research Pilot</a> ·
  <a href="https://github.com/aetna000/recall-relay">Recall Relay</a> ·
  <a href="mailto:contact@gmes.dev">Contact</a>
</p>

---

The **General Memory Evaluation Standard (GMES)** ([gmes.dev](https://gmes.dev)) is a proposed open, architecture-agnostic black-box verification protocol and minimal reference runner ([`gmes-org/gmes`](https://github.com/gmes-org/gmes), Apache-2.0) for comparing AI agent memory systems. It defines uniform evaluation contracts, strict resource ceilings, full lifecycle cost accounting, and sealed blind multi-lab grading without privileging any single memory architecture.

### Evaluation Tracks

| Track | Canonical Title | Resource & Interaction Contract |
| :--- | :--- | :--- |
| `Track 1A` | **Passive Turn Ranking** | `<= 10` canonical turn IDs, `<= 16,000` UTF-8 bytes, `0` reader tools |
| `Track 1B` | **Passive Native Context** | Engine-assembled excerpts, graphs, summaries, or skills; `<= 16,000` UTF-8 bytes; `0` reader tools |
| `Track 2` | **Bounded Active Memory** | `<= 6` turns, `<= 12` tool calls, `<= 24,000` cumulative raw UTF-8 bytes |

### Core Standard Principles

- **Audited Stdlib Microkernel (`<= 2,000` LOC):** Core verification runner written in pure Python 3.10+ standard library code with zero third-party runtime dependencies, keeping language-agnostic `adapters/` and optional `plugins/` cleanly outside the kernel ceiling.
- **Physical Two-Stage Causal Isolation:** Per-case isolated JSONL subprocess execution delivers ingestion turns without question text, query dates, or gold labels before opening the query stage.
- **Full Lifecycle Cost & Hardware Calibration:** Every run receipt discloses end-to-end ingest plus query token and USD cost, total latency (`ingest + search`), and a deterministic stdlib SQLite FTS5 `calibration_anchor_ms` measured on the submission host.
- **Confirmatory Holdouts & Abstention Accounting:** Confirmatory comparisons require `N >= 200` unseen holdout cases after multi-lab prior-exposure union exclusion, explicit `_abs` abstention cases, and complete 10-bucket Intent-to-Treat (ITT) dispositions with zero silent drops.
- **Sealed Blind Cross-Grading & Exact Statistics:** Independent labs publish SHA-256 verdict pre-commitments prior to unsealing per-item permutations, with paired reporting via exact two-sided McNemar `p`-values and Holm-adjusted equivalence tiers.

### Open Co-Design Status

The GMES `v1.0` working draft specification and pure-stdlib reference runner are publicly available in [`gmes-org/gmes`](https://github.com/gmes-org/gmes) and documented at [gmes.dev](https://gmes.dev) for open multi-lab review. Practical lessons from the December 2026 [joint memory research pilot](https://tacticoai.com/en/news/joint-research-pilot-agent-memory-evaluation) between Tactico, AtMem, and Cognitum inform this proposal; participation in the pilot does not imply endorsement, co-signatory status, or formal ratification by any participating lab prior to explicit multi-lab sign-off.

Independent memory research labs, benchmark maintainers, and academic groups interested in co-designing the specification or contributing open adapters are invited to open an issue in [`gmes-org/gmes`](https://github.com/gmes-org/gmes) or reach out at [contact@gmes.dev](mailto:contact@gmes.dev).
