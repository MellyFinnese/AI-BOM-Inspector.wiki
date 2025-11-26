Home
# AI-BOM Inspector Wiki

AI-BOM Inspector is a **local-first AI stack analyzer** that builds an AI-BOM (models + dependencies) and flags supply-chain hygiene problems across multiple languages. It can parse dependency manifests, ingest SBOMs, and export reports in multiple formats.  
It uses **explainable heuristics** by default, and can optionally be extended with your own LLM-based “AI summary” step.

## Quick start

1) Install (dev/editable):
```bash
pip install -e .[dev]


CI/repro installs:

pip install -r requirements.txt


(Optional) add model metadata (example models.json):

[
  {"id": "gpt2", "source": "huggingface", "license": "mit", "last_updated": "2024-01-01"},
  {"id": "custom-embedder", "source": "private"}
]


Run:

aibom scan --models-file models.json --format html --output report.html

Core commands

aibom scan — analyze manifests and/or an SBOM

aibom diff — compare two runs to see drift

aibom weights — inspect model weights (safetensors) for basic anomalies

See: CLI Reference.


### **Getting Started**
```md
# Getting Started

## What inputs can it analyze?
AI-BOM Inspector can:
- Parse dependency manifests (Python, JS, Go, Java)
- Ingest an existing SBOM (`--sbom-file`)
- Add model metadata from a JSON file or explicit Hugging Face IDs (`--model-id`)

## Typical workflows

### 1) Auto-detect and scan what’s in the repo
```bash
aibom scan --format json

2) Include model metadata
aibom scan --models-file examples/models.sample.json --format markdown --output report.md

3) Enrich with CVEs (optional)
aibom scan --with-cves --format json

4) Offline mode (no calls to OSV/HF)
aibom scan --offline --format markdown

5) SBOM in → merged report out
aibom scan --sbom-file path/to/cyclonedx.json --format html --output merged-report.html


### **CLI Reference**
```md
# CLI Reference

## aibom scan

Common options:
- `--format {json,markdown,html,cyclonedx,spdx}`  Output format
- `--output <file>`                              Write report to file (html/md/json)
- `--manifest <path>`                            Include specific manifest file(s)
- `--sbom-file <path>`                           Import an existing SBOM
- `--sbom-output <file>`                         Write CycloneDX output
- `--models-file <path>`                         Load model metadata from JSON
- `--model-id <id>`                              Add model(s) inline (repeatable)
- `--with-cves`                                  Enable CVE enrichment (OSV)
- `--offline`                                    Disable network lookups
- `--require-input`                              Fail fast if no manifests/SBOM found
- `--fail-on-score <N>`                          Exit non-zero if health score < N

OSV configuration:
- `--osv-url` / `OSV_API_URL`
- `--osv-timeout` / `OSV_API_TIMEOUT`

Risk tuning (health score model):
- `--risk-max-score <N>`
- `--risk-penalty-high <N>`
- `--risk-penalty-medium <N>`
- `--risk-penalty-low <N>`
(Plus governance/CVE penalties as supported by your build.)

## aibom diff
Compare two JSON reports:
```bash
aibom diff aibom-report-old.json aibom-report-new.json

aibom weights

Inspect model weights (safetensors):

aibom weights my_model.safetensors --json


Note: weights checks are heuristic and should be treated as a triage signal, not proof of compromise.


### **Heuristics & Risk Scoring**
```md
# Heuristics & Risk Scoring

AI-BOM Inspector uses lightweight checks to flag common AI supply-chain risks.

## Signals
- `MISSING_PIN` (High): dependency not pinned (`==` / `~=`)
- `LOOSE_PIN` (Medium): ranged pin (`>=`, `<=`, etc.)
- `UNSTABLE_VERSION` (Medium): pre-1.0 versions
- `KNOWN_VULN` / `CVE` (High): vulnerable versions (built-in + optional OSV)
- `LICENSE_RISK` (Medium): copyleft/reciprocal license detected (model)
- `UNKNOWN_LICENSE` (High): missing license metadata
- `STALE_MODEL` (Medium): model metadata older than ~9 months
- `UNVERIFIED_SOURCE` (Medium): non-standard model source
- `MODEL_ADVISORY` (High): model flagged by an advisory feed

## Health score
Reports include:
- `stack_risk_score` (0–100): **higher is healthier**
- `risk_breakdown`: counts of key issues

This is a “health score” model: start from a max score, subtract penalties.  
In CI, `--fail-on-score 70` means “fail if health < 70/100”.

## Tuning
Use `--risk-max-score` and `--risk-penalty-*` to calibrate what “red” means for your org.

CI/CD (example workflow)
# CI/CD

## The two common patterns

### Pattern A: Fail builds on score
Run the scanner in CI and gate merges:
```bash
aibom scan --with-cves --format json --fail-on-score 70

Pattern B: Generate an HTML report artifact
aibom scan --format html --output aibom-report.html

Suggested rollout policy

Week 1: run in “report-only” mode (no failing)

Week 2: fail on score < 60

Week 3+: tighten to 70–80 once the team has pinned deps + cleaned licenses

Offline-friendly CI

If your CI must not access the internet:

aibom scan --offline --require-input --format json --fail-on-score 70


### **FAQ / Troubleshooting**
```md
# FAQ / Troubleshooting

## "It didn’t find anything"
Use:
- `--require-input` to fail fast if no manifests/SBOM were detected
- `--manifest <path>` to force include specific files

## "OSV lookups are slow / timing out"
- Use `--osv-timeout` (or `OSV_API_TIMEOUT`)
- Or run `--offline` if you only want heuristic checks

## "Is this a full ‘AI’ scanner?"
By default it’s **rule-based + explainable**. The “AI summary” is intentionally a stub you can replace with your own LLM integration to fit your environment and privacy requirements.
