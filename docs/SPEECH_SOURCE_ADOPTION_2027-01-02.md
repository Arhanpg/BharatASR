# Speech source integration — BharatASR — 2 January 2027

## Sources inspected

- [Hugging Face Speech-to-Speech](https://github.com/huggingface/speech-to-speech), Apache-2.0: modular audio capture, VAD, streaming STT, dialogue, TTS and audio transport. Adopt the VAD/STT streaming boundary only; TTS and agent dialogue are not part of this ASR benchmark's core scope.
- [AlexsJones/LLMFit](https://github.com/AlexsJones/llmfit), MIT: hardware-aware model-fit and resource estimation. Use it as an estimate, not a substitute for measured RTF/RAM/VRAM and thermal benchmarking.
- [NVIDIA/SkillEvaluator](https://github.com/NVIDIA/SkillEvaluator), Apache-2.0: staged evaluation discipline and exact harness/evaluator provenance. It does not replace the human-verified transcript gold set required for ASR accuracy.

## Existing benchmark integrity preserved

The README's provisional conclusions remain unchanged: Vaani Whisper-Small Hindi is only a provisional text-readability choice on the currently tested short/medium Hindi subset; there is no validated winner for Sanskrit/Prakrit or long religious recordings, and WER/CER cannot be claimed without human-verified reference transcripts and source-audio alignment.

## Central skills wired

- `data-ai.local-model-capacity-planning`: model/hardware resource budget.
- `data-ai.local-speech-pipeline-orchestration`: optional streaming VAD/STT stage.
- `testing.agent-skill-evaluation`: optional evaluation of instruction skills, not model accuracy.

All are centrally owned in Skills.md-. This repository's `indic-asr-evaluation` remains canonical for Indic speech evaluation. No ASR model, gated weight, inference server or paid API was installed or invoked by this documentation update.
