# BharatASR — independent capability execution plan

**Date:** 31 December 2026  
**Capability role:** Indic-language ASR evaluation and adaptation capability; owns language/domain benchmarking and transcript quality, not source-media acquisition rights.

**Status:** adjacent reusable technical capability, not one of the 23 primary specialist/control repositories. This document is a phase plan, not a claim that its phases are complete.

## Phases

### Phase 0 — environment, license and benchmark audit

Map current model files, inference code, dependencies, device telemetry and current test corpus; verify model/data licenses and actual runtime device.

**Exit gate:** pinned environment and evidence labels separate diagnostics from measured accuracy.

### Phase 1 — ground-truth corpus

Build rights-cleared human-transcribed and aligned corpus across Indic languages, scripts, code-switching, domains and audio quality; create speaker/recording-disjoint splits.

**Exit gate:** corpus provenance, adjudication and frozen test set are recorded; no auto-caption is treated as gold.

### Phase 2 — single-model baseline

Benchmark one multilingual model/checkpoint with consistent normalization, VAD/chunking and alignment; report WER/CER and time/quality errors by language.

**Exit gate:** confidence intervals and per-language error diagnostics are published.

### Phase 3 — routed/cascade candidates

Compare language routing, selective second-model consensus and quality-triggered human review; measure error reduction against cost and complexity.

**Exit gate:** add routing/ensemble only where held-out quality benefit is measurable.

### Phase 4 — transcript quality pipeline

Add timestamp validation, repetition/omission/hallucination diagnostics, script contamination and human correction workflows.

**Exit gate:** transcript is versioned with raw/normalized forms, PTS alignment and quality status.

### Phase 5 — hardware/resource optimization

Measure CPU/GPU/quantized routes, memory, real-time factor and concurrency with VidTrace/ShortsLM; serialize 4 GB VRAM use as necessary.

**Exit gate:** resource profiles and safe concurrency limits are measured, not inferred from checkpoint size.

### Phase 6 — reusable ASR adapter

Expose a library/CLI first, with typed input asset reference, language hints, output transcript segments and model/evaluation metadata.

**Exit gate:** golden transcript, failure, rights and artifact-reference tests pass.

### Phase 7 — optional Boss/ShortsLM integration

Integrate through VidTrace or ShortsLM adapter only after quality gates; Boss receives results as artifacts/feature refs, not unverified transcript text.

**Exit gate:** downstream consumer checks rights, transcript version and model status before use.

## Dependencies

New-Architecture Evidence/Artifact/Rights and EvaluationRun contracts; VidTrace/ShortsLM timeline schema.

## Consumers

VidTrace, ShortsLM, Youtube-Agent owner media workflows and voice/dubbing research.

## Architecture and evidence guardrails

No source acquisition permission is implied by ASR. No accuracy winner without verified references. Never assume model access/license or GPU acceleration. Keep raw and normalized transcript separate.

## Standalone release gate

A capability is independently usable only after clean install/build, deterministic sample workflow, reproducible results, rights/license review, negative/failure tests, environment/model version capture and an operator runbook. A table or architecture report alone is not runtime evidence.

## Boss integration rule

Keep this as a reusable library/CLI/worker unless a genuine cross-agent runtime need requires a wrapper. A service adapter needs a manifest, health/readiness, typed input/output, cancellation, idempotency, artifact/evidence references and passing contract tests. No capability is `BOSS_READY` until its own evaluation/release gates pass.

## First task

Build or validate the first human-verified reference corpus and run a single reproducible baseline with explicit per-language WER/CER and device telemetry.
