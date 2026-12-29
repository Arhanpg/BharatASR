# BharatASR: Indic speech recognition model selection and evaluation architecture

**Status:** architecture/research plan. Current README's evidence status is controlling: current model diagnostics are not ground-truth accuracy measurements because a verified reference transcript and complete audio alignment are not yet available.

## 1. Product role

BharatASR provides a reusable speech-to-text evaluation and adaptation layer for Hindi, Marathi, Kannada, Gujarati, Sanskrit, Prakrit and related Indic speech. For the content ecosystem it may supply transcripts and voice-production QA, but only through a versioned adapter. It does not own rights to the source audio or decide whether third-party recordings can be downloaded/trained on.

## 2. Five ASR architectures

| Candidate | Architecture | Strength | Limitation |
|---|---|---|---|
| A1 single multilingual model | One Whisper/faster-whisper model with automatic language detection | Simple deployment and broad baseline | Domain/language variation, code-switch and sacred terminology errors |
| A2 language-routed local models | Language identification + route to Whisper, Vaani, IndicConformer or SraVaani | Allows language-specialist checkpoints and local inference | Routing errors, install/runtime complexity and different model licenses |
| A3 ensemble/consensus | Multiple ASR hypotheses with confidence and agreement features | Can flag uncertain spans and complementary errors | High inference cost; agreement is not proof; correlated model errors |
| A4 cascade with audio quality and human review | VAD/chunking -> ASR -> repetition/coverage checks -> forced alignment -> human correction | Better long-recording handling and auditable transcript | Human correction effort and alignment dependency |
| A5 evidence-driven hybrid | language/domain router + candidate ASR + confidence/quality diagnostics + selective second model + expert correction + gold-set evaluation | Best control of cost and accuracy | Needs reference corpus and workflow discipline |

**Provisional target:** A5. A2/A4 are the initial implementation path. A3 should be used selectively for high-impact uncertain spans, not as a default multi-model cost multiplier.

## 3. Current evidence must remain honest

The repository's 14 November 2026 README describes a diagnostic comparison between Whisper Small and Vaani Whisper-Small Hindi. The repository explicitly states:
- No human-verified reference transcript exists for the current comparison.
- WER/CER accuracy cannot therefore be reported.
- Long religious recordings, Sanskrit and Prakrit have no validated winner.
- Token count and heuristic repetition cleanliness are not accuracy.
- Some independent-engine/model-volume benchmark tables are simulated or scripted, not live execution of all listed models.
- Recorded hardware telemetry is CPU execution; an older peak-VRAM figure is not supported.

Do not silently relabel these diagnostics as accuracy. Preserve benchmark class on each output: live measured, simulated, calibrated, inferred or pending.

## 4. Ground-truth dataset design

Build a rights-cleared, human-reviewed corpus stratified by:
- language and script;
- accent/dialect and code-switching;
- speech style (conversation, lecture, narration, chanting/mantra, noisy outdoor);
- duration and recording quality;
- domain vocabulary, names, Sanskrit/Prakrit terms and proper nouns.

Each audio span needs a verbatim transcript, script normalization policy, punctuation policy, time alignment and two-stage expert adjudication for disagreement. Retain a separate test set unseen by prompt/model tuning. Do not use YouTube auto-captions as gold truth; they are another recognition hypothesis.

## 5. Metrics

- WER/CER with explicit normalization rules and per-language results.
- Semantic/term accuracy for domain terms, names and mantra recitation.
- Timestamp deviation and segment coverage.
- Omission, hallucination, repeated phrase and empty-output rates.
- Unicode replacement character rate, script contamination and unexpected-language rate.
- Real-time factor, model load time, RAM/VRAM peak, throughput and cost per accepted audio hour.
- Human correction time and proportion accepted without edits.

Report bootstrap confidence intervals and errors by language/domain. Aggregate WER can hide serious failure for a small language.

## 6. Audio pipeline

1. Rights/consent validation and audio manifest.
2. FFprobe and loudness/sample-rate metadata.
3. VAD and speech/non-speech segmentation with overlap preservation.
4. Language/domain detection with explicit uncertainty.
5. Long audio chunking at speech-aware boundaries; preserve overlap and offset mapping.
6. Candidate ASR in local or approved hosted adapter.
7. Quality diagnostics for repetition, omissions, unexpected script and duration coverage.
8. Forced alignment only after transcript correction or confidence gate.
9. Human correction/approval for high-stakes or domain-sensitive text.
10. Immutable transcript version and evaluation result.

Do not normalize away meaningful diacritics, vowel length or script-specific marks in the source transcript. Maintain raw and normalized representations separately.

## 7. Model routing and RTX 3050

Compare local CPU, local quantized GPU and approved hosted ASR. Serialize GPU inference with VidTrace/ShortsLM vision jobs. Measure actual memory and real-time factor for each checkpoint; checkpoint file size is not runtime memory. Do not assume SraVaani or other gated checkpoints are available until access/license/inference are verified. Keep hosted model usage optional and cost-capped.

## 8. Integration

VidTrace can call BharatASR through a typed ASR adapter and pass a timestamped transcript to its unified timeline. ShortsLM consumes approved timestamped segments. Voice-Dub-Studio remains a proposal, not an existing integration. Audio source rights and voice/likeness consent travel in the RightsEnvelope.

## 9. Promotion gates

No model is declared winner without human references, frozen speaker/recording splits, exact checkpoint/runtime, live output, per-language metrics and independent review. Current recommendation in the README remains provisional and should not be upgraded based on token-count diagnostics alone.
