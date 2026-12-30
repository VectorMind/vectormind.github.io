# VectorMind

VectorMind is a technical and scientific discussion space for artificial
intelligence topics. Its content should be grounded in inspectable evidence,
explicit sources, reproducible investigations, and curated reusable knowledge.

## Evidence maturation pipeline

The repository uses an **evidence maturation pipeline**: material moves from
exploration toward reuse only when its provenance, interpretation, and quality
are made explicit.

```text
.cache/                    local collection workspace; never committed
  src/                     downloaded or captured source material
  md/                      working notes and extracted text
  data/                    raw and intermediate datasets
  results/                 machine-generated intermediate results
  reports/                 provisional generated reports
memory/                    committed episodic investigation records
knowledge_base/            committed curated, structured reusable knowledge
src/                       local CLI, automation, and report-generation code
  specification/           durable contracts that drive src behavior
plans/                     dated work packets and status indexes
```

Promotion is not a blind file move. Every boundary requires review:

1. `.cache/` collects and transforms material without making it durable.
2. `memory/` records a bounded investigation, including sources, method,
   findings, uncertainty, and unresolved questions.
3. `knowledge_base/` contains reviewed claims and structures intended for reuse.
4. Published pages are generated from approved committed content, never
   directly from `.cache/`.

See [WORKFLOW.md](WORKFLOW.md) for the operating contract and
[AGENTS.md](AGENTS.md) for assistant routing.

## Current status

The website was unpublished on 2026-12-30 and this repository is kept in reserve.
It still hosts the VectorMind organization discussions and the July 2026 research
in [`memory/`](memory/README.md). The Pages workflow no longer runs on a push.

## License

MIT. See [LICENSE](LICENSE).
