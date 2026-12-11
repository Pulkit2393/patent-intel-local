# Patent Intelligence Ecosystem — Stage 2 Production Repository

Offline-first, stdlib-first patent intelligence on a single reusable local
core. Five suites share one canonical document memory (passages + normalized
bibliographic data). Legal conclusions are never inherited across cases and
every automated assessment is **PROVISIONAL/UNVERIFIED** pending human legal
review. Zero external network/API calls.

## Repository layout

```text
SCOPE_MANIFEST.md / STANDING_RULES.md / STAGE_2_RELEASE_BRIEF.md   control docs (read-only)
README.md · MORNING_EXECUTIVE_BRIEF.md · ACCESS_LOG.md            handover docs
pyproject.toml · .env.example · .gitignore
docs/ARCHITECTURE.md · docs/PRIVACY_AND_GOVERNANCE.md
src/patent_intel/        core/ (+charting, xlsx_reader) · suites/{invalidity,landscape,fto,patentability,tech_insights} · cli.py
tests/                   unittest suite (core + all 5 suites, incl. Stage 2B)
data/doc_memory/         canonical doc_memory.sqlite (1,137,836 passages / 11,771 documents / 11,989 biblio + FTS5) + build_manifest.json
data/raw_preserved/      byte-identical raw corpus mirror + RAW_PRESERVATION_MANIFEST.sha256
workspaces/invalidity/   9 cases (Stage 1 baseline + live reruns) · 6 validation reports · BENCHMARK_SCORECARD.md
workspaces/landscape/    Smart Hub (100 docs, workbook) · EV Energy outputs
workspaces/fto/          templates + synthetic-fixture run (strict LOCAL_ONLY)
workspaces/patentability/ templates + fixture run
workspaces/tech_insights/ cross-corpus report + rollup tables
scripts/health_check.py  one-command full-system self-test
legacy_archive/          superseded Stage 1/factory code (audit; not imported)
Invalidity/.git/         untouched (NO_ACCESS)
```

## Quickstart (verified commands)

No install needed — run from the workspace root with the bundled layout:

```bash
export PYTHONPATH=src

# Health check (seal + preservation + memory + workspaces + tests)
python3 scripts/health_check.py

# Canonical memory: counts / FTS search / lookup / schema (verdict-free proof)
python3 -m patent_intel core counts
python3 -m patent_intel core search '"accelerometer"' --limit 5
python3 -m patent_intel core lookup WO2019079015A1 --limit 5
python3 -m patent_intel core schema

# Suite 1 — Invalidity: chart + analyze + validate one case
python3 -m patent_intel invalidity run \
  --subject workspaces/invalidity/case_inputs/TEST_V110_US11734697_TRACK_D_TOP20/target_claims.json \
  --intake-xlsx data/raw_preserved/Invalidity/cases/TEST_V110_US11734697_TRACK_D_TOP20/00_intake/top20_track_d.xlsx \
  --out workspaces/invalidity/live_reruns/TEST_V110_US11734697_TRACK_D_TOP20
python3 -m patent_intel invalidity analyze --run-dir workspaces/invalidity/live_reruns/TEST_V110_US11734697_TRACK_D_TOP20 \
  --subject workspaces/invalidity/case_inputs/TEST_V110_US11734697_TRACK_D_TOP20/target_claims.json
python3 -m patent_intel invalidity validate --run-dir workspaces/invalidity/live_reruns/TEST_V110_US11734697_TRACK_D_TOP20 \
  --subject workspaces/invalidity/case_inputs/TEST_V110_US11734697_TRACK_D_TOP20/target_claims.json

# Suite 2 — Landscape (integrity + locators + N1–N5 + workbook)
python3 -m patent_intel landscape run \
  --patents-dir data/raw_preserved/Landscape/patents \
  --out-dir workspaces/landscape/smart_hub/out \
  --workbook workspaces/landscape/smart_hub/generated_columns.xlsx

# Suite 3 — FTO (LOCAL_ONLY enforced; synthetic fixture)
python3 -m patent_intel fto run \
  --product workspaces/fto/fixtures/synthetic_product.json \
  --claims workspaces/fto/fixtures/synthetic_claims.json \
  --out workspaces/fto/run_fixture

# Suite 4 — Patentability (fixture disclosure vs canonical memory)
python3 -m patent_intel patentability run \
  --disclosure workspaces/patentability/fixtures/fixture_disclosure.json \
  --out workspaces/patentability/run_fixture

# Suite 5 — Technology Insights (cross-corpus rollups)
python3 -m patent_intel insights run --out workspaces/tech_insights

# Stage 2B: multi-case benchmark + missed-art audit + feedback/search memory
python3 -m patent_intel invalidity benchmarks --specs workspaces/invalidity/benchmark_specs.json \
  --nearmiss data/raw_preserved/Invalidity/_factory/evals/golden/golden_nearmiss_negatives.jsonl \
  --out workspaces/invalidity/benchmark_final.json
python3 -m patent_intel core feedback add --case-id <CASE> --decision ACCEPT --reviewer <name> --element-id <elem> --passage-id <pid>
python3 -m patent_intel core search-memory add --platform PatSnap --query "<exact query>" --case-id <CASE> --hits <n>
python3 -m patent_intel core ingest --slate-dir <slate_fulltext_dir> --pdf-dir data/raw_preserved

# Tests
PYTHONPATH=src python3 -m unittest discover -s tests -v
```

Installable form (owner machine): `pip install .` provides the
`patent-intel` console script with the same subcommands
(`core|invalidity|landscape|fto|patentability|insights`). Stdlib-only core;
`openpyxl` (optional) is used only for landscape XLSX export, with CSV
fallback.

## Suites

1. **Invalidity** — §102 screen, complementary set-cover §103 leads
   (distinct families, pre-cutoff flags), adversarial verification, Pearl CSV,
   cross-corpus `SUPPLEMENTARY_LOCAL_CANDIDATE` discovery (strictly separated),
   multi-case diagnostic benchmark + exhaustive missed-art audit
   (`workspaces/invalidity/MISSED_ART_AUDIT.md`).
   Outputs: `chart.csv/md`, `sec102_candidates.csv`, `sec102_verification.md`,
   `sec103_pairs.csv/md`, `pearl_export.csv`, `bm25_supplements.csv`.
2. **Landscape** — Smart Hub 18-column fields (14 mapping fields + 4 summary),
   Appendix-A sweeps, L1–L6 locator verification, N1–N5 coherence accounting,
   calibration comparison, XLSX (Generated/Review log/Coherence/Verification
   queue) + MD export.
3. **FTO** — product-feature → independent-claim mapping under the
   all-elements rule, HIGH/MEDIUM/LOW provisional risk tiers, design-around
   counsel prompts. Strict `LOCAL_ONLY`.
4. **Patentability** — disclosure decomposition → FTS5 prior-art candidates →
   novelty gap matrix + combination (obviousness) leads.
5. **Technology Insights** — assignee/family rollups, priority/publication
   trends, CPC/IPC taxonomy, standards/SEP keyword overlay, executive tables.

## Governance highlights

- Raw bytes preserved and hash-proven (`data/raw_preserved/`); corpus DBs are
  opened read-only only. `Invalidity/.git/` is never touched.
- Document memory vs legal analysis are strictly separated; the canonical
  schema contains no verdict-like columns (enforced by tests).
- NOTLIST/contest flags never delete statutory rows and never decide
  eligibility. See `docs/PRIVACY_AND_GOVERNANCE.md`.
- Benchmarks are diagnostic; nothing is tuned to specific patent numbers.

## Known limitations (honest)

- Term/concept coverage is a retrieval heuristic, not legal proof. Near-miss
  fixtures now score 0/6 false positives (numeric-range, absence-of-feature
  and negated-evidence guards), but real-world recall is still limited:
  final mean Recall@20 = 0.2224 across 6 cases (see scorecard) — vocabulary
  gaps (rubric paraphrase vs patent language) remain the binding constraint.
- Seeded-pool pair hits remain 0/39 by construction (submitted pair partners
  absent from seeded XLSX pools); combined-universe discovery is reported
  separately in the missed-art audit.
- 61 scanned-image PDFs lack embedded text and no local OCR model was
  available (`LOCAL_INFERENCE=NOT_AVAILABLE`); Slate captures + text-layer
  PDFs were ingested instead. Biblio dates cover corpus-DB documents fully
  and XLSX-only documents partially. See `MORNING_EXECUTIVE_BRIEF.md`.
