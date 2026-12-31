---
name: indic-asr-evaluation
description: Select, benchmark and improve Indic-language speech recognition using rights-cleared human reference audio/transcripts, language-stratified splits, time-alignment metrics, confidence and measured device/resource profiles.
---

# Indic ASR Evaluation

## Purpose
Evaluate ASR for Hindi, Marathi, Kannada, Gujarati, Sanskrit, Prakrit and code-switched/domain-specific speech without claiming accuracy absent human reference transcripts.

## When to use
Use for model selection, transcription pipeline evaluation, language routing, chunking/alignment, transcript QA and inference optimization. Do not use this skill to acquire source audio or infer processing rights.

## Workflow
1. Verify audio ownership/processing consent, source hash, language/domain labels and permitted retention.
2. Inspect exact model/checkpoint, license/access terms, runtime, device telemetry and tokenizer/normalization.
3. Build a human-transcribed, adjudicated and time-aligned reference set stratified by language/script, accent, domain and audio quality.
4. Freeze speaker/recording-disjoint and forward-time splits; prevent near-duplicate or same-speaker leakage.
5. Benchmark one multilingual baseline with consistent VAD/chunking and normalization.
6. Report WER/CER per language, script/domain-term accuracy, timestamp deviation, omission/hallucination/repetition, coverage, Unicode/script contamination and human correction time.
7. Compare routed, cascade or consensus models only where the baseline shows a measured gap.
8. Measure actual CPU/GPU device, real-time factor, RAM/VRAM, load time, throughput and cost per accepted hour.
9. Keep raw transcript and normalized transcript separate; preserve diacritics and language-specific orthography.
10. Use confidence/quality thresholds and human correction for uncertain or sensitive recordings.

## Verification
Test silence, music, noisy speech, code-switching, multiple Indic scripts, names/domain terminology, long recordings, VAD splits, overlap/offset, repeated phrase hallucination, malformed audio, missing model, gated weights and CPU fallback. No winner is declared without gold labels and held-out metrics.

## Deliverables
Rights/consent manifest, gold corpus manifest/hash, split definition, model/license/version, transcript artifacts, per-language metrics, calibration/error examples, hardware profile and limitations.

## Future skill architecture phases
Add SkillManifest and packs for corpus QA, baseline ASR, language routing, alignment and deployment. Consumers such as VidTrace/ShortsLM use a typed adapter; they do not duplicate source acquisition or bypass rights checks.
