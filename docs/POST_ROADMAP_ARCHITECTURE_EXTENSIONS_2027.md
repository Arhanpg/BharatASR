# BharatASR — post-roadmap architecture extensions (2027)

**Status:** PROPOSED, append-only architecture horizon. **Current canonical final phase:** 7. Existing roadmaps and ADRs remain authoritative.

## Preservation and adoption rules

Do not renumber, delete, reorder or silently redefine an existing phase. The following additions are proposed only after the current canonical sequence and require owner approval before implementation. They are not completion evidence. Use the local `skill-packs/phase-skill-pack.v1.json` as a selection aid; generic lifecycle IDs are workflow overlays, not numeric phases. Resolve exact skill owner/version/path before use. The most restrictive approval policy wins.

## Proposed phases

### Phase 8 — Multilingual ground-truth corpus

Build licensed/consented gold corpora with speaker, locale, code-switching, noise, dialect and recording metadata plus strict splits.

**Exit evidence:** versioned design/contract where relevant, implementation or governance artifact, positive/negative tests, failure/recovery checks, exact commit and reproducible verification record.

### Phase 9 — Model routing and cascade evaluation

Compare model routing, language ID, confidence thresholds and fallbacks with per-language WER/CER and latency.

**Exit evidence:** versioned design/contract where relevant, implementation or governance artifact, positive/negative tests, failure/recovery checks, exact commit and reproducible verification record.

### Phase 10 — Transcript alignment and quality repair

Add timestamp alignment, punctuation/normalization and human correction loop with provenance.

**Exit evidence:** versioned design/contract where relevant, implementation or governance artifact, positive/negative tests, failure/recovery checks, exact commit and reproducible verification record.

### Phase 11 — Hardware-aware inference optimization

Benchmark quantization, CPU/GPU paths, memory/VRAM, throughput, batching and thermal constraints; distinguish model size from runtime footprint.

**Exit evidence:** versioned design/contract where relevant, implementation or governance artifact, positive/negative tests, failure/recovery checks, exact commit and reproducible verification record.

### Phase 12 — Monitoring and dataset drift

Track per-language quality, domain drift, unknown-language rate, confidence calibration, cost and model regressions.

**Exit evidence:** versioned design/contract where relevant, implementation or governance artifact, positive/negative tests, failure/recovery checks, exact commit and reproducible verification record.

### Phase 13 — Reusable ASR worker adapter

Provide typed local library/CLI/worker interfaces and EvaluationRun evidence for VidTrace/ShortsLM. Do not add a service unless remote execution is justified.

**Exit evidence:** versioned design/contract where relevant, implementation or governance artifact, positive/negative tests, failure/recovery checks, exact commit and reproducible verification record.

## Execution gates

For each phase, audit the latest commit and actual baseline; define scope, dependencies and acceptance tests; design before implementation; preserve domain ownership; run relevant unit, integration, contract, negative, security/rights, cancellation/recovery, performance and domain evaluations; update runbooks and rollback evidence. Mark PASS only with exact commit, toolchain, commands, results and retained artifacts. Boss readiness is a separate gate after standalone quality and contract conformance.

**No automatic deployment, publication, spend, merge or destructive data action is authorized by this proposal.** See the [ecosystem phase and skills adoption programme](https://github.com/Arhanpg/Skills.md-/blob/main/docs/SKILL_ADOPTION_AND_PHASE_EXTENSION_2026-12-31.md) and [shared skill contract architecture](https://github.com/Arhanpg/New-Architecture-/blob/main/docs/SKILL_CONTRACTS_AND_PHASED_ADOPTION_2026-12-31.md).



## 6. Multilingual narration and transcript integration extension (proposed)

MoneyPrinterTurbo shows how TTS voice identity, transcript timing, subtitle shaping and rendered audio are connected. Monid's public social endpoint catalogue includes transcript retrieval for some video services, but this is not a replacement for BharatASR's own speech recognition or quality guarantees.

### BharatASR phases 14–19 (append-only)
- **Phase 14:** Define a stable transcript adapter contract for externally supplied transcript segments and BharatASR-generated output.
- **Phase 15:** Preserve source audio/video reference, language, transcript model/provider, word/segment timestamps and provenance.
- **Phase 16:** Normalize timestamps and evaluate drift between external transcript and audio; do not treat third-party transcripts as ground truth.
- **Phase 17:** Benchmark multilingual and code-mixed speech, names, punctuation, word timing and domain vocabulary.
- **Phase 18:** Feed validated transcript timing to Video-Editor-Agent's subtitle pipeline with language-specific shaping/readability checks.
- **Phase 19:** Add retention/rights and quality metadata for collected or uploaded audio; preserve source provenance and model version.



## BharatASR phases 20–22 — speech pipeline and evaluation hardening

### Phase 20 — Streaming speech-stage compatibility

Define a bounded optional streaming adapter around the existing batch ASR core. The contract must preserve partial/final transcript events, language/script labels, segment/word timing, source audio hash, chunk offsets and model/runtime identity. VAD and chunking changes must be evaluated because pauses and repeated phrases may be meaningful in chants, sermons and religious discourse. Streaming output is provisional until final reconciliation and human review.

**Source reference:** Hugging Face Speech-to-Speech (Apache-2.0). Reuse its replaceable VAD/STT stage boundary only; real-time dialogue and TTS are outside the ASR benchmark's core scope. Exit evidence: chunk-boundary fixtures, duplicate/missing segment tests, cancellation/reconnect tests and batch-vs-stream alignment report.

### Phase 21 — Hardware-aware Indic ASR model-fit record

For every local candidate record hardware availability, backend, model/checkpoint revision, precision/quantization, context/chunk length, batch size, concurrency, RAM/VRAM peak, cold-start/load time, throughput and real-time factor. Predicted fit and throughput must be marked as estimates; only measurements from the same frozen audio set and environment can enter a comparison table. A model that fits VRAM but causes unacceptable RTF or thermal throttling is not a practical winner.

**Source reference:** LLMFit (MIT), via central `data-ai.local-model-capacity-planning`. Exit evidence: known/unknown VRAM cases, CPU fallback, OOM and long-recording cases, with raw benchmark configuration retained.

### Phase 22 — Gold transcript and evaluator reliability gate

Before changing the recommended model, require recording-disjoint and speaker-disjoint gold references, adjudicated normalization policy for each language/script, locked held-out data and per-language uncertainty. Report WER/CER, domain-term accuracy, timestamp deviation, repetition/omission, Unicode replacement and review effort separately. No global aggregate may conceal Sanskrit/Prakrit or code-switch failure. Preserve simulated/calibrated results in a distinct table from measured inference.

**Source methodology:** NVIDIA SkillEvaluator (Apache-2.0), adapted as staged static/data/harness checks followed by human-verified paired model evaluation. Exit evidence: exact corpus/model/evaluator versions, negative and invalid-output cases, reproducible scores and expert adjudication.

All three phases remain PLANNED. The current README warning remains binding: no human-verified gold transcripts means no WER/CER-based winner.
