# Module 1: Consistent Media Generation on Serverless GPUs (Homework 1)

**Cohort:** DataTalks.Club — *Production AI Agents for Generative Media* (2026)

## Creative Idea

> "Architect-designed home step by step construction. The idea is to show to people how a house is constructed. My dream is to have my own architect-designed home, that's why I'm always curious to expand my knowledge about it."

For Module 1, I generated the architectural visual of a modern 3-story designer home, tested deterministic reproducibility across runs, and explored a multi-stage construction progression in the notebook's Practice section.

## Setup & Run Details

- **Model:** Sana (`Efficient-Large-Model/Sana_1600M_1024px_diffusers`)
- **Execution Mode:** Nebius Serverless AI Endpoint, called from local laptop (`first_image_local.ipynb`)
- **GPU & Rate:** `L40S_AMD` at `$0.81 / hour` (`$0.000225 / s`)
- **Reproducibility Check (Step 4):** 3 consecutive runs with identical prompt, parameters, and `seed=7` produced **byte-identical PNGs** (identical SHA-256 hashes).

## Measured Timings & Cost Analysis

- **Endpoint created (`created_at`):** `2026-11-30T19:39:06Z`
- **Endpoint running (`running_at`):** `2026-11-30T19:42:19Z`
- **Startup time (`t_start`):** `193 s`
- **Readiness wait (`t_ready`):** `0 s` *(model finished loading prior to running Step 2)*
- **Generation time (`t_gen`, median of 3 runs):** `2.4 s`

### Calculations

- **Per-second GPU rate (`rate`):** `$0.81 / 3600 = $0.000225 / s`
- **Marginal compute cost per asset (`c = rate × t_gen`):** `$0.000540`
- **Fixed run cost (`F = rate × (t_start + t_ready)`):** `$0.043425`
- **Projected cost per asset at `N = 1000` (`F / 1000 + c`):** `$0.000583`

### Per-Call API Comparison & Breakeven

- **Per-call API compared:** `<API_SERVICE_NAME>`, `$<API_PRICE>` per image ([pricing link](<PRICING_URL>))
- **Self-host breakeven (`N = ceil(F / (p - c))`):** `<BREAKEVEN_N>` assets

## Files in this Folder

- `first_image_local.ipynb` — Executed notebook (Endpoint calls, reproducibility tests, Practice stages) + `first-image.png` — First generated architectural house image + `share-card.png` — 3-panel progress card shared for Learning in Public
